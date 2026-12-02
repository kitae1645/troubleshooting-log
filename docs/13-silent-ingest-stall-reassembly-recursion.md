# 13. 서버는 살아 있는데 수집이 멈춤 — 조용히 죽는 스레드, 재귀 재조립, 반쪽 커밋

- **프로젝트**: kitae1645/maple_megaphone
- **원본**: PR #8 (머지 2026-11-11, `09b3926`)
- **스택**: Python 수집 서버(파일 감시 스레드 + 패시브 TCP 캡처 재조립) + SQLite, SSE 대시보드
- **분류**: 장애 격리 / 상태 일관성
- **CS 접점**: 실패를 어느 단위에서 끊을지(레코드·파일·스레드·프로세스)가 가용성을 결정한다. 재귀 깊이는 입력 크기에 비례하는 숨은 자원이고, 트랜잭션은 실패 경로에서 닫지 않으면 다음 성공 경로가 대신 닫는다.

## 한 줄 요약

예외 하나에 감시 스레드가 끝나 서버는 응답하는데 수집만 영구히 멈추는 경로, TCP 유실 구간 뒤에 세그먼트가 ~1,000개 쌓이면 재귀 재조립이 `RecursionError`로 캡처를 끝내는 경로, 1MiB 초과 줄 하나가 그 파일의 이후 기록을 영원히 막는 경로, 쓰기 실패 시 반쪽 행이 다음 쓰기와 함께 커밋되는 경로를 각각 끊었다. 레코드 단위로 실패를 세고 넘어가며, 스레드는 어떤 예외로도 끝나지 않게 했다.

## 증상

PR 본문이 "결함"으로 정리한 관측 형태입니다. 운영에서 처음 본 시점은 PR에 기록돼 있지 않고, 아래 각 경로는 회귀 테스트 10개로 재현했습니다(수정 전 코드에서 10개 모두 실패).

- 웹 서버·API는 정상 응답하는데 **새 메시지만 더 이상 들어오지 않음**. 로그에도 마지막 예외 이후 아무것도 없음.
- 패킷 유실 직후 실시간 캡처가 종료됨.
- 특정 JSONL 파일에서 어느 줄 이후로 수집이 진행되지 않음. 같은 줄에서 매 스캔마다 같은 오류.
- 디스크 오류 등으로 쓰기가 실패한 메시지가, 나중에 **아이템 없이** 아카이브에 나타남. SSE로도 알려지지 않음.
- 64비트를 넘는 `before`/`after` 파라미터에 500. 대시보드는 SSE가 502/503으로 닫히면 재연결하지 않음.

## 재현

```bash
PYTHONPATH=maple-monitor python -m unittest maple-monitor/tests/test_robustness.py -v
```

대표 케이스(재조립):

```python
stream = TcpStream()
stream.feed(1000, packet[:1])          # 첫 바이트만 받고 나머지는 유실 → 구간 발생
for _ in range(3000):                  # 구간 뒤에 완전한 세그먼트 3,000개가 대기
    stream.feed(sequence, filler); sequence += len(filler)
stream.feed(1001, packet[1:])          # 구간을 메우는 순간 대기열을 한꺼번에 비움
# 수정 전: RecursionError, 수정 후: 메시지 1건, packet_index 3001
```

## 조사와 원인

### 1. 감시 스레드가 조용히 끝남

`scan()`은 `(OSError, ValueError)`만 잡았습니다. 잠긴 DB, 가득 찬 디스크 같은 **예상 밖 예외** 하나가 스레드 밖으로 나가면 스레드가 종료되고, HTTP 서버는 다른 스레드라 계속 살아 있습니다. 헬스체크는 초록, 데이터는 정지.

### 2. TCP 재조립의 재귀

순서가 뒤바뀐 세그먼트를 `pending`에 쌓아 두었다가, 구간이 메워지면 **다음 세그먼트를 처리하기 위해 `self.feed()`를 재귀 호출**했습니다. 대기 세그먼트 수만큼 스택 프레임이 쌓이므로 Python 기본 재귀 한도(1,000) 근처에서 캡처가 죽습니다. 유실이 길수록 터지기 쉬운, 즉 **네트워크가 나쁠 때만 나는** 장애입니다.

### 3. 1MiB 초과 줄이 파일을 영구히 막음

```python
if len(line) > MAX_LINE:
    raise ValueError(f'JSONL line exceeds 1 MiB: {path.name}')
```

이 예외는 줄 단위 `try` **밖**에서 나서 파일 단위로 전파됐고, 바이트 오프셋은 그 줄 앞에 그대로 남았습니다. 다음 스캔은 같은 줄에서 다시 시작해 같은 예외를 냅니다. 같은 이유로 `[` 20만 개처럼 깊게 중첩된 JSON은 `json.loads`의 `RecursionError`가 잡히지 않았습니다.

### 4. 반쪽 커밋

`messages` 행을 넣은 뒤 `items` 삽입이 실패하면 예외만 올라가고 **트랜잭션은 열린 채** 남았습니다. 다음에 성공한 쓰기의 `commit()`이 그 반쪽 행까지 함께 커밋합니다. 아이템 없이, 구독자 알림 없이.

## 해결

**스레드는 어떤 예외로도 끝나지 않는다** — 로그를 남기고 상태에 표시한 뒤 다음 스캔으로.

```diff
             except (OSError, ValueError) as exc:
                 LOG.warning('Source %s: %s', path, exc)
                 self.scan_error = f'{path.parent.name}: {exc}'
+            except Exception as exc:
+                # One unexpected failure (a locked database, a full disk) must not end the watch
+                # thread: the server would keep running while silently ingesting nothing.
+                LOG.exception('Source %s failed', path)
+                self.scan_error = f'{path.parent.name}: {type(exc).__name__}'
```

상태 API에는 예외 **타입 이름만** 노출합니다. 메시지 원문에는 경로나 데이터가 섞일 수 있어서입니다.

**재귀를 반복문으로** — 처리할 다음 세그먼트를 `(sequence, payload)`에 다시 넣고 루프를 돕니다.

```diff
-        while self.pending:
-            ...
-            chunk = self.pending.pop(nearest)
-            output.extend(self.feed(nearest, chunk))
+        # Drain queued segments in a loop: one frame per segment would exceed the interpreter's
+        # recursion limit once a gap has ~1000 segments waiting behind it.
+        while True:
+            ...
+            sequence, payload = nearest, self.pending.pop(nearest)
```

TCP 시퀀스 번호 랩어라운드를 위한 부호 있는 모듈러 차이 계산과 2MiB 대기 버퍼 상한은 그대로 유지했습니다.

**초과 줄은 그 줄만 오류로 세고 넘어간다** — 줄 끝(개행)까지 버리고, 아직 개행이 안 온 줄은 다음 스캔까지 기다립니다.

```diff
-                if len(line) > MAX_LINE:
-                    raise ValueError(f'JSONL line exceeds 1 MiB: {path.name}')
+                oversized = len(line) > MAX_LINE
+                while len(line) > MAX_LINE and not line.endswith(b'\n'):
+                    line = source.readline(MAX_LINE + 1)  # Discard the rest, up to its newline.
 ...
+                    if oversized:
+                        # Skip it: stopping here would block every later record in this file forever.
+                        raise ValueError('JSONL line exceeds 1 MiB')
-                except (ValueError, TypeError, KeyError, UnicodeError, AttributeError) as exc:
+                except (ValueError, TypeError, KeyError, UnicodeError, AttributeError, RecursionError) as exc:
```

**실패 경로에서 트랜잭션을 닫는다** + 형식이 틀린 아이템·줄은 저장 전에 거부.

```diff
+            except (sqlite3.Error, OverflowError):
+                # Without this the message row would stay in the open transaction and be committed,
+                # itemless and unannounced, by whichever write happens next.
+                self.db.rollback()
+                raise
```

그 외: 64비트 초과 정수 파라미터는 400, 대시보드 SSE는 HTTP 오류로 닫혀도 최대 30초 간격으로 재연결, FILETIME→시각 변환을 정수 연산으로 바꿔 마이크로초 오차 제거, `to_dict()`가 파싱 결과를 변형하지 않도록 수정.

## 검증

| 확인 | 방법 | 결과 |
|------|------|------|
| 회귀 | `tests/test_robustness.py` 10개 | 수정 전 10개 모두 실패 → 수정 후 통과 |
| 전체 | 로컬 macOS / Python 3.15 | 앱 80, JS 20, 복구 301(9 skip), 배포 34(1 skip) 통과 |
| 수동 | 예시 데이터로 서버 기동 후 브라우저 확인 | 목록 로드, 뒤로 가기 후 상태 정리, 스트림 종료 후 재연결 |
| 미검증 | Windows 전용 경로(실제 패킷 캡처, PowerShell) | 로컬에서 실행하지 못함 — CI의 Windows 잡에 의존 |

## 재발 방지

- 수집 상태 API가 마지막 스캔 시각·오류 수·마지막 오류 타입을 노출. "서버는 살아 있음"과 "수집이 진행 중"을 따로 확인할 수 있음.
- 실패 단위별 회귀 테스트(레코드·파일·스레드·트랜잭션)를 `test_robustness.py`로 묶음.

## 일반화

- **장기 실행 스레드의 최상위 루프는 모든 예외를 잡고 다음 반복으로 간다.** 그렇지 않으면 프로세스는 살아 있고 일만 멈춘 상태가 되고, 헬스체크로는 보이지 않는다.
- **입력 크기에 비례하는 재귀는 입력이 나쁠 때 터진다.** 큐를 비우는 코드는 반복문으로 쓴다.
- **실패를 건너뛸 때는 커서도 함께 넘긴다.** 오프셋이 그 자리에 남으면 "건너뛰기"가 아니라 "영구 정지"가 된다.
- **예외 경로에서 트랜잭션을 닫지 않으면, 다음 성공이 실패를 커밋한다.**
