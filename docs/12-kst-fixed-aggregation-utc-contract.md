# 12. 날짜·시간대별 통계가 서버의 KST에 고정됨 — 시각을 UTC 계약으로 옮기기

- **프로젝트**: kitae1645/maple_megaphone
- **원본**: PR #4 (머지 2026-11-02, `ecaf497`)
- **스택**: Python 표준 라이브러리 HTTP 서버 + SQLite, 바닐라 JS 대시보드(`Intl.DateTimeFormat`), Node 테스트 러너
- **분류**: 시간 / API 계약
- **CS 접점**: 시각(instant)과 달력 날짜(calendar date)는 다른 타입이다. 저장·전송은 instant로, "몇 월 며칠·몇 시"는 보는 사람의 시간대에서 계산해야 한다. 하루는 항상 24시간이 아니고, 자정이 없는 날도 있다.

## 한 줄 요약

서버가 `+9 hours`로 하루와 시간대를 잘라 집계했기 때문에 서울 밖에서 보면 날짜 막대·시간대 분포·아카이브 날짜 필터가 모두 KST 기준이었다. API는 RFC3339 UTC(`Z`)만 내보내고, 서버는 UTC 15분 구간까지만 세고, 날짜·시간대 경계는 브라우저 시간대에서 반열린 UTC 범위로 바꿔 질의하도록 계약을 바꿨다. 롤백을 위해 내부 저장 형식은 그대로 뒀다.

## 증상

- 대시보드의 일별 막대, 시간대별(0~23시) 분포, 아카이브 날짜 필터가 보는 사람 위치와 무관하게 KST 날짜·시각으로 나옴.
- API 응답의 `captured_at`은 UTC(`+00:00`)인데 같은 이벤트의 `date`는 KST 기준 날짜. 한 객체 안에서 시각과 날짜의 기준이 달랐음.
- 같은 메시지라도 "몇 월 며칠 것"인지가 서버 설정에 따라 정해짐. 서버를 다른 시간대에서 돌리거나 해외 사용자가 보면 하루가 밀림.

## 재현

```bash
# 시간대별 집계를 직접 확인 (변경 전 스키마)
sqlite3 archive.db "SELECT strftime('%H', stamp, 'unixepoch', '+9 hours') AS hour, count(*)
                    FROM messages WHERE captured_at IS NOT NULL GROUP BY hour"

# 변경 후 회귀 테스트
PYTHONPATH=maple-monitor python -m unittest discover -s maple-monitor/tests -v
node --test maple-monitor/tests/test_i18n.mjs maple-monitor/tests/test_item_description.mjs maple-monitor/tests/test_time.mjs
```

## 조사

1. 집계 SQL에서 시간대가 하드코딩된 곳을 찾음:
   - 저장 시 `day = instant.astimezone(KST).date()`
   - 시간대별 통계 `strftime('%H', stamp, 'unixepoch', '+9 hours')`
   - 날짜 필터 `day >= ? AND day <= ?` — KST 날짜 문자열끼리 비교
2. "서버 집계를 사용자 시간대 파라미터로 바꾸자"는 대안은 버림. 시간대마다 SQL을 따로 돌려야 하고, 캐시·SSE 이벤트가 사용자별로 갈라집니다.
3. 대신 **서버는 시간대를 모르게** 만들기로 함. 문제는 "얼마나 잘게 세어 보내면 클라이언트가 어느 시간대로든 다시 묶을 수 있나"였습니다.
   - 1시간 구간은 안 됨: 인도(+05:30), 네팔(+05:45)은 정시 경계가 UTC 정시와 어긋남.
   - **15분 구간**은 됨: 현재 쓰이는 모든 UTC 오프셋이 15분의 배수입니다.

## 원인

1. **instant와 날짜를 같은 열에 섞었다.** `day`는 "KST로 본 날짜"라는 해석이 들어간 값인데 API는 그것을 그냥 날짜로 내보냈습니다.
2. **표시용 시간대가 서버의 집계 단계까지 내려왔다.** 시간대는 표현(presentation)의 문제인데, 저장·집계 레이어가 그것을 결정하고 있었습니다.

## 해결

### API는 UTC instant만

```python
def utc_iso(instant: datetime) -> str:
    """RFC3339 UTC with a `Z` suffix; the API never sends a local offset."""
    return instant.astimezone(timezone.utc).isoformat().replace('+00:00', 'Z')
```

입력도 같은 규칙: 오프셋이 없는 시각은 거부합니다(`must be an RFC3339 timestamp with a time zone`). 에러 메시지에 입력값을 되돌려주지 않습니다.

### 서버는 UTC 15분 구간까지만 센다

```diff
-                hourly=rows("SELECT strftime('%H',stamp,'unixepoch','+9 hours') AS hour, ...
+    def timeline(self):
+        """Counts per UTC quarter hour. Clients regroup them into their own local days and hours."""
+        ... SELECT CAST(stamp / ? AS INTEGER) * ? AS bucket, count(*) FROM messages
+            WHERE captured_at IS NOT NULL GROUP BY bucket ORDER BY bucket ...
```

운영 데이터 기준 `/api/timeline`은 145개 구간, 4.5KB였습니다.

### 날짜 필터는 반열린 UTC 범위로

브라우저가 "내 시간대의 11월 1일"을 `[start, end)` UTC 범위로 바꿔 보냅니다.

```js
// Half-open UTC range [start, end) covering local dates `from` through `to` inclusive.
export function localDayRange(from, to, timeZone) { ... }
```

여기서 실제로 밟을 수 있는 경계가 테스트에 그대로 들어 있습니다.

| 시간대 | 2026-11-01 하루의 UTC 범위 | 비고 |
|--------|----------------------------|------|
| Asia/Seoul | `10-31T15:00Z` ~ `11-01T15:00Z` | 기본 |
| America/New_York | `11-01T04:00Z` ~ `11-02T05:00Z` | DST 종료일, **25시간** |
| Asia/Kathmandu | `10-31T18:15Z` ~ | +05:45 |
| America/Santiago (2026-09-06) | `09-06T04:00Z` ~ | DST 시작으로 **자정이 없음**, 01:00부터 시작 |

`to`를 포함 범위로 처리하는 대신 "다음 날 시작 시각 미만"으로 만드는 것이 반열린 구간의 요점입니다. `23:59:59.999` 같은 값을 만들지 않아도 되고, 25시간짜리 날도 자연스럽게 처리됩니다.

### 롤백 가능하게 — 내부 저장 형식은 그대로

새 버전이 문제 있으면 이전 버전으로 돌아갈 수 있어야 하므로, **저장되는 `day`와 payload는 이전 규칙(KST)을 유지**하고, 읽을 때마다 UTC 계약으로 변환해 내보냈습니다.

```python
# Only the private persistence layout retains the previous release's day convention.
# Public events, filters and aggregates always use UTC instants.
LEGACY_STORAGE_ZONE = timezone(timedelta(hours=9))
```

```python
@staticmethod
def _event(row):
    event = dict(json.loads(row['event_json']), id=row['seq'])
    if event.get('captured_at'):
        # Older rows stored `+00:00` and a KST date. Serve every row with the UTC contract.
        instant = datetime.fromisoformat(event['captured_at'].replace('Z', '+00:00'))
        event.update(captured_at=utc_iso(instant), date=instant.astimezone(timezone.utc).date().isoformat())
    return event
```

시각 정보가 없는(과거 PCAP에서 날짜만 아는) 행의 정렬용 `stamp`만 시작할 때마다 보정합니다. 이전 버전으로 롤백했다가 돌아오는 사이 추가된 행도 있을 수 있어서 1회성 마이그레이션이 아니라 매번 자기 점검으로 뒀습니다. 시각 있는 행은 하나도 다시 쓰지 않습니다.

## 검증

| 확인 | 방법 | 결과 |
|------|------|------|
| 단위/회귀 | `python -m unittest discover -s maple-monitor/tests` / `node --test …test_time.mjs` | Python 68, JS 17, 배포 34(1 skip) 통과 |
| 운영 DB 복사본 | 17,191건에 새 버전 기동 | `integrity_check=ok`, 시각 있는 행 17,191개 전부 불변, 기동 0.005초 |
| 기존 결과와 일치 | Seoul 로컬 2026-11-01 vs 기존 KST 필터 | 3,961건 = 3,961건 |
| 실제 렌더링 | 실제 `app.js`를 jsdom + 로컬 서버로 실행 | 2026-11-01: Seoul 3,961 / New York 8,265(25시간) / Kolkata 3,817. 시간대별 합계는 세 시간대 모두 17,191 |
| 롤백 교차 | 이전→신규→이전→신규 교차 실행 | KST 필터 결과·재보정 유지 |

## 재발 방지

- 시간 계약 테스트(`test_time_contract.py`): 오프셋 입력이 `Z` + UTC 날짜로 나오는지, 범위가 반열린 구간인지, `stats`가 UTC instant만 내보내고 `hourly`·`days`를 더 이상 내보내지 않는지 검사.
- 시간대 경계 케이스(DST 종료 25시간, DST 시작 자정 공백, +05:45, 0099년 날짜)를 고정 테스트로 둠.
- 잘못된 날짜(`2026-02-30`, `9999-12-31` 다음 날)는 조용히 UTC 질의로 대체하지 않고 에러 배너를 띄우도록 테스트.

## 일반화

- **저장·전송은 instant, 날짜와 시각은 보는 쪽에서.** "몇 월 며칠"은 시간대 없이는 정의되지 않는 값이다.
- **날짜 범위는 `[이날 시작, 다음 날 시작)`으로 만든다.** 하루가 23·24·25시간일 수 있고, 자정이 없는 날도 있다.
- **계약을 바꿀 때는 공개 형식과 저장 형식을 분리하면 롤백이 공짜가 된다.** 읽을 때 변환하면 이전 버전은 아무것도 모른 채 계속 돈다.
