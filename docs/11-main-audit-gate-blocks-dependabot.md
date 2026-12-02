# 11. Dependabot PR 9건이 전부 같은 이유로 실패 — 빨간 건 PR이 아니라 `main`이었다

- **프로젝트**: kitae1645/nara-bid-predictor
- **원본**: PR #180 (머지 2026-11-28, `e717c32`)
- **스택**: pnpm 워크스페이스(Next.js) + uv(Python 3.12 / FastAPI), GitHub Actions, Dependabot
- **분류**: 의존성 공급망 / CI 계약
- **CS 접점**: 전이 의존성의 버전 해석은 우리가 쓴 제약이 아니라 그래프 전체가 결정한다. 그리고 테스트가 "특정 값"을 고정하면, 그 값을 바꿔야 하는 정당한 변경이 테스트에 막힌다.

## 한 줄 요약

열린 PR 9건이 모두 실패했는데 원인은 각 PR이 아니라 `main` 자체가 감사 게이트 두 개(`pnpm audit`, `uv audit`)에서 빨간 상태였던 것이었고, 거기에 `sharp: 0.35.0` 리터럴을 고정한 계약 테스트가 그 취약점을 고치는 보안 범프를 **반드시 깨뜨리는** 구조였다. 전이 의존성에 하한을 걸고, 테스트는 리터럴 대신 하한을 검사하도록 바꿨다.

## 증상

- 2026-11-28 기준 열린 PR 9건이 모두 CI 실패. 대부분 Dependabot 범프이고 서로 다른 패키지를 건드림.
- 실패 지점이 PR과 무관하게 같음: `Verify source, tests, and migrations` 잡 안의 감사 스텝(`Audit Node dependencies`, `Audit Python dependencies`).
- 취약한 패키지 하나(dnspython 2.9.0 → 2.9.2)를 정확히 겨냥한 Dependabot PR(#174)조차 같은 잡에서 실패.

## 재현

`#180` 이전 `main`에서:

```bash
pnpm audit --audit-level high      # exit 1 — high 16건
uv audit --project apps/api        # exit 1 — 3건 (dnspython, mako)
```

CI의 해당 스텝은 그대로 이 두 명령입니다.

```yaml
- name: Audit Node dependencies
  run: pnpm audit --audit-level high

- name: Audit Python dependencies
  run: uv audit --project apps/api
```

## 조사

1. 실패한 PR들의 공통점부터 봄. 바꾼 파일은 제각각인데 실패 스텝은 동일 → PR이 아니라 기준선(`main`)을 의심.
2. `main`에서 같은 명령을 돌리자 그대로 exit 1. 즉 **`main`이 이미 빨간데 아무도 몰랐던** 상태. 감사 게이트는 새 권고가 공개되는 순간 코드 변경 없이도 빨개집니다.
3. 경고가 걸린 패키지가 대부분 **직접 의존성이 아님**:
   - Node: `markdown-it`, `smol-toml`(markdownlint-cli2 경유), `source-map-js`(jsdom > css-tree), `undici`(jsdom·vitest), `vite`(vitest), `zod`(eslint-plugin-react-hooks) 등
   - Python: `alembic`이 `Mako`를 **버전 제약 없이** 요구해서 해석이 1.3.12로 내려가 있었고, `dnspython`은 `email-validator`가 끌어옴
4. Dependabot PR 하나는 자기 패키지 하나만 올립니다. 게이트를 빨갛게 만든 전이 의존성 16+3건을 한 PR이 다 고칠 수 없으니, **어떤 PR도 혼자서는 초록이 될 수 없는 교착** 상태였습니다.
5. 오버라이드를 올리자 이번엔 계약 테스트가 실패. `test_public_repository_policy_and_reproducible_uv_inputs_are_present`가 `"sharp: 0.35.0" in workspace`를 검사하고 있었는데, 0.35.0 자체가 libheif 권고 범위였습니다.

## 원인

1. **감사 게이트는 시간에 따라 빨개진다.** 코드를 안 바꿔도 새 권고가 나오면 `main`이 실패합니다. `main`의 상태를 주기적으로 보지 않으면 첫 신호가 "모든 PR이 실패"로 옵니다.
2. **전이 의존성의 하한을 아무도 소유하지 않았다.** `Mako`처럼 상위 패키지가 제약 없이 요구하면 해석기는 잠금 파일에 있는 옛 버전을 그대로 둡니다.
3. **테스트가 "완화 조치"가 아니라 "특정 릴리스"를 고정했다.** `sharp: 0.35.0`이라는 문자열을 검사하는 테스트는 원래 "sharp를 오버라이드로 고정하라"는 정책을 지키려던 것이었는데, 결과적으로 보안 범프를 막는 테스트가 됐습니다. [05번](05-ci-postgres-alembic-drift.md)에서 Alembic 리비전을 박았던 것과 같은 모양입니다.

## 해결

**Node** — `pnpm-workspace.yaml` overrides로 전이 의존성에 패치 릴리스를 고정. 각 줄에 권고 ID와 경유 경로를 남기고, 상위 범위가 해결하면 지우도록 적었습니다.

```diff
 overrides:
-  brace-expansion: 5.0.9
+  # 2026-11-28: high-severity advisories below left every CI run red, including main.
+  # Pair with dependabot PRs; drop each entry once the parent range resolves the fix.
+  brace-expansion: 5.0.13 # GHSA-qhr7-859c-m2p7, GHSA-mh99-v99m-8p7g (DoS via nested braces)
+  markdown-it: 14.3.3 # GHSA downstream of markdownlint-cli2 14.3.0
+  sharp: 0.35.5 # libheif GHSA-g89c-p67h-r497, GHSA-2jg2-4ch7-h545
+  smol-toml: 1.9.1 # GHSA-7w5x-hrqm-74c2 (DoS via malformed TOML)
+  source-map-js: 1.2.4 # jsdom > css-tree transitive
+  undici: 8.12.4 # GHSA-rfgv-xxqx-mfg5, GHSA-qrxm-fqhp-jwvm (TLS/WebSocket DoS)
+  vite: 7.3.7 # vitest > vite advisory window <=7.3.6
+  zod: 4.6.7 # eslint-plugin-react-hooks > zod advisory
   ...
-  sharp: 0.35.0
```

모든 값은 레포의 `minimumReleaseAge` 공급망 정책 안에 있는 릴리스라 정책 예외를 추가하지 않았습니다.

**Python** — 직접 의존성으로 승격하지 않고 `constraint-dependencies`로 **하한만** 겁니다. 설치 대상은 늘리지 않고 해석 범위만 좁히는 방법입니다.

```toml
[tool.uv]
# alembic only requires `Mako` unconstrained, so resolution drifted to 1.3.12,
# which carries GHSA-5639-2j2p-m4mx / PYSEC-2026-4243 (path traversal on Windows).
# dnspython (via email-validator) trips GHSA-vvf4-9x63-8xvv below 2.9.2.
constraint-dependencies = ["dnspython>=2.9.2", "mako>=1.4.2"]
```

**계약 테스트** — 리터럴 대신 하한을 검사합니다.

```diff
-    assert "sharp: 0.35.0" in workspace
+    # Pin the mitigation, not one release: the override exists to keep sharp off
+    # the libheif advisories (GHSA-g89c-p67h-r497, GHSA-2jg2-4ch7-h545), so assert
+    # the floor that patched them rather than a literal that security bumps must break.
+    from packaging.version import Version
+
+    sharp_override = re.search(r"""^\s*sharp:\s*['"]?(\d[^\s#'"]*)""", workspace, re.MULTILINE)
+    assert sharp_override is not None, "pnpm-workspace.yaml must pin a sharp override"
+    assert Version(sharp_override.group(1)) >= Version("0.35.5")
```

- 다운그레이드(0.35.0으로 되돌리기)는 여전히 잡고, 앞으로의 범프는 막지 않습니다.
- 정규식이 따옴표 붙은 YAML 스칼라(`sharp: '0.35.5'`)도 읽도록 후속 커밋에서 넓혔습니다. 테스트가 YAML 표기 방식에 의존하면 같은 문제가 다른 모양으로 돌아옵니다.

## 검증

| 확인 | 방법 | 결과 |
|------|------|------|
| Node 감사 | `pnpm audit --audit-level high` | high 16건 → 0건, exit 0 |
| Python 감사 | `uv audit --project apps/api` | 3건 → 0건, exit 0 |
| 잠금 재현성 | `pnpm install --frozen-lockfile --ignore-scripts`, `uv sync --locked --all-groups` | exit 0 |
| 회귀 핀 | 계약 테스트를 0.35.5 / 0.35.0으로 각각 실행 | 0.35.5 통과, 0.35.0 실패 |
| API 테스트 | `pnpm test:api` | 3002 passed, 1 skipped |
| 웹 테스트 | `pnpm test:web` | 163 passed |
| 타입 | `mypy --config-file apps/api/pyproject.toml apps/api/src apps/api/tests` | 232 files, no issues |

머지 후 막혀 있던 Dependabot PR 중 #171·#172·#173·#177·#178·#179가 같은 날 머지됐습니다. #174(dnspython)는 #180의 `constraint-dependencies`가, #175·#176(`next` 16.4.5)은 #179(`next` 16.4.6)가 대신하게 되어 닫았습니다.

## 재발 방지

- 오버라이드마다 권고 ID·경유 경로·"상위가 해결하면 지운다"는 조건을 주석으로 남김. 오버라이드는 영구 설정이 아니라 기한이 있는 임시 조치로 취급합니다.
- 계약 테스트는 "정책이 지켜지는가"(오버라이드가 존재하고 하한 이상인가)를 검사하고, 특정 버전 문자열은 검사하지 않음.

## 일반화

- **모든 PR이 같은 스텝에서 실패하면 PR이 아니라 기준선을 먼저 돌려본다.** 감사·린트·외부 API 계약처럼 시간에 따라 결과가 바뀌는 게이트는 코드 변경 없이도 `main`을 빨갛게 만든다.
- **전이 의존성의 하한은 누군가 소유해야 한다.** 상위 패키지가 제약 없이 요구하는 의존성은 잠금 파일 속 옛 버전에 그대로 머무른다.
- **테스트는 값이 아니라 불변식을 고정한다.** "이 버전이어야 한다"는 테스트는 그 버전을 고쳐야 하는 날 반드시 방해가 된다.
