# 13. 레이아웃을 고쳐 배포할 때마다 화면이 다시 깨짐 — 서비스 워커가 섞어 준 여러 릴리스

- **프로젝트**: kitae1645/brawl_kr
- **원본**: PR #12 (머지 2026-07-14, `e39839d`), PR #14 (머지 2026-07-14, `8fcd79a`)
- **스택**: Python 웹서버 + 바닐라 JS 웹 컴포넌트(`<brawl-tracker>`), PWA 서비스 워커, Cloudflare CDN
- **분류**: 캐싱 / 릴리스 일관성
- **CS 접점**: HTML·CSS·JS는 따로 캐시되지만 하나의 릴리스로만 맞물린다. 캐시는 "오래된 파일"만 돌려주는 게 아니라 **서로 다른 버전의 파일을 조합**해서 돌려줄 수 있고, 그 조합은 어느 릴리스에도 존재한 적 없는 화면을 만든다.

## 한 줄 요약

서비스 워커가 HTML까지 미리 캐시해 두고 캐시에서 먼저 꺼내 주고 있었고(cache-first), CDN은 `sw.js`와 버전 표시 없는 CSS/JS를 4시간 공개 캐시했다. 이미 서비스 워커가 붙은 탭은 **옛 HTML·컴포넌트 JS + 새 CSS**를 조합해 렌더링했고, 랭킹 컴포넌트가 무너지는 전체 레이아웃 깨짐이 반복됐다. 캐시 버전을 올리는 땜질(#12)로는 같은 날 재발했고, 문서·스크립트·스타일을 네트워크 우선으로 바꾸고 `sw.js`를 `no-store`로 내보내 끊었다(#14).

## 증상

- 레이아웃 수정 PR을 배포해도 사용자 화면에는 반영되지 않거나, 반영된 뒤에도 **전체 레이아웃이 반복적으로 깨짐**.
- 깨진 화면 스크린샷: `<brawl-tracker>` 호스트 요소는 쪼그라들었는데 그 안의 랭킹 테이블은 밖으로 넘침. 어느 한 릴리스의 HTML·CSS·JS 조합으로는 설명되지 않는 모양.
- 같은 날(2026-07-14) 레이아웃 PR이 연달아 들어감: #11 flex 레이아웃 안정화 → #12 캐시버스트 → #13 레이아웃 래퍼 수정 + 캐시 v7 → #14 혼합 버전 차단.

## 재현

```bash
# 캐시 일관성 계약 테스트 — #14 이전(v7)에서 4개 실패
pytest tests/test_sw_cache.py tests/test_routing.py -m unit
```

브라우저에서는: 서비스 워커가 이미 제어 중인 탭을 열어 둔 상태로 CSS만 바뀐 릴리스를 배포 → 새로고침. 캐시에서 나온 옛 HTML/JS와 네트워크에서 온 새 CSS가 섞입니다.

## 조사

1. **첫 번째 대응(#12)**: 공유 레이아웃 수정(#11)이 "4시간 HTTP 캐시나 cache-first 서비스 워커에 가려져" 보이지 않는다고 판단. 캐시 이름을 v5 → v6으로 올리고 `app.css?v=6`을 다섯 페이지에 붙임.

   ```diff
   -const CACHE_NAME = "brawl-kr-v5";
   +const CACHE_NAME = "brawl-kr-v6";
   ...
   -  <link rel="stylesheet" href="/app.css">
   +  <link rel="stylesheet" href="/app.css?v=6">
   ```

2. 다음 레이아웃 수정(#13)에서도 같은 손질(v7)을 반복해야 했고, 그 뒤에도 깨진 화면이 다시 보고됨. **버전을 붙인 것은 `app.css` 하나뿐**이었고 `tokens.css`, `components.css`, 컴포넌트 JS 5개, HTML은 여전히 버전 없이 캐시되고 있었습니다.
3. 서비스 워커의 기존 정책을 다시 봄:

   ```js
   const STATIC_ASSETS = [
     "/", "/index.html", "/brawl-tracker.js", "/tokens.css", "/components.css",
     "/app.css?v=7", "/manifest.json", "/icon.svg",
     "/events", "/events.html", "/brawlers", "/brawlers.html", "/player", "/player.html",
   ];
   // fetch: API network-first, 정적 자원 cache-first
   ```

   HTML 문서까지 미리 캐시하고, API를 뺀 모든 요청을 cache-first로 처리. 서버 쪽은 `sw.js`를 포함한 모든 정적 파일에 `public, max-age=3600`.
4. 결정적 관찰: 깨진 화면은 "옛 버전"이 아니라 **"옛 버전과 새 버전의 조합"**이었습니다. 캐시에 있던 HTML·JS는 옛 것, 버전 쿼리가 바뀐 `app.css`만 새 것.

## 원인

1. **릴리스 단위가 아니라 파일 단위로 캐시했다.** 서비스 워커가 파일마다 독립적으로 cache-first를 적용하니, 어떤 파일이 네트워크에서 새로 왔는지에 따라 버전이 섞였습니다.
2. **HTML을 미리 캐시했다.** 문서가 캐시에서 나오면 그 문서가 가리키는 `?v=` 값도 옛 것이라, 캐시버스터가 있어도 옛 URL을 요청합니다.
3. **`sw.js` 자체가 캐시됐다.** 서비스 워커 갱신 확인이 CDN·HTTP 캐시에 걸리면, 고친 워커가 늦게 배포되고 그동안 옛 정책이 계속 돕니다.
4. **버전 쿼리를 파일 하나에만 붙였다.** #12는 증상(CSS가 안 바뀜)에 맞춘 처방이라, 같은 화면을 이루는 나머지 파일들이 빠졌습니다.

## 해결 (#14)

**서비스 워커 v8 — 코드와 문서는 네트워크 우선.**

```js
// Do not intercept third-party ads or other cross-origin resources.
if (url.origin !== self.location.origin) return;

// API and SSE always come from the network and must never be cached.
if (url.pathname.startsWith("/api/")) {
  event.respondWith(fetch(event.request, { cache: "no-store" }));
  return;
}

// Documents and executable/style resources must stay on one release version.
const requiresFreshCode = event.request.mode === "navigate" ||
  ["style", "script", "worker"].includes(event.request.destination);
if (requiresFreshCode) {
  event.respondWith(networkFirst(event.request));   // 실패 시에만 캐시로 폴백
  return;
}

// Images and manifest remain cache-first for offline use.
```

- HTML은 더 이상 미리 캐시하지 않음(`STATIC_ASSETS`에서 `/`, `/index.html`, `/events` 등 제거).
- 캐시 우선은 이미지·manifest처럼 버전이 섞여도 화면이 깨지지 않는 것만.
- 제3자 리소스(광고 스크립트 등)는 가로채지 않음.

**한 화면을 이루는 모든 파일에 같은 버전.**

```diff
-  <link rel="stylesheet" href="/tokens.css">
-  <link rel="stylesheet" href="/components.css">
-  <link rel="stylesheet" href="/app.css?v=7">
+  <link rel="stylesheet" href="/tokens.css?v=8">
+  <link rel="stylesheet" href="/components.css?v=8">
+  <link rel="stylesheet" href="/app.css?v=8">
 ...
-  <script src="/brawl-tracker.js"></script>
+  <script src="/brawl-tracker.js?v=8"></script>
```

**워커 자신은 절대 캐시하지 않음.**

```diff
-      navigator.serviceWorker.register("/sw.js").catch(function() {});
+      navigator.serviceWorker.register("/sw.js?v=8", {updateViaCache: "none"}).then(function(registration) {
+        return registration.update();
+      }).catch(function() {});
```

```diff
-    return StaticRoute(candidate, content_type, "public, max-age=3600")
+    if candidate.name == "sw.js":
+        cache_control = "no-store, max-age=0, must-revalidate"
+    elif suffix in {".css", ".js"}:
+        cache_control = "no-cache, must-revalidate"
+    else:
+        cache_control = "public, max-age=3600"
```

`no-cache`는 "저장하지 마라"가 아니라 "쓰기 전에 매번 오리진에 확인하라"입니다. CSS/JS는 저장은 하되 매번 확인을 거치고, `sw.js`만 `no-store`로 아예 저장하지 않습니다.

## 검증

| 확인 | 방법 | 결과 |
|------|------|------|
| RED | 캐시 일관성 계약 테스트 4개, v7 기준 | 4개 실패 |
| GREEN | non-DOM / DOM 전체 | 502 passed / 27 passed |
| 워커 교체 | 실제 로컬 HTTP에서 활성 워커·컨트롤러 확인 | `/sw.js?v=8` |
| 레이아웃 | 3200×2000에서 전 페이지 렌더 | 랭킹 트래커·탭바 1184px, 그리드 main 1216px, meta main 3200px |
| 헤더 | 정적 응답 헤더 | worker `no-store`, CSS/JS `no-cache, must-revalidate` |

## 재발 방지

- 계약 테스트가 강제하는 것: 다섯 페이지 모두 공유 CSS/JS를 **같은 `?v=`**로 요청, 버전 없는 참조 금지, `STATIC_ASSETS`에 HTML 페이지 없음, 문서·스타일·스크립트는 네트워크 우선, `sw.js`는 `updateViaCache: "none"`으로 등록.
- 라우팅 테스트가 파일 종류별 `Cache-Control`을 고정.
- 머지 전에 오래된 버전 문자열 검사를 함께 실행.

## 일반화

- **캐시는 오래된 버전만이 아니라 여러 버전의 조합을 내놓는다.** 함께 동작해야 하는 파일(HTML·CSS·JS)은 같은 릴리스 버전으로 묶고, 그 묶음의 입구(HTML)를 캐시에서 꺼내지 않는다.
- **서비스 워커의 갱신 경로는 캐시 밖에 둔다.** 워커가 캐시되면 캐시 정책을 고친 배포가 캐시 때문에 도착하지 못한다.
- **증상이 보인 파일에만 캐시버스터를 붙이면 같은 날 다시 깨진다.** 버전은 파일이 아니라 화면 단위로 관리한다.
- [10번](10-cloudflare-cache-stream-method.md)이 "캐시 헤더가 없어서 옛 파일이 나왔다"였다면, 이 케이스는 "캐시를 의도적으로 썼는데 단위가 틀렸다"이다.
