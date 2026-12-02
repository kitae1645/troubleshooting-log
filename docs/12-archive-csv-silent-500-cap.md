# 12. "전체 결과 CSV"가 늘 500행에서 끊김 — 호출자 상한을 무시한 피호출자 상한

- **프로젝트**: kitae1645/mafia42_test
- **원본**: PR #168 (머지 2026-10-12, `dafc34c`)
- **스택**: Python 표준 라이브러리 `http.server` 기반 웹서버, SQLite(FTS5), Playwright DOM 테스트
- **분류**: 데이터 경계 / 상태 일관성
- **CS 접점**: 함수 안에서 조용히 인자를 깎는 방어 코드는 호출자와의 계약을 바꾼다. 페이지 단위 조회와 전체 내보내기는 같은 질의처럼 보여도 요구 조건(메모리, 일관된 스냅샷, 실패 의미)이 다르다.

## 한 줄 요약

로그 아카이브의 CSV 다운로드가 검색 결과가 몇만 건이든 **500행만** 돌려줬다. 내보내기는 `limit=50_000`을 넘겼지만, 공용 조회 함수 `search_logs()`가 페이지 크기 보호용으로 `limit`을 500으로 깎고 있었다. 오류도 경고도 없이 정상 응답(200)이었기 때문에 기능 도입(2026-06-25)부터 수정까지 약 3개월 반 동안 운영 사이트에서 그대로 동작했다. 내보내기를 별도 읽기 전용 스냅샷에서 500행 배치로 끝까지 읽어 임시 파일에 쓰고, 완성된 뒤에만 200을 보내도록 바꿨다.

## 증상

- `/logs` 페이지에서 날짜·채널·검색어로 필터한 뒤 CSV 버튼을 누르면, 화면에 표시된 전체 건수와 무관하게 파일에는 최신 500행만 있음.
- 서버 로그에 오류 없음, HTTP 200, 정상 CSV 형식(BOM + 헤더). 행 수를 세보지 않으면 잘린 줄 모름.
- 버튼 툴팁은 "현재 필터 결과를 CSV로 내려받기"였음. 사용자 입장에서는 필터 결과 전부를 기대하는 문구.

## 재현

수정 전 코드에서:

```python
# 저장소에 9,209건을 넣고
assert len(archive.search_logs(limit=99999)["rows"]) == 500   # 상한이 조용히 적용됨
```

```bash
# HTTP 수준: 9,209건 / 50,001건 픽스처 모두 CSV 데이터 행이 500
pytest tests/test_webserver_auth.py -k "csv_export_contains_every_matching_row"
```

## 조사

1. 내보내기 핸들러는 상한을 명시적으로 50,000으로 두고 있었습니다.

   ```python
   # Cap on rows a single /api/logs/export request may return, so a wide filter
   # can't pull the whole history into one response.
   _LOGS_EXPORT_MAX_ROWS = 50_000
   ...
   result = archive.search_logs(..., limit=_LOGS_EXPORT_MAX_ROWS, offset=0)
   ```

2. 그런데 호출받는 쪽 첫 줄이 이랬습니다.

   ```python
   limit = max(1, min(int(limit), 500))
   ```

   페이지 API(`/api/logs`)가 한 번에 너무 많이 가져가지 못하게 하려는 방어 코드였고, 이 줄은 로그 브라우저 기능(2026-06-20)부터 있었습니다. CSV 내보내기는 5일 뒤(2026-06-25) 같은 함수를 재사용하며 붙었습니다. **내보내기는 처음부터 한 번도 500행을 넘긴 적이 없었습니다.**
3. 두 상한 중 어느 것도 틀린 값은 아니었습니다. 문제는 피호출자의 상한이 **조용히** 적용돼서 호출자가 자기 값이 무시된 것을 알 수 없었다는 점입니다.
4. "500 상한을 50,000으로 올리면 된다"는 대안은 버렸습니다.
   - 페이지 API의 방어가 같이 풀립니다.
   - 50,000행을 한 번에 메모리로 읽어 응답 바이트를 만들게 되고, 그래도 50,000건을 넘는 필터 결과는 다시 잘립니다.
   - 수집기가 계속 쓰는 중이라, `LIMIT/OFFSET`으로 나눠 읽으면 새 행이 들어올 때마다 페이지 경계가 밀립니다(중복·누락).

## 원인

1. **피호출자가 인자를 조용히 깎았다.** `min(limit, 500)`은 오류를 내지 않으니 호출자의 의도(50,000)가 경고 없이 사라졌습니다.
2. **"한 페이지 조회"와 "전체 내보내기"를 같은 함수로 처리했다.** 요구 조건이 다릅니다: 페이지는 작고 빨라야 하고, 내보내기는 끝까지·일관되게·제한된 메모리로 읽어야 합니다.
3. **잘린 결과도 성공처럼 보였다.** 행 수가 들어간 확인이 테스트에 없었고, 응답 형식만 맞으면 통과했습니다.

## 해결

**필터 조건은 공유하고, 읽는 방식은 분리.** `WHERE` 조립을 `_logs_where()`로 빼서 페이지 검색과 내보내기가 같은 조건(공개 기간 제한, 제외 채널, 날짜 범위 포함)을 쓰게 했습니다.

```python
def iter_log_batches(self, *, q=None, day=None, ..., to_day=None):
    """Yield every matching row from one read snapshot in bounded batches.

    A separate read-only connection keeps network/export work off the writer
    lock. A single cursor avoids OFFSET drift as new messages arrive. The
    caller must close this generator if it stops consuming early.
    """
    clause, params = self._logs_where(...)
    ...
    uri = Path(self._db_path).resolve().as_uri() + "?mode=ro"
    conn = sqlite3.connect(uri, uri=True)
    try:
        conn.execute("BEGIN")
        cursor = conn.execute(f"SELECT ... FROM messages {clause} ORDER BY id DESC", params)
        while batch := cursor.fetchmany(500):
            yield [dict(zip(names, row)) for row in batch]
    finally:
        conn.close()
```

- 별도 읽기 전용 연결 + 트랜잭션 하나 = **고정된 스냅샷**. 내보내는 동안 수집기의 쓰기를 막지 않고, 새로 들어온 행 때문에 결과가 밀리지도 않습니다.
- 500행 배치는 그대로 유지합니다. 상한의 목적(메모리 보호)은 "총량 제한"이 아니라 "한 번에 다루는 양 제한"으로 달성합니다.

**완성되기 전에는 성공을 보내지 않는다.**

```python
# Complete the snapshot before sending headers so an archive or
# disk failure cannot be presented as a successful partial CSV.
# TemporaryFile is private, disk-backed and removed on every exit.
with tempfile.TemporaryFile() as output:
    output.write(self._build_csv_bytes([]))            # BOM + 헤더 1회
    with closing(archive.iter_log_batches(**filters)) as batches:
        for batch in batches:
            output.write(self._build_csv_bytes(filter_messages(batch), include_header=False))
    length = output.tell()
    output.seek(0)
    self.send_response(200)
    ...
    self.send_header("Content-Length", str(length))
```

스트리밍으로 바로 내보내면 메모리는 더 아끼지만, 중간에 실패해도 이미 200을 보낸 뒤라 **잘린 파일이 성공으로 저장**됩니다. 이번 버그가 바로 "잘렸는데 성공처럼 보임"이었으므로, 디스크 임시 파일로 완성 → 길이 확정 → 전송 순서를 택했습니다. `closing()`은 중간에 예외가 나도 제너레이터의 `finally`(연결 닫기)가 실행되게 합니다.

툴팁도 실제 동작에 맞췄습니다: "현재 검색 조건의 전체 대화내역을 CSV로 내려받기 (모든 페이지)". JSON 내보내기와 페이지 API 동작은 바꾸지 않았습니다.

## 검증

| 확인 | 방법 | 결과 |
|------|------|------|
| RED | 9,209건 / 50,001건 HTTP 픽스처, 수정 전 | 둘 다 500행 |
| GREEN | 같은 픽스처, 수정 후 | 전체 건수, 순서 유지, 유니코드·여러 줄·따옴표 왕복 일치 |
| 스냅샷 | 내보내기 도중 새 쓰기 | 결과 밀림 없음, 쓰기 막히지 않음 |
| 필터 동등성 | 검색과 내보내기에 같은 필터 | 같은 행 집합, 공개 기간·관리자 접근 정책 유지 |
| 실패 의미 | 내보내기 중 저장소 오류 주입 | 500 응답, 부분 CSV 없음 |
| 실제 브라우저 | Linux DOM 테스트(데스크톱/모바일), 2페이지에서 다운로드 | 9,209행 전부 |
| 전체 | 로컬 non-DOM / CI DOM | 655 passed / 110 passed(무관한 1 skip) |

## 재발 방지

- 내보내기 테스트가 **행 수**를 검사(페이지 크기보다 큰 9,209건과 기존 상한을 넘는 50,001건 두 가지).
- 다운로드 테스트를 1페이지가 아닌 2페이지에서 실행. "지금 보이는 페이지만" 내보내는 회귀를 잡기 위해서.
- 실패한 내보내기가 200 + 부분 파일이 되지 않는지 테스트.

## 일반화

- **방어 코드가 인자를 조용히 깎으면 호출자는 자기 요청이 무시된 것을 모른다.** 상한은 초과 시 에러를 내거나, 깎았다는 사실을 응답에 담는 쪽이 안전하다.
- **페이지 조회와 전체 내보내기는 같은 질의가 아니다.** 필터는 공유하되, 내보내기는 고정 스냅샷 + 배치 + 완성 후 응답으로 따로 만든다.
- **잘린 결과가 성공으로 보이는 경로를 없앤다.** 테스트는 형식이 아니라 개수를 센다.
