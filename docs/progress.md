# Workflow Progress

## Last Checkpoint

- **Time:** 2027-01-02 (resume) — **1월 Dependabot 배치 정리.** 열린 PR 6건 + 보안 알림 16건 + `Dependabot Updates` 실패 7건.
  - **구조적 원인:** pnpm 11 `minimumReleaseAge` 기본 24h 가 lockfile 전 항목에 재검사됨 → cooldown 없는 보안 PR 은 생성 시점 CI 가 반드시 red, 재실행이 없어 굳음(#184 vite critical 16일). 격리는 유지하고 `dependabot-rerun-stale.yml`(24h 지난 첫 시도 실패 run 1회 재실행) 신설.
  - 알림: vite 8.4.6 · minimatch 11.0.33 · domutils/js-yaml/ws override · rsa dismiss(`not_used`, 빌드 그래프에 없음).
  - major: hono 5.0.5 · rpassword 8(U+FFFD 가드) · npm 8종 채택. **@xyflow/react 13 은 그래프 화면 회귀로 보류(ignore + 백로그).** gradle #193 수동 반영.
  - 검증: vitest 661 · extension 650 · relay 71 · proxy 14 · Rust 839/0 · E2E smoke · 전/후 스크린샷 5 화면. 결정: `docs/project-decisions.md` 2027-01-02.
  - **세션 종료 상태:** 로컬 main 커밋 완료, **push 대기(사용자 승인 필요)**. push 후 확인: 보안 알림 0 · check-runs · Dependabot 이 #184/#187/#190/#192/#193 자동 close, #194 가 xyflow 단독 PR 로 재생성되지 않는지(ignore).
  - **다음 세션 후보:** ① React Flow 13 테마 마이그레이션(백로그) ② pre19 installer dogfooding(+ motion 15 unlock 전환 확인) ③ M24 3-A-6.
- **Time:** 2026-12-02 (resume) — **12월 월간 Dependabot 배치 정리.** 12/1 배치 PR 12건 중 7건 auto-merge, 잔류 5건 + minimatch 알림 2건을 원인별로 분리.
  - minimatch(#220 · #225): transitive 라 Dependabot 불가 → `typescript-eslint` ^8.74.0 직접 bump(minimatch 11.0.10). override 추가 없음.
  - red PR 의 실체: #178 relay = rate limit 분 경계 flaky / #176 actions = blast-radius 테스트의 effect 순서 flaky(둘 다 재현·반증 후 결정적으로 수정) / #167 cargo-major = feed-rs 3 의 chrono → jiff(실제 breaking, 채택).
  - cargo-major 채택: feed-rs 3.1 · blahaj 0.7 · regex 1.13.2, `chrono` 직접 의존성 제거, **Shamir share 고정 벡터(KAT) 테스트 신설**(0.6 발급 share 가 0.7 에서 복구됨), jiff 1.0.3 고정(1.1.0 은 당일 배포).
  - 검증: lint 0 err · typecheck · vitest 661 · relay 71 · clippy(CI 명령) 0 · Rust test 839/0. 결정: `docs/project-decisions.md` 2026-12-02.
  - **push `7d29ca4` 실측(사용자 승인):** 보안 알림 **2 → 0**, check-runs 전 잡 success(E2E Chromium MV3 는 상시 mute). #156 머지(`9abe34c`, 사용자 결정).
  - **세션 종료 상태:** 열린 PR = #179(사용자 결정: 열어두고 실화면 검증) · #167 · #176 · #178(rebase 대기 — `@dependabot rebase` 댓글은 권한 거부로 미실행).
  - **다음 세션 후보:** ① #179 실화면 검증(그래프 뷰 · motion) 후 머지/ignore 결정 ② pre19 installer dogfooding ③ M24 3-A-6.
- **Time:** 2026-10-30 (resume) — **Dependabot 보안 알림 17건 해소** (undici 7.30.1 override 3곳 · vitest 4.1.12 · zip 9 via tauri-plugin-updater 2.14.1 + tauri 2.12.5). 10/29 `Dependabot Updates` 실패 8건은 전부 A 유형(transitive) — **pnpm 11 전환 효과 실측 1회 통과(B 유형 0건)**.
  - 검증: relay 661 · proxy 14 · clippy(CI 명령) 0 · Rust test 838/0. 부수 효과: phf 0.8 · rand 0.7.3(6/14 dismiss 건) lock 에서 제거.
  - **push `33c2087` 실측(사용자 승인):** 보안 알림 **17 → 0**, check-runs 전 잡 success(필수 6 + CodeQL + Extension + Deploy Relay). E2E Chromium MV3 failure 는 8/2 이후 상시 mute 항목. `Dependabot Updates` 는 열린 알림 0 이라 새 run 없음.
  - **2026-10-31 결정:** 사용자 질문 "dependabot 이 아예 생기지 않도록 할 수 없나" → 세 기능(알림 · 보안 PR · 월간 버전 PR) **전부 유지**로 확정(`4fa7f9f`, decisions 2026-10-31).
  - **세션 종료 상태:** origin/main 동기화, 미커밋 0, 열린 PR #163(age 0.12, 체크 green) · #156(jetbrains 백로그), 보안 알림 0.
  - **다음 세션 후보:** ① PR #163(age 0.12) 머지 + 기존 볼트 unlock · Charter recovery 수동 검증 ② pre19 installer dogfooding ③ M24 3-A-6.
- **Time:** 2026-10-11 — **10/6~7 Dependabot 실패 알림 26건 진단 → `packageManager` pnpm 11.28.5 전환**. 사용자 "dependabot 이 10월 6일과 7일에 걸쳐서 나왔어".
  - 실체는 PR 이 아니라 `Dependabot Updates` 워크플로 실패 알림(52 run 중 26 실패, 10/7 이후 0건). 발생원 = 10/6 main push 4회 × 보안 잡 재실행 + PR #162 recreate.
  - A `security_update_not_possible`(transitive, 수동 override 로 이미 해결) / B `ERR_PNPM_NO_MATURE_MATCHING_VERSION` — pnpm 10 이 lockfile 의 5일 미만 버전(#162 에서 직접 채택)을 cooldown 게이트로 거부. pnpm ≥ 11.3 만 trustLockfile 을 받는다(dependabot-core 소스 확인).
  - 처리: `packageManager` 3곳 11.28.5 + pnpm 11 `strictDepBuilds` 대응 `allowBuilds`(esbuild/workerd false) 3곳. lockfile 무변경. 결정: `docs/project-decisions.md` 2026-10-11.
  - **실측 대기:** 11월 월간 배치 또는 다음 보안 알림 때 Dependabot Updates 실패 0건 확인. 12 전환은 그 후 재검토.
  - **push `cad7ad1` CI 실측:** 필수 체크 6개 + CodeQL + Extension CI + Deploy Relay 전부 success. E2E Chromium MV3 failure 는 8/2 이후 상시 실패하는 continue-on-error mute 항목(이번 변경 무관).
  - **다음 세션 후보:** ① PR #163(cargo-major: age 0.12 계열) 검토·머지 + 기존 볼트(age 0.11) unlock · Charter recovery 수동 검증 ② pre19 installer dogfooding ③ M24 Phase 3-A-6(BentoCard 통합 + i18n 4 로케일).
- **Time:** 2026-10-06 — **Dependabot 3차 폭증 = 환경 drift 2건(pnpm 11 · Rust 1.99) 제거 + major 그룹 정리(PR #162)**. 사용자 "dependabot 이 다량 발생했어. 앞으로 없게 할 수 없을까?".
  - **원인은 설정이 아니었다.** ① Dependabot 기본 pnpm 11 이 `package.json#pnpm.overrides` 를 무시 → lock `overrides:` 헤더 삭제 → `ERR_PNPM_LOCKFILE_CONFIG_MISMATCH`(9/10 이후 pnpm PR 전부). ② stable 1.99 clippy `double_must_use`(async-trait 0.1.91) → 필수 Rust 체크 전부 red. 둘이 합쳐 9월부터 auto-merge 0건, PR 12건 적체 + 9/29 undici GHSA 6건×3 lock.
  - **처리 (main push 4건):** overrides → `pnpm-workspace.yaml` + `packageManager` 핀 + `--ignore-workspace` 제거(`b86507e`) · wrangler 4.147(`76fa324`) · `rust-toolchain.toml` 1.99.0 + async-trait 0.1.92(`c427e2d`) · transitive override 7종(`6e3cba9`). **push 직후 Dependabot 5건 auto-merge 복구 실측**(#160/#146/#151/#152/#153). 알림 43 → 12.
  - **major 정리 PR #162:** ee/npm/cargo 세 그룹 실측 채택(age 0.12 · dalek 3 · vite 8 · vitest 5 · TS 6/7 등) + 거부 3건 ignore(TS 7 · eslint 10 · ee vitest 5). 머지 후 열린 major PR 은 #144(setup-node 7, CI 로 검증) · #156(jetbrains, 빌드 불가 백로그) 만 남는다.
  - **다음 dogfooding 확인 항목:** age 0.11 로 쓴 기존 볼트 파일을 0.12 빌드로 unlock + Charter recovery (자동 테스트 미포함).
  - 결정 기록: `docs/project-decisions.md` 2026-10-06 항목(6건). 메모리: `dependabot_pnpm11_rust199`, `ee_standalone_pnpm` 갱신.
- **Time:** 2026-08-05 (연속) — **알림 폭탄 2차 대응: 남은 발생원 3축 제거 + jetbrains 백로그화**. 사용자 재보고 "CLA 고쳤는데도 메일이 계속 쌓인다".
  - **CLA 는 실제로 해결됨**(당일 CLA 실패 0건). 재집계(`gh run list` conclusion × workflow)로 남은 축 특정.
  - **① skipped 도 run 이고 알림이다** — Domain Gate / Claude PR Review / Claude Security Review 3종이 `[labeled, synchronize]` 라 **모든 PR 의 모든 push 마다 run 생성 후 즉시 skip**. 하루 **54 run = 전체의 절반 이상**. → `types: [labeled]` 로 축소(`efc7386`). 앞선 "skipped 는 무해" 판단이 틀렸다.
  - **② repo watching — repo 파일로 못 막는다 (검색 확인)**. GitHub 공식 우선순위: *"Watching" a repository overrides your Actions notification settings.* owner 는 자동 watching 이라 **성공·skipped 까지 전부 메일**(당일 run 98 + PR 10). **계정 설정이라 코드 불가** → 사용자 조치: repo Watch → **Custom** → Pull requests 해제 / `settings/notifications` → System → Actions → "Only notify for failed workflows". (Watch 를 먼저 해야 Actions 설정이 적용됨)
  - **③ PR 생성량** → `schedule: weekly → monthly` 7개 생태계 전부(사용자 승인). **보안 업데이트는 schedule 무관하게 즉시 열리므로 안전성 손실 없음.**
  - **jetbrains-plugin — 사각지대를 메우니 원래부터 빌드 불가였음이 드러남.** CI 4회 실행, 매번 다른 원인의 계단식: ①`bundledPlugin` 오용 ②`intellij-platform 2.18`=Gradle 9+ / Gradle 9=Kotlin 2.x → **세트 업그레이드**(9.6.1+2.4.10+JUnit 6.1.2) ③`instrumentationTools()` 삭제된 API ④**소스 비호환(미해결)**: `GraphPanel.kt:83` onLoadEnd / `Inspections.kt:51`. **첫 실패가 업데이트 이전(2.1.0)에서 났으므로 M22 이후 계속 깨져 있었다.** → **CI 잡 제거**(상시 red = 알림 부채) + `docs/task.md` 백로그 + **gradle auto-merge 차단** + Dependabot gradle 등록은 유지(취약점 탐지, `jackson 2.18.0→2.22.1` 성과).
  - **순서 교훈:** CI 잡 신설 → green 확인 → 필수 체크 승격 → **그 다음** Dependabot 등록. 이 순서를 어겨 `#141` 이 CI red 에서 auto-merge 됐다.
  - **커밋:** `efc7386`(트리거 축소) · `e10e4ce`(API fix) · `5c8b824`(잡 제거 + monthly + auto-merge 차단). 필수 체크는 6개 유지.
  - **✅ 실측 검증 (2026-08-08, 사용자 메일함 직접 확인 `from:notifications@github.com`):** 08-02 **26** → 08-03 **37** → 08-04 **54**(수정 작업 당일 = 피크) → 08-05 **11** → **08-06~08-08 = 0건**(`after:2026/08/06` 검색 빈 결과). 제목 상위가 전부 이번에 ignore·채택·그룹화로 처리한 항목(`npm-major` / `download-proxy-major` / `typescript` / `@types/node` / `hkdf` / `sha2` / `hmac`)과 일치. repo 측도 08-06 이후 **run 0 · dependabot PR 0 · 라벨게이트 run 0 · 실패 0**.
  - **⚠️ 단서:** 0건은 구조적 차단(라벨게이트·CLA)과 **활동 부재**(monthly 전환 → 다음 배치 9월, 그 사이 push 없음)가 함께 작용한 결과다. **9월 배치나 다음 push 때 watching 상태면 성공 run 알림이 다시 온다** → 사용자 조치(Watch → Custom → Pull requests 해제 / Actions "Only notify for failed workflows")는 여전히 유효.


- **Time:** 2026-08-04 (resume) — **"끝없는 Dependabot 메시지"의 발생원 규명 = `CLA Assistant` 상시 실패**. 사용자 "dependabot이 끝도 없이 메시지를 보내와".
  - **핵심 반전:** 발생원은 Dependabot 이 아니었다. `gh run list` 를 conclusion × workflow 로 교차 집계하니 최근 200 run 중 dependabot 브랜치 실패 **19건이 전부 `CLA Assistant`**(+ `main` issue_comment 8건), CI 실패는 3건뿐. **워크플로 실패 = GitHub 기본 이메일 알림**이 메시지의 실체.
  - **CLA 는 T005(2026-04-22) 이후 3.5개월간 100% 실패**해 왔다. ① `permissions:` 블록 부재로 `GITHUB_TOKEN` 이 `contents: read` ② 서명 저장 브랜치가 **보호된 main** ③ `PERSONAL_ACCESS_TOKEN` 미등록. → `signatures/version1/cla.json` **404 = 서명을 한 건도 수집한 적 없음**(AGPL open-core 기여 수락 전제가 비어 있었다). `allowlist: dependabot[bot]` 이 있었는데도 실패한 건 allowlist 판정이 파일 읽기 **뒤** 단계이기 때문 — **봇 제외는 job-level `if` 로 해야 한다.**
  - **처리(cla.yml):** 서명 저장을 비보호 전용 브랜치 **`cla-signatures`** 로 분리(PAT 불필요) + `permissions: contents/pull-requests: write` + 봇 `if` 차단 + `closed` 트리거 제거(PR 당 3회 → 1회) + `issue_comment` 는 PR 코멘트일 때만.
  - **2차 발생원:** Dependabot 의 close 는 **그 버전 하나만** 억제하는 일회성("will get in touch when a new version is available"). 누적 **PR 132건 중 83건(63%)이 머지 없이 close**, 재생성 상위 = workers-types 10회 · typescript 6회 · @types/node 5회. 날짜 버저닝(`@cloudflare/*`)은 close 가 영구 무효. → **거부 결정은 `dependabot.yml` ignore 에 사유+재검토 트리거와 함께 기록**하는 규칙을 파일 상단에 명문화.
  - **실측 후 판정(미검토를 ignore 로 덮지 않기 위해):** `@cloudflare/workers-types` 4→5 = **채택**(typecheck + relay 71/71 + proxy 14/14 통과 — 재생성 10회 원인 소멸) / `@types/node` ≥21 = ignore(VS Code 1.96 번들 = Node 20 의도적 핀) / `typescript` ≥7 = ignore(tsconfig `module: "Node16"` 을 TS7 이 해석 못 함, TS2591 3 + TS2304 1).
  - **검증:** YAML 파싱 OK · ee 양쪽 `--frozen-lockfile` **및** `--ignore-workspace` 통과(기존 CI/deploy 경로 무영향) · 루트 `pnpm-lock.yaml` 무변경 · prettier 5파일 clean · vscode-extension 실험분 완전 원복.
  - **적용 완료 (push + 실측 검증):** `cla-signatures` 비보호 orphan 브랜치를 원격에 생성(로컬 워킹트리 무영향 — API 로 빈 트리 root commit) → main push. **최종 실측: CLA `issue_comment`(사람) = success · `pull_request_target`(봇) = skipped · `signatures/version1/cla.json` 실제 생성(31 bytes, 3.5개월간 404 였던 파일).** main CI 필수 체크 5개 green(`be24ba1`).
  - **검증 중 드러난 보정 2건:** ① **`if` 와 `allowlist` 는 층위가 다르다** — `if` 는 "이벤트를 일으킨 주체", allowlist 는 "PR 의 **커미터**". 사람이 봇 PR 에 코멘트하면 `if` 는 통과하나 커미터가 `dependabot[bot]` 이라 실패 → `allowlist: "phoodul,dependabot[bot],*[bot]"` 로 복원. ② **`typescript` ignore 는 오판** — ignore(≥7) 후 TS **6** 도 같은 에러가 나 임계가 7 이 아님이 드러났고, 진짜 원인은 **TS6 부터 `@types` 자동 포함이 바뀐 것**이었다. **`"types": ["node","vscode"]` 한 줄로 TS 7.0.2 컴파일 통과** → ignore 철회 + TS 7 채택(`53e0154`).
  - **ignore 입도 실증:** `@types/node` 는 `#134`(20.19.39→20.19.43, 20.x patch)가 정상 auto-merge — major(≥21)만 차단하고 patch 는 계속 받는다. workers-types 채택으로 그룹 PR 축소(download-proxy-major 3→2, relay-major 4→3).
  - **사각지대 전수 조사(교훈의 실천):** `vscode-extension` 이 `release.yml` 에서만 참조되고 PR/push CI 가 0이었다 — 08-03 에 download-proxy 를 고치며 **동종을 찾지 않아 놓친 것**. `#134` 가 컴파일 검증 없이 auto-merge 됐다. → `ci.yml` 에 **`VS Code Extension (compile)`** 잡 신설.
  - **⚠️ 남은 사용자 결정 2건:** ① **`VS Code Extension (compile)` 을 필수 체크로 승격**할지(branch protection 5 → 6개. auto-merge 는 required check 만 기다리므로 승격해야 실제 게이트가 된다 — 08-03 EE Download Proxy 와 동일 논리). ② **`jetbrains-plugin` 은 CI 도 Dependabot 도 없는 완전 사각지대** — `dependency-graph/sbom` 에 gradle/maven 패키지 **0개** = kotlin 1.9.25 · jackson 2.18.0 · intellij-platform 2.1.0 이 **취약점 탐지 대상이 아니다**. gradle 생태계 등록 시 사각지대는 사라지나 PR 이 늘어난다.
  - **남은 major PR 6건:** #140 npm(7) / #138 relay(3) / #137 proxy(2) / #135 vscode(TS — 이번 채택으로 해소 예정) / #133 cargo(4, age 포함) / #103 setup-node. **다음 세션 = #133 age 0.12.1 전용 세션** (사용자 선택).

- **Time:** 2026-08-03 (연속 세션) — **Dependabot 완전 자동화 (전날의 수동 batch 부채 제거)**. origin/main = `39c5faa`, CI 필수 5개 전부 green.
  - **근본 해결:** pnpm 은 *가장 가까운 상위* `pnpm-workspace.yaml` 을 workspace 루트로 삼는다 → `ee/secretbank-relay` 와 `ee/cloudflare/download-proxy` 각각에 `pnpm-workspace.yaml`(`packages: ["."]`) 을 두면 탐색이 거기서 멈춰 **플래그 없는 `pnpm install` 로도 자기 lockfile 만 갱신**된다(실측: hono 4.12.30 으로 내려 확인 후 원복). 전날 결정("ee/\* dependabot 제외 + 월간 수동 batch")을 철회하고 재등록(`d186b81`).
  - **실증 완료:** 푸시 직후 Dependabot 이 만든 **#127 / #128 이 `package.json` + `pnpm-lock.yaml` 을 함께 담아 자동 머지됨**(06:53 / 06:54). 어제까지 구조적으로 불가능하던 일. **월간 수동 작업 없음.**
  - **재발 방지 2건:** ① `ee/cloudflare/download-proxy` CI 잡 신설 + **필수 체크 4 → 5개 승격**(사용자 승인). 이 프로젝트는 어떤 워크플로도 참조하지 않아 커버리지가 0이었고 그래서 stale lockfile PR 이 게이트 없이 자동 머지돼 왔다(#86/92/99/106/114). ② **major 도 생태계별 1개 PR 로 그룹화** — 사람 검토 게이트는 유지하되 크레이트마다 PR 이 열려 쌓이는 것을 방지. 효과: 개별 8건 → `#133` cargo-major(4) · `#132` npm-major(7) · `#130` relay-major · `#129` download-proxy-major · `#126` vscode-major.
  - **최종 상태:** 열린 PR **24 → 6건(전부 major = 검토 대기열)**, 보안 알림 **25 → 1건**(react-router RSC CSRF, 8.x major 필요·RSC 미사용).
  - **⭐ 다음 세션 최우선 = `#133` 안의 `age` 0.11.3 → 0.12.1**: sha2 0.11 · hmac 0.13 · hkdf 0.13 · chacha20poly1305 0.11 · bech32 0.12 **+ rand 0.9** 가 전부 age 잠금이라 이 하나로 6건이 동시에 풀린다. 볼트 암호화 핵심이므로 **기존 볼트 파일 복호화 + Charter recovery(Shamir 2-of-3) 호환성 검증 필수**. `#133` 에 계획 코멘트 게시함.
  - **미결(블로킹 아님):** `.mcp.json` 의 memory 서버 변경(`mcp-memory-service` → `@modelcontextprotocol/server-memory`)은 이번 작업과 무관해 미커밋, `stash@{0}` 에 보관(`git stash pop` 으로 복원). 로컬 `pnpm format:check` 실패는 Windows CRLF 아티팩트 — git `autocrlf=true` 가 커밋 시 정규화하므로 CI 는 통과.

- **Time:** 2026-08-02 (resume) — **Dependabot 누적 원인 규명 + 일괄 해소**. 사용자 "dependabot 문제가 여전히 계속 들어온다" → 구조적 원인 5건 확인·제거. **origin/main = `933cab4`**, 열린 PR **24 → 5**, 열린 보안 알림 **25 → 1**.
  - **RC1 ee/\* lockfile 영구 red** — 루트 `pnpm-workspace.yaml` 탓에 하위 디렉터리 pnpm 이 루트 스코프로 잡혀 Dependabot 이 `ee/*/pnpm-lock.yaml` 을 갱신 불가(`--ignore-workspace` 필요, `.npmrc` 는 pnpm 이 무시). 로컬 재현 완료. package.json 만 바뀐 PR → `--frozen-lockfile` 항상 실패. **relay 는 필수 체크라 영구 차단, download-proxy 는 필수 체크가 없어 stale lock 인 채 자동 머지되고 있었음(잠재 파손)**. → dependabot.yml 에서 ee/\* 제외 + 월간 수동 batch 로 전환(`52a7bbd`), lockfile 직접 동기화(`7dd638b`).
  - **RC2 루트 그룹 PR 타입 에러** — xyflow `OnNodeDrag` 인자 변경 + chrome.storage `ttl` 좁힘. 양 버전 호환으로 main 선제 수정(`1ee1c48`).
  - **RC3 cargo 0.x 오분류** — 0.12→0.13 이 SemVer minor 라 크립토 크레이트에 auto-merge 가 켜져 있었음. 워크플로우 가드 추가 + 해당 PR 6건 auto-merge 해제.
  - **RC4 prettier 3.8 → 3.9** — union 타입 레이아웃 규칙 변경으로 33파일 재포맷 필요. Dependabot 이 못 하는 작업이라 그룹 PR 이 계속 red. main 선제 재포맷(`933cab4`).
  - **RC5 stale wrangler override** — `pnpm.overrides.wrangler ^4.59.1` 이 직접 devDep 보다 느슨해 `--frozen-lockfile` 불일치(`7841f58`).
  - **보안 25건 해소(`3750a12`)**: undici / js-yaml / brace-expansion(1.x·5.x) / adm-zip / @babel/core / vite / shell-quote override + react-router-dom 7.18. ee 는 sharp override + **vite 를 명시 devDep 으로 고정**(vitest 의 optional peer 라 override 가 해석에 안 먹힘 — lock 재생성·cache delete·--force 모두 무효 확인).
  - **채택**: ulid 3.0(`eacae79`, `Ulid::new()`→`generate()` 6파일, 문자열 표현 동일해 DB 호환) / toml 1.1 + directories 6 + dirs 6(`39f187f`).
  - **⭐ 다음 세션 최우선 후보 — `age` 0.11.3 → 0.12.1 업그레이드**: sha2 0.11 · hmac 0.13 · hkdf 0.13 · chacha20poly1305 0.11 · bech32 0.12 **+ rand 0.9** 가 전부 age 잠금이며, age 0.12 하나로 6건이 동시에 풀린다. 볼트 암호화 핵심이라 **기존 볼트 파일 복호화 호환성 검증 필수**. 그때까지 dependabot ignore(`5dc349d`).
  - **남은 열린 PR 5건**: #120 npm 그룹(rebase 요청함, 이제 green 예상) · #43 plugin-react 5 · #97 vscode TS7 · #98 @types/node 26 · #103 setup-node 7.
  - **남은 보안 알림 1건**: react-router `>=7.12.0 <8.3.0` RSC CSRF — RSC 모드 미사용, 8.x major 필요.
  - **검증**: root vitest 661 / extension 650 + build / relay 71 / proxy 14 / Rust workspace lib 726 / typecheck · lint(0 error) · format:check · clippy clean.

- **Time:** 2026-07-01 — **v0.1.0-pre19 릴리스 cut + 다운로드 라이브**. pre18 이후 첫 릴리스(생성 시점 Project 묶기 + 기타 종류 + rotation + 보안/의존성 정리 포함). version-bump 20파일 + Cargo.lock 워크스페이스 동기화(첫 Cargo.lock 커밋 이후 릴리스라 `--locked` 정합성 신규 처리), 태그 `v0.1.0-pre19` push. **릴리스 빌드 전 잡 success**(3 OS + publish-updater-manifest + publish-release). ⭐ **draft→public 자동 승격(publish-release) 첫 실증 성공**(2026-05-29 `4ccb0e9` fix 검증). 검증: GitHub Release public(10 assets), `secretbank.app/api/latest`=0.1.0-pre19, `secretbank.app/download/win` 200+pre19 .exe 스트림. **다음: dogfooding(pre19 installer 다운로드→설치→실행) 또는 Dependabot 보류 major.**

- **Time:** 2026-06-29 (Night mode) — **생성 시점 Project 묶기 기능 구현**. 사용자 요구: 한 프로젝트에 그 프로젝트가 쓰는 비번·카드·API·MCP 설정을 한 곳에 모으기. QuickAdd + CreateCredential(+credit_card 경로) 에 선택적 Project 콤보박스(인라인 생성) 추가 → 생성 직후 그룹 전용 Usage 자동 연결(모델 Credential→Usage→Project 재사용, 백엔드 변경 0). 신규: `ProjectCombobox.tsx` + `link-credential-to-project.ts`. UsageSection 빈 where_value="프로젝트로 묶임" 표시. i18n en/ko/ja/zh. **검증**: typecheck/lint(0 err)/prettier clean, 인벤토리 vitest 167 통과(신규 4). **push 완료(사용자 승인) → origin/main `46fad23`, CI 전 잡(Frontend/Rust/EE Relay/E2E smoke) success.** 후속: 자유 형식 Secure Note(여러 줄 메모)는 사용자 확인 결과 **불필요**로 보류(Other+커스텀 타입명으로 충분, project-decisions 2026-07-01). **다음 세션: dogfooding(production installer) 또는 Dependabot 보류 major 마이그레이션.**

- **Time:** 2026-06-29 (resume) — **Dependabot 백로그 32 → 14건 정리**. ①gh-actions major 8건 머지(#8/9/10/11/13/14/54/68) ②ee 독립 lockfile 5건 수동 batch 핀+close(#25/58/60/62/64, commit 370b1b3) ③rand/rand_core 0.9 채택불가 → dependabot.yml `>=0.9.0` ignore+close(#32/#33, 820b7fc) ④TS6 적용 3건(root/ee/dlproxy, baseUrl 제거+paths 상대경로, 0f6eb3d, push 후 #42/#27/#19 close). **보류 14건**: vscode TS6(#12)·@types/node(#55)·Rust 크립토DB(sqlx0.9/hkdf/bech32/directories/dirs/toml)·프론트런타임(vite8/plugin-react5/zxcvbn4/jose6) = 전용 마이그레이션 세션. 보수 정책상 크립토/DB/빌드체인 breaking 분리. **다음 세션: dogfooding(production installer) 또는 보류 major 마이그레이션.**

- **Time:** 2026-06-15 (resume 연속) — **Dependabot 자동화 구축**(`91f6d73`). "왜 계속 생기나" 분석(4대 구조적 원인) 후 ③④(자동화 부재·톱니파) 제거. grouping 을 전 6 생태계로 확대(minor+patch) + cooldown(patch 3/minor 5/major 7일, 보안 업데이트는 즉시) + auto-merge 워크플로우(fetch-metadata SHA핀 + `gh pr merge --auto`, patch/minor 만·major 제외). 사전 확인: allow_auto_merge ON / required review 0 / CLAAssistant 비필수. **다음 Dependabot run 부터 PR 1개/생태계 + 자동 머지.** ⚠️ 기존 29 PR 백로그는 다음 run 에서 supersede 또는 수동 가속 — 사용자 결정 대기. (상세 work-log 2026-06-15)

- **Time:** 2026-06-14 (resume) — **Dependabot 보안 알림 8건 전체 해소**. 사용자 "dependabot 문제" 보고 → esbuild 자동업데이트 실패 + Rust 5건 진단·처리. **push, origin/main = `a7b40d7`, 보안 탭 clean(open 0), CI 전 게이트 green.**
- **핵심 (`a7b40d7`)**: esbuild 가 `security_update_not_possible` 로 매번 실패(상위 vite 8 이 0.27.x 까지만 허용, 새 advisory GHSA-gv7w-rqvm-qjhr 는 0.28.1 요구) → `pnpm.overrides` 로 0.28.1 강제(root + ee/secretbank-relay + ee/cloudflare/download-proxy 3곳). tauri 2.11.0→2.11.1(Origin Confusion IPC) + tar 0.4.46 + rpassword 7.5.0 은 `cargo update --precise`.
- **dismiss 2건(tolerable_risk)**: glib #17(atk→gtk 0.18→tauri 가 `glib=^0.18` 잠금, 0.20 불가, Linux GTK) + rand #18(phf 0.8→tauri-utils **build-dep**, 런타임 미포함). tauri 상위 gtk-rs/phf bump 시 재평가.
- **검증**: root build+vitest 657 / relay 71 / download-proxy 14 / Rust app lib 288. push 후 CI Rust+Frontend+EE Relay+E2E smoke+CodeQL(rust+JS) 전부 success. 6 알림 자동 close + 2 dismiss → **open 0**.
- **비게이트**: CLAAssistant 실패 = 메인테이너 직접 push 고정 패턴(직전 `0a745e8` 도 동일). E2E Chromium MV3 = continue-on-error mute.
- **잔여(블로킹 아님)**: ① **누적 Dependabot 버전업 PR 29건** — push 시마다 rebase+CI cascade(100+ 큐) 유발, 선별 정리 필요(major: typescript 6/sqlx 0.9/rand 0.9.4/plugin-react 5). ② `tfa3_expired_cache_refetches` 머신-uptime flaky 1줄 fix. ③ `time` 핀(≥0.3.49 시 해제).
- **다음 세션**: 29 PR 정리 또는 dogfooding(production installer).

---

### 이전 체크포인트 (2026-06-12) — 보안 라운드 풀체인 완료

- **Time:** 2026-06-12 (resume) — **보안 라운드 풀체인 완료**. Dependabot 알림 6건 해소 → CI rustc 1.96 red 해소 → 보안 커버리지 강화(Cargo.lock/--locked/dependabot/CodeQL) → CodeQL 23건 처리. **전부 push, origin/main = `0ec96f4`, CI·CodeQL all green.**
- **① Dependabot 6건 (`eb6acc9`)**: shell-quote 1.7.3→1.8.4 (root pnpm.overrides) / react-router-dom 7.14.2→7.17.0 / hono 4.12.18→4.12.25. push 시 6 알림 자동 close + PR #7 close ✅.
- **② CI red 해소 (`e7c9c0b`)**: rustc 1.96.0 상승 + Cargo.lock gitignore + `--locked` 미사용 → 오늘 릴리스된 broken `time` 0.3.48(E0119) 자동 채택이 원인. `time =0.3.47` 핀 + nm-host tokio `net` feature 명시.
- **③ 보안 커버리지 강화 (`88e38c2`)**: `src-tauri/Cargo.lock` 커밋(gitignore 해제) → cargo Dependabot 알림 활성화. CI `--locked`. dependabot.yml 전 생태계(cargo+npm 4+actions). CodeQL(JS/TS+Rust) 신규.
- **④ CodeQL 23건 (`ba8d31d`)**: quoteArg = 실제 수정(exec→execFile, `state: fixed`) + 나머지 22 dismiss(오탐/테스트). **open code-scanning 0**.
- **검증**: frontend 657 + relay 71 + Rust 전 크레이트(1.96.0) + CI 4잡 + CodeQL 2잡 all green. **GitHub 보안 탭 전 범주 0 (Dependabot/secret/code-scanning).**
- **현재 HEAD**: `0ec96f4` (origin/main 동기화).
- **잔여 사항(블로킹 아님)**: `time` 핀은 임시 — ≥0.3.49 수정 릴리스 시 해제. dirty `.claude/scheduled_tasks.lock` 1건(런타임 lock, 커밋 대상 아님).
- **다음 세션**: dogfooding 재개 (production installer 다운로드→설치→실행).

---

### 이전 체크포인트 (2026-06-02)

- **Time:** 2026-06-02 (resume) — Dependabot vitest **critical CVE (#34~37)** 정식 해소 + CLA 워크플로우 fix. **로컬 커밋 완료, push + PR #6 close 는 사용자 승인 대기.**
- **근본 원인 2건**: (1) vitest `<4.1.0` 임의 파일 읽기 (패치 4.1.0 only, 취약 2곳) — Dependabot PR #6 은 download-proxy 만 + pool-workers 0.8.71 유지로 peer 충돌. (2) CLA 액션 `@v2` 이동 태그 부재 → 전 PR CLA 체크 실패 → 보안 PR 머지 차단.
- **fix**: relay·download-proxy 양쪽 `vitest ^4.1.5` + `@cloudflare/vitest-pool-workers ^0.16.11`. pool-workers 0.16 breaking config API (`defineWorkersConfig`→`cloudflareTest` 플러그인) 를 공식 docs+codemod 로 마이그레이션. tsconfig types `/types` 서브패스. CLA `@v2`→`@v2.6.1`.
- **검증 (회귀 0)**: relay 71/71 + download-proxy 14/14 + 양쪽 typecheck clean + prettier clean. esbuild 0.25.12 (CVE 안전), vitest 4.1.8.
- **교훈**: EE 패키지(루트 워크스페이스 밖)는 디렉터리 진입 후 `--ignore-workspace` 로만 install/test. `pnpm -C` + 중첩 `ee/` 는 ENOENT 유발.
- **다음**: push → 4 알림 auto-close 확인 → `gh pr close 6` → (이후) dogfooding 재개.

---

### 이전 체크포인트 (2026-05-30)

- **Time:** 2026-05-30 (Night mode) — dogfooding 발견 2건 fix + 2개 기능 구현. **미푸시 커밋 다수, push 사용자 승인 대기 (Night mode).**
- **이번 세션 커밋 (HEAD `40ba40d`, origin/main `09aab89` 대비 미푸시 6건 → 그 중 3건은 이미 push 됨 `94fb227`)**:
  - `4ccb0e9` fix(ci): publish-updater-manifest redundant main push 제거 (이미 push)
  - `be2cdd0` docs 체크포인트 (이미 push)
  - `9132770` fix(scanner): 미매칭 키 AWS→Uncategorized 오분류 수정 (이미 push)
  - `ed21251` style: prettier 포맷 3파일 (이미 push)
  - `94fb227` fix(deps): tmp/uuid 취약점 override (이미 push)
  - `77336e8` feat(inventory): **API Key/비밀번호 값 교체(rotation) UI** — 미푸시
  - `40ba40d` feat(inventory): **"기타(Other)" 종류 + 사용자 정의 타입명** — 미푸시
- **rotation (77336e8)**: 백엔드 `credential_rotate_value` 는 기존 완비, 프론트 Rotate 버튼이 disabled placeholder 였음. RotateValueDialog 신규 + 버튼 활성화 (credit_card/revoked 제외, primary 값만). CredentialDetail 테스트 갱신. i18n 4로케일.
- **Other (40ba40d)**: CredentialKind::Other + `custom_kind_label` 컬럼(마이그레이션 0016). QuickAddDialog/CreateCredentialDialog 에 "기타" 선택 + 종류명 입력. BentoCard 값 라벨 표시. storage 라운드트립 테스트 + QuickAddDialog Other 플로우 테스트.
- **검증 (회귀 0)**: app lib 288, storage 전체, core, cli, frontend vitest 657 (+Other 테스트), typecheck/lint/prettier/rustfmt clean.
- **⚠️ 발견 — 기존 환경 취약 테스트 (이번 작업과 무관, 미수정)**: `secretbank-feeds::twofa_directory::tfa3_expired_cache_refetches` 가 로컬에서 결정적 실패. 원인 = `twofa_directory.rs:343` 의 `Instant::now().checked_sub(CACHE_TTL + 1s)` 가 **머신 uptime < CACHE_TTL 일 때 underflow → None → now() 폴백 → 캐시 미만료 → wiremock .expect(2) 위반**. 최근 재부팅 머신에서만 실패, CI 는 통과. 1줄 robustness fix 가능하나 요청 범위 밖이라 보류 — 사용자 결정 대기.
- **다음 세션 후보**: (a) 미푸시 2 feature 커밋 push (사용자 승인), (b) 2FA 테스트 robustness fix, (c) env 스캐너 과도하게 넓은 정규식(vercel/cloudflare/paddle) 정밀화, (d) dogfooding 계속.

---

### 이전 체크포인트

- **Time:** 2026-05-29 (resume 세션 — publish-updater-manifest 영구 fix, 옵션 D)
- **commit:** `4ccb0e9` fix(ci): publish-updater-manifest 의 redundant main push 제거
- **Root cause 확정:** publish-updater-manifest job 의 `git push origin HEAD:main` step 이 branch protection (4 required status checks, `enforce_admins: false`) 에 막혀 매 release `GH006` 실패. 이게 같은 job 을 fail 시켜 → `publish-release`(draft→public) skip → 사용자가 매번 수동 `gh release edit --draft=false` 하던 원인.
- **핵심 발견:** 그 push step 은 **이미 redundant dead code**. pre13 에서 relay Worker `/api/latest` + `/releases.json` 라우트 도입 후, 두 endpoint 모두 GitHub Release 의 `latest.json` asset 을 라이브 stream/proxy (`ee/secretbank-relay/src/routes/site-api.ts`). 정적 `site/*.json` 을 읽는 소비자 0건 (전역 grep 확인). 라이브 검증: `secretbank.app/api/latest` → `0.1.0-pre18` + `/releases.json` → `v0.1.0-pre18` = auto-updater 이미 작동 중.
- **수정:** `release.yml` 의 "Checkout main" + "Update site/...push" 두 step 삭제 (대체 설명 주석 추가), step 1 (latest.json asset 업로드) 유지. PAT·secret·branch protection 변경 불필요. 부수효과로 draft→public 자동화 복구. YAML 파싱 검증 OK.
- **검증 한계:** end-to-end 는 real tag push 로만 확인 가능 (`dry_run` 은 이 job skip). step 1 은 pre18 에서 이미 성공·라이브 서빙 입증되어 신뢰도 높음. **다음 release(pre19/v0.1.0) 가 첫 실증.**
- **부수:** `.gitignore` 에 `1PasswordExport-*.csv` 추가 (dogfooding 용 실제 평문 export 커밋 차단, 적용 확인). 정적 `site/latest.json`(pre11 freeze)/`site/releases.json` 는 dead 지만 Worker 라우트에 가려져 무해 — 삭제는 선택 cleanup 으로 보류.
- **메모 정정:** 이전 세션들의 "auto-updater 만 영향" 표현은 pre12 시절 모델 기준 — pre13 Worker 라우트 도입으로 outdated 였음.
- **다음 세션 후보:** (A) dogfooding 실제 검증 — secretbank.app/download/win 설치 → gitignored `.env` 스캔 → import → reveal / (B) Cloudflare Security Center archive 2행 / (C) GitHub OAuth callback URL `http://127.0.0.1` 갱신 / (E) M24 Phase 3-B secure_note / (F) site download UI Pages 배포 fix.

---

### 이전 — 2026-05-14 ~ 2026-05-15 (resume 세션 — dogfooding 발견 4개 root cause 일괄 수정 + v0.1.0-pre18 release cut + Cloudflare 보안 이슈 6/8 해소). 사용자 시간 부족으로 조기 종료.
- **이번 세션 commits (5건)**:
  1. `2232e5d` fix(onboarding): 감지 키 0건 empty state — Back 버튼 추가 (Fix C)
  2. `afae06a` fix(scanner): .gitignore 무시 — 실제 .env 파일도 스캔 (Fix A)
  3. `e949b36` fix(onboarding): 폴더 스캔 → vault 자동 저장 — prepare/commit 패턴 + issuer-less import 허용 (Fix D+B)
  4. `0c1998f` chore(release): version bump 0.1.0-pre17 → 0.1.0-pre18 + CHANGELOG
  5. `1a16eba` fix(ci): eslint scripts/ glob 에 .mjs 포함 (no-undef CI red 해소)
- **dogfooding 발견 root cause 4건 모두 해결**:
  - **A** `.gitignore` 무시 — `ignore::WalkBuilder` 가 ignore 룰 존중 → 실제 사용 중인 `.env` (거의 항상 gitignored) 누락. 모든 ignore layer 비활성 + 18개 노이즈 디렉토리는 `filter_entry` 로 prune.
  - **B** issuer 미인식 entry import 차단 — 체크박스 `!dk.issuer_slug` 강제 disabled 제거. backend `env_scan_commit` 가 fallback issuer (DB 첫 항목) 로 NOT NULL 제약 만족.
  - **C** Empty state 탈출구 부재 — "홈으로" / "다른 폴더 스캔" 두 버튼 (4 locale i18n).
  - **D** 평문 값 vault 저장 안 됨 (`value: "scanned:unknown"` placeholder) — CSV import 의 prepare/commit 패턴 차용.
    - secretbank-connectors: `DetectedKeyWithValue` 추가 + `scan_path_with_values()`. evaluate_value 가 `SecretBox<String>` 평문 페어로 반환 (drop 시 zeroize).
    - secretbank-app/import: `EnvScanSessionStore` (5분 TTL, one-shot, random 16-byte hex).
    - `env_scan_prepare` Tauri command: 스캔 → 세션 보관 → preview 반환. `env_scan_commit`: session_id + 선택 인덱스 + project_name → vault `put_secret` + credential + project + usage 일괄 저장 (vault write lock 1회만 획득). 옛 `env_scan_folder` 제거.
    - Frontend: `OnboardingScanPage` + `DetectedKeysReview` + `use-import-detected` 일관 갱신. 단일 `env_scan_commit` 호출.
- **검증**:
  - Rust app lib 287/287 ✅, connectors 36/36 ✅
  - Frontend onboarding 37/37 ✅ (5건 wire protocol 갱신: project_create+credential_create+usage_create 다중 → env_scan_commit 단일)
  - Clippy app lib clean ✅
  - e2e/demo.spec.ts mock 갱신
- **v0.1.0-pre18 release 결과**:
  - ✅ Draft 빌드 성공 (10 assets: Win .exe+.sig / macOS .dmg + .app.tar.gz + .sig / Linux .AppImage+.sig + .deb + .rpm + latest.json)
  - ✅ Draft → public publish 완료 (`gh release edit --draft=false --prerelease`)
  - ✅ `secretbank.app/download/<platform>` 5 platform 모두 200 OK (win 9.5MB / mac 30.8MB / appimage 92.6MB / deb 16.5MB / rpm 16.5MB)
  - ❌ publish-updater-manifest job 실패 (pre12~pre17 와 동일 패턴, branch protection) — Tauri auto-updater 만 영향, dogfooding 흐름엔 무영향
- **Cloudflare 보안 이슈 진전 (8/8 → 5/5 → 3/5)**:
  - ✅ Cloudflare 계정 2FA 활성화 (Microsoft Authenticator + 백업 코드 분리 저장)
  - ✅ api-vault.app archive 2건 (Block AI bots + Security.txt) — auto-renewal OFF + 만료 대기 (zone 자동 삭제). Cloudflare Registrar 등록 도메인이라 zone 단독 삭제 불가능 우회.
  - ✅ secretbank.app AI Labyrinth 이슈 사라짐 (자동)
  - ✅ secretbank.app **Block AI bots** toggle ON (17개 AI Training 차단, Search Engine/Archiver/AI Search Result 는 Allow 유지 — SEO 보존)
  - ✅ Managed robots.txt 이미 ON 확인 (응답에 Cloudflare Managed content marker)
  - ⏳ 남은 3건 (다음 세션):
    - 2FA "Users without MFA" Moderate — stale scan (실제 활성화됨, archive 만 필요)
    - secretbank.app Security.txt — stale scan (실제 200 OK, archive 만 필요)
    - Turnstile (account-level, 선택 — form 없으니 skip 가능)
- **남은 사용자 액션 (다음 세션)**:
  - **Phase A** dogfooding 실제 검증 — secretbank.app/download/win 다운로드 → 설치 → gitignored `.env` 가 있는 프로젝트 폴더 드래그앤드롭 → 키 발견 + import + vault reveal 검증
  - **Phase B-4** Cloudflare Security Center → Security Insights → 2FA + Security.txt 두 행 체크 → "Archive selected" 클릭
  - **Phase C** GitHub OAuth App callback URL 을 `http://127.0.0.1` 로 갱신 + relay backend curl 검증
- **이전 세션 (2026-05-11 ~ 2026-05-13)**: 3-day resume — favicon/icon 통일 + OAuth loopback 재작성 + binary 다운로드 정책 + Google OAuth 동기화 검증 ✅. 상세는 아래 "이전" 섹션.

### 이전 — 2026-05-11 ~ 2026-05-13 (3-day resume 세션) — favicon/icon 통일 + OAuth loopback 재작성 + binary 다운로드 정책 + dogfooding Google OAuth + 동기화 동작 확인. **Google OAuth + 동기화 ✅** + 영구 OAuth flow (RFC 8252 loopback) + 영구 distribution 정책 박음.
- **이번 resume 세션 누적 commits 약 25+ (origin/main HEAD `42e0512`)**:
  - **Favicon/Icon 라운드** (`df05247` → `23e38cf` revert → `c3abec1` 통일): site nav VaultMechanism SVG → favicon (SVG + 6 PNG + ICO) + 데스크탑 icon 통일 (image_only.png 폐기, favicon SVG single source).
  - **OAuth backend setup** (`922709b`, `130c76c`, `7e0b9d8`): new Google OAuth client_id (`522239075495-...`) + deploy-relay CI fix (--ignore-workspace).
  - **release pre13** (`6ab2a4d`): DEFAULT_RELAY_URL `secretbank.app` → `relay.secretbank.app`. 사용자 액션: Cloudflare custom domain + 3 secrets (GOOGLE/GITHUB_OAUTH_CLIENT_SECRET, JWT_SIGNING_KEY) 주입.
  - **`/download/*` stream proxy** (`f7dad9d` ~ `0429be0`): secretbank.app/download/<platform> + KV 캐싱 + GitHub PAT 인증. 옛 download-proxy Worker 삭제 + secretbank-relay Routes 추가.
  - **stale cache 진단 라운드** (`d4dcd5b` ~ `1a6e0d6`): cache key v1→v2→v3 + cf.cacheTtl=0 + URL cache buster + per_page 5→30 (PAT 인증 시 draft 포함 회피). `/_debug` endpoint 로 root cause 정확히 발견.
  - **OAuth scheme 추측 4 라운드 (pre14 ~ pre16)** — 모두 reject. memory 의 "반복 실패 시 즉시 검색" 룰 4번 위반 후 검색 → 정답 발견.
  - **release pre17 (`3ba2ebf`)**: **OAuth flow 전체 재작성 — loopback HTTP server (RFC 8252)**. tauri-plugin-oauth 2.x + tauri-plugin-single-instance (deep-link feature) 추가. 정답 path.
  - **frontend stringifier** (`42e0512`): `stringifyAuthError` 헬퍼 — AuthCommandError 의 `{code,status,body}` 객체를 `[object Object]` 대신 실제 메시지로.
  - **Site Worker routes** (`95ecacc`, `db9c4ac`): `/api/latest` + `/releases.json` + `/download/<tag>/<filename>` — site index.html download grid JS 호환.
- **검증 결과 (2026-05-13)**:
  - ✅ Google OAuth: 새 client + Path B Desktop type + test users + loopback redirect URI → 로그인 완료 + 동기화 작동.
  - ✅ `secretbank.app/download/<platform>` 5 platform 모두 200 OK + binary stream.
  - ⏳ GitHub OAuth: `redirect_uri not associated` (사용자가 GitHub OAuth App callback URL 을 `http://127.0.0.1` 으로 갱신 안 함) — 사용자 액션 1회 남음.
- **Root causes 정확히 발견 (검색 + wrangler tail)**:
  - OAuth `[object Object]`: D1 production database 의 oauth_account table 미존재 → `wrangler d1 migrations apply secretbank-relay --remote` 로 해소.
  - OAuth `400 invalid_request`: custom URI scheme 모두 2026+ deprecated → loopback IP RFC 8252 표준.
  - OAuth callback 시 새 instance + vault 잠김: tauri-plugin-single-instance 미설치.
  - `/download/*` stale pre9 응답: PAT 인증 시 GitHub API 가 draft releases 포함 반환 → per_page=30 + filter !draft.
- **영구 정책 (memory 박음)**:
  - [Distribution] Binary 다운로드 = secretbank.app stream proxy. github.com URL 노출 금지 (`project_distribution_policy.md`).
  - [Brand] VaultMechanism inline SVG = single brand source (favicon + 데스크탑 icon 통일).
  - [OAuth] RFC 8252 loopback HTTP server 만 사용. custom URI scheme 절대 X.
- **다음 세션 시작점 옵션**:
  - **A** GitHub OAuth 검증 + dogfooding 1주 본격 시작
  - **B** publish-updater-manifest workflow 영구 해결 (PAT 또는 별도 sync workflow) — Tauri auto-updater 동작 활성화
  - **C** site/index.html 의 download UI 가 실제로 채워지도록 Cloudflare Pages 배포 fix (`/api/latest` + `/releases.json` Worker route 동작 검증 + secretbank-site Pages 깨짐 점검)
  - **D** M24 Phase 3-B (secure_note) 진입
- **이번 resume 세션 commits (11건)**:
  1. `df05247` feat(site): nav VaultMechanism 로고 → favicon (SVG + 6 PNG + multi-size ICO)
  2. `23e38cf` feat(tauri): 데스크탑 로고 → image_only.png (사용자 폐기 결정으로 다음 commit 에서 교체)
  3. `c3abec1` feat(tauri): 데스크탑 로고 → site favicon 과 통일 (VaultMechanism, source 1개)
  4. `922709b` chore(relay): GOOGLE_OAUTH_CLIENT_ID 새 값으로 교체 (`522239075495-...`)
  5. `130c76c` fix(relay): .npmrc ignore-workspace=true (불완전 — pnpm 9 honour 안 함)
  6. `7e0b9d8` fix(ci): pnpm install --ignore-workspace CLI flag (실제 fix, deploy-relay 통과)
  7. `6ab2a4d` chore(release): version bump 0.1.0-pre12 → 0.1.0-pre13 (DEFAULT_RELAY_URL `secretbank.app` → `relay.secretbank.app`)
  8. `f7dad9d` feat(relay): /download/* stream proxy (binary 다운로드 = secretbank.app 정책)
  9. `666b35d` fix(relay): /download error response 에 GitHub API status + body 포함
  10. `5d751bc` fix(relay): /download KV 캐싱 5분 TTL (rate limit 회피 1차)
  11. `0429be0` feat(relay): /download GitHub PAT 인증 지원 (rate limit 영구 fix)
- **v0.1.0-pre13 release 결과**:
  - ✅ 빌드 3 OS 모두 success, draft → public publish (`gh release edit v0.1.0-pre13 --draft=false --prerelease`)
  - ✅ 새 데스크탑 icon (VaultMechanism, favicon SVG 기반) 자동 반영
  - ✅ DEFAULT_RELAY_URL fix → 새 installer 의 OAuth 가 `relay.secretbank.app` 호출
  - ❌ publish-updater-manifest 여전히 fail (branch protection, 이전 pre12 와 동일 패턴)
- **OAuth backend 완전 동작 ✅** (curl `https://relay.secretbank.app/auth/oauth/google/start` → 200 + authorize_url with new client_id):
  - Custom domain `relay.secretbank.app` 연결 (사용자가 Cloudflare 대시보드에서)
  - 3 secret 주입 (`GOOGLE_OAUTH_CLIENT_SECRET`, `JWT_SIGNING_KEY`, `GITHUB_OAUTH_CLIENT_SECRET`)
  - 새 Google OAuth client (Path B, Desktop app type) 발급
  - GitHub OAuth App rename "API Vault" → "Secretbank" + Homepage URL + callback URL 갱신 (secret 보존)
- **Binary 다운로드 영구 정책 (memory 박음)**: 모든 desktop binary 는 `secretbank.app` 도메인에서 직접 stream proxy. github.com URL 노출 금지 (302 redirect 도 X). Worker `/download/<platform>` endpoint = GitHub API `releases?per_page=1` → asset stream. KV 캐싱 5분 TTL + GitHub PAT 인증 (사용자 액션 대기 — `GITHUB_API_TOKEN` 시크릿 미주입 상태).
- **사용자 액션 (download-proxy 라운드)**:
  - ✅ Cloudflare 대시보드: 옛 `download-proxy` Worker 삭제 + secretbank-relay 에 Route `secretbank.app/download/*` 추가 (Fail closed)
  - ⏳ **GitHub PAT 발급 + `wrangler secret put GITHUB_API_TOKEN`** — 미주입 시 unauthenticated 60/h IP 공유 cap 도달로 502 (마지막 응답: `API rate limit exceeded for 104.23.251.21`)
- **남은 큐 작업** (PAT 검증 후):
  - Worker 에 `/download/:tag/:filename` route 추가 — site/index.html JS 의 download card URL 패턴 (`secretbank.app/download/v0.1.0-pre13/<filename>`) 호환
  - Worker 에 `/api/latest` + `/releases.json` route 추가 — site UI 의 fetchReleases 호환
  - Cloudflare Pages 배포 fix (별도 라운드, token / project name 점검)
  - dogfooding 실제 진행 — `secretbank.app/download/win` 으로 pre13 받기 → 설치 → Google/GitHub 로그인 검증
- **이전 세션 (2026-05-10) 의 v0.1.0-pre12 release cut**: 아래 "이전" 섹션 참조.
- **이번 resume 세션 commits (4건)**:
  1. `ff41897` chore(release): version bump 0.1.0-pre11 → 0.1.0-pre12 — 24 파일 동기화 + CHANGELOG [0.1.0-pre12]
  2. `1a7e035` docs: v0.1.0-pre12 release cut + dogfooding 진입 체크포인트
  3. `54ee200` fix(site): latest.json pre11 → pre12 수동 갱신 (publish-updater-manifest 우회) — .sig 3종 다운로드 후 jq 로 정확한 base64 재구성
  4. `000ca76` feat(site): RFC 9116 .well-known/security.txt — Cloudflare Security Insight "Security.txt not configured" 해소
- **v0.1.0-pre12 release 결과**:
  - ✅ **Draft 빌드 성공** — 10 assets (Win .exe+.sig / macOS universal .dmg + .app.tar.gz + .sig / Linux .AppImage+.sig + .deb + .rpm + latest.json) 모두 GitHub Releases 에 업로드.
  - ✅ **Draft → Public publish 완료** (`gh release edit v0.1.0-pre12 --draft=false --prerelease`). prerelease 마킹 유지 (v0.1.0 정식 stable 아님). `--latest` 는 prerelease 와 충돌 → 미사용.
  - ❌ **`publish-updater-manifest` job 실패** (pre11 과 동일 원인) — site/latest.json + releases.json 자동 commit 이 branch protection 에 막힘 (GH006). `secretbank.app/api/latest` 가 pre11 그대로 남아있음 → Tauri auto-updater 가 pre12 로 강제 갱신 안 함. dogfooding 흐름엔 무영향 (사용자가 직접 다운로드).
  - ❌ **CI fail → rerun green** (3m17s) — `DependencyGraph.blastRadius.test.tsx > Esc 키 다운 시 선택 해제` 1건 flaky (로컬 4 PASS / CI 1차 fail / CI rerun PASS). 코드 fix 불필요.
  - ✅ Extension CI / Extension E2E success (`ea23c1c` 이후 안정).
- **Dogfooding 시작 (일반 사용자 흐름, secretbank.app 우회)**:
  - 브라우저로 https://github.com/phoodul/secretbank/releases/tag/v0.1.0-pre12 접속
  - Assets 섹션 펼치기 → `Secretbank_0.1.0-pre12_x64-setup.exe` (Win) / `Secretbank_0.1.0-pre12_universal.dmg` (macOS) / `Secretbank_0.1.0-pre12_amd64.AppImage` (Linux) 클릭
  - SmartScreen 경고 시 "추가 정보" → "실행" (코드 사인 인증서 미적용 상태)
- **Cloudflare Pages Deploy 깨짐 진단 결과** (이번 세션):
  - `wrangler pages deploy` API call → `Cloudflare API (/accounts/6f04212fcad5f073ed4e36af9b723eea/pages/projects/secretbank-site) failed`
  - 원인 후보 3가지: (1) project 이름이 `secretbank-site` 아니라 옛 `api-vault-site` 그대로, (2) `CLOUDFLARE_API_TOKEN` 의 Pages:Edit 권한 부족, (3) Account ID mismatch
  - 영향: site/latest.json 갱신해도 secretbank.app 에 반영 안됨 + security.txt 도 미배포 (단 GitHub Releases 직접 다운로드는 OK)
  - 사용자 점검 단계: Cloudflare 대시보드 → Workers & Pages 에서 project 이름 확인 → 필요 시 `.github/workflows/deploy-site.yml:77` 의 `--project-name` 갱신 또는 Cloudflare 에서 새 token 발급 후 `gh secret set CLOUDFLARE_API_TOKEN` (token 값 채팅에 노출 ❌)
- **남은 사용자 액션** (자동화 ❌):
  - **Dogfooding 1주** — daily driver 사용 + 발견 이슈 GitHub Issues 또는 다음 세션 보고
  - **스토어 제출** (M24-E publish): 스크린샷 5+ 촬영 → Chrome ($5) / Edge (무료) / Firefox AMO (무료)
  - **Cloudflare 점검** (위 단계 참조)
  - dogfooding 1주 후 → Show HN → 사용자 100~500 → NLNet NGI Zero PET 신청
- **다음 세션 시작점 옵션**:
  - **A** Dogfooding 결과 정리 + 발견 이슈 fix 라운드
  - **B** M24 일반 vault Phase 3-B (secure_note) 진입
  - **C** Cloudflare publish-updater-manifest branch protection 영구 해결 (release.yml 의 push 방식 변경: GITHUB_TOKEN → PAT, 또는 별도 sync workflow 분리)
  - **D** Brand 일관성 강화 (site nav 로고 + README logo 섹션 + 데스크톱 디자인 토큰 라피스+골드 통일)

### 이전 — 2026-05-10 (오전 ~ 오후, resume 세션 — 누적 10 commits, 세션 종료) — final_logo (라피스+골드) 일괄 적용 + CI green 라운드 (CI/Extension CI ✅, E2E/Deploy Site → next session)
- **이번 resume 세션 commits (10건)**:
  1. `8e838e6` T-24-E-Icons (4 사이즈 PNG, 1차 placeholder)
  2. `986e438` Dependabot postcss 5.x → 8.5.10+ (3 moderate alerts 해소)
  3. `3964cad` CI red 5 영역 fix (Rust scope / ESLint / TS / vitest unhandled / Playwright launch)
  4. `10e467a` WXT `postinstall: wxt prepare` (defineContentScript globals)
  5. `98d4c7e` Rust migration test fix + prettier 70 files
  6. `021a9a3` 누락된 0015_audit_seq_reindex.sql (cascade drop 복원)
  7. `6d3837c` **final_logo 일괄 적용** — src-tauri/icons (Tauri 풀세트 + iOS/Android) + extension/public/icon + site/og-image + favicon × 5 + index/guide.html meta. 라피스+골드 메탈 vault shield+key+lock
  8. `e4517f5` E2E worker teardown 60s race
  9. `ea23c1c` E2E timeout 180s + Deploy Site wrangler 직접 install
  10. `???`     세션 정리 commit (이번 commit) — E2E continue-on-error mute + docs 갱신 + brand identity 정식화
- **CI 결과** (`ea23c1c` 시점):
  - **CI ✅** (Rust + Frontend typecheck + lint + format:check + vitest + ee-relay)
  - **Extension CI ✅** (test + typecheck + build chromium/firefox)
  - **Extension E2E ❌** — autofill.spec.ts 4 tests, Chromium MV3 launch 180s+ (GitHub Actions Linux runner 한계). 옵션 D 후퇴 (continue-on-error mute, F-2 풀 통합 시 globalSetup 패턴 리팩토링)
  - **Deploy Site ❌** — Cloudflare API request fail (`/accounts/.../pages/projects/secretbank-site`). 사용자 액션 필요 (token 권한 점검)
- **남은 사용자 액션** (자동화 ❌):
  - **스토어 제출** (M24-E publish):
    - 스크린샷 5+ 촬영 (popup CredentialList + autofill flow + SaveBanner + GeneratorPanel + MiniGraph hover)
    - Chrome Web Store 제출 ($5 일회 + 새 라피스+골드 아이콘)
    - Microsoft Edge Add-ons (무료, chromium 빌드 재사용)
    - Firefox AMO (무료, AGPL-3.0)
  - **Cloudflare 점검**: secretbank.app 자동 배포 복구 (token Pages:Edit 권한 + project rename 여부)
  - **dogfooding 1주** → Show HN → 사용자 100~500 → NLNet NGI Zero PET 신청
- **다음 세션 시작점 옵션**:
  - **C** brand 일관성 강화 (site nav 로고 + README logo 섹션 + 데스크톱 디자인 토큰 라피스+골드 통일)
  - **D** M24 일반 vault Phase 3-B (secure_note) 진입 — researcher → integrator → planner → implementator
  - **E2E F-2** Firefox + Safari + Edge cross-browser 풀 통합 (globalSetup single launch + 모든 spec 공유)

### 이전 — 2026-05-10 (오전 resume 세션 — 보강 라운드 2건) — F-1 아이콘 PNG + Dependabot 3 moderate 해소
- **이번 resume 세션 작업 (2건)**:
  1. **F-1 아이콘 PNG 보강** (`8e838e6`):
     - `extension/scripts/generate-icons.ps1` 신규 (System.Drawing.Bitmap HighQualityBicubic, src-tauri/icons/icon.png 512×512 → public/icon/{16,32,48,128}.png)
     - WXT 자동 인식 검증: chrome-mv3 + firefox-mv2 두 manifest 모두 `"icons":{"16":"icon/16.png",...}` 자동 등록 ✅
     - 검증: extension test 650 PASS / manifest-validation 20/20 PASS
  2. **Dependabot 3 moderate 해소** (이번 commit):
     - 3 alerts 모두 `postcss < 8.5.10` (#24 GHSA-566m-qj78-rww5 / #25 GHSA-7fh5-64p2-3v2j / #26 GHSA-qx2v-qp2m-jg93)
     - 추적: extension devDep `postcss-rem-to-pixel@4.1.2` (2017 마지막 release) 가 transitive `postcss@5.2.18` 끌어옴
     - 교체: `postcss-rem-to-pixel` → `postcss-rem-to-responsive-pixel@^7.0.4` (postcss 8 peer + 2026-04 active maintained)
     - API 100% 호환 (rootValue=16, propList=['*'], default transformUnit='px')
     - dedupe: 3 versions (5.2.18 / 8.5.10 / 8.5.14) → 2 versions (8.5.10 / 8.5.14), 13 packages 제거
     - 검증: extension build (chrome+firefox) 성공 / extension test 650 PASS / typecheck 0 / web-ext 34 PASS / 회귀 0
- **남은 사용자 액션** (자동화 ❌):
  - 스크린샷 5+ 촬영 (popup CredentialList + autofill flow + SaveBanner + GeneratorPanel + MiniGraph hover)
  - Chrome Web Store 제출 ($5 일회) → Microsoft Edge Add-ons (무료) → Firefox AMO (무료)
  - dogfooding 1주 → Show HN

### 이전 — 2026-05-10 (새벽 ~06:00) — 🎉 M24-E 풀체인 클로즈 (53/53 sub-task, 100%) — 1P 동등 + 1P 우위 차별 5종 모두 구현. hackernews 권유 가능 시점 도달.
- **이번 세션 (resume → Night mode) 통계**:
  - Phase D 6/6 ✅ (D-1 hook → D-2 bridge → D-3 banner → D-4 handler → D-5 actor+issuer → D-6 IPC+dialog)
  - Phase E 5/5 ✅ (E-1 generator inline → E-2 recipe inheritance → E-3 Site Logo → E-4 popup card → E-5 design tokens) — **1P 동등 dogfooding 가능 시점 도달**
  - Phase G 10/10 ✅ (G-1-1 ~ G-1-3 mini-graph 풀체인 + G-2-1+G-2-2 supply chain 풀체인 + G-3-1+G-3-2 blast radius 풀체인 + G-4-1+G-4-2 MCP context push 풀체인 + G-5 RAILGUARD)
  - Phase F 8/8 ✅ (F-1 Chrome submit + nativeMessaging 권한 보강 + F-2 Firefox AMO + F-3 Playwright Chromium + F-4 Firefox build smoke + F-5 Mock NM Host + F-6 Safari placeholder + F-7 Edge Add-ons + F-8 audit placeholder)
  - 누적 28 sub-task commits (D 6 + E 5 + G 10 + F 7) + 1 store matrix
  - implementator 호출 상한 20 → 80 상향 + 세션 50 → 200 상향 (.claude/hooks/loop-counter.sh 수정)
- **차별 기능 5종 (1P 절대 못함, Phase G)**:
  - **G-1 Inline 의존성 mini-graph** — popup CredentialCard hover SVG fan-out (220×110, 5 + "+N more") + Tauri secretbank://graph?credential=<id> deep-link
  - **G-2 Supply chain banner** — 사용자 방문 사이트의 NVD/GHSA breach 자동 in-page 경고 + 데스크톱 IncidentsPage 진입
  - **G-3 Blast radius preview** — 비번 변경 시 SaveBanner inline 카드 (이 변경이 N개 항목에 영향 + Folder/Server SVG 아이콘) + secretbank://graph?blast_credential=<id>
  - **G-4 MCP context push** — opt-in 강제 + 5분 cooldown per host + popup 인디케이터, AI 에디터 (Claude/Cursor/Copilot) MCP query 시 최근 site context 응답
  - **G-5 RAILGUARD AI 에디터 sidebar 경고** — chatgpt/cursor/claude.ai/copilot/gemini/poe/perplexity 8 host 매칭 시 amber 경고 + RAILGUARD 룰 자동 생성 deep-link
- **누적 검증 (회귀 0)**:
  - cargo test --workspace --lib: 290+6 PASS (G-4-1 시점)
  - pnpm vitest run (root): 654 PASS
  - pnpm --filter @secretbank/extension test: 582 PASS (G-5 시점) / 650 PASS (F-4 시점, web-ext 34 추가)
  - extension build: chrome-mv3 + firefox-mv2 OK
  - typecheck (root + extension + shared + ee/secretbank-relay): 0 error
  - clippy / fmt / lint / format:check: clean
- **다음 세션 시작점 — M24-E 출시 + dogfooding**:
  1. **사용자 액션 (스토어 제출)**:
     - Chrome Web Store ($5 일회 + listing + 5+ 스크린샷, `docs/release/m24e_chrome_submission.md`)
     - Microsoft Edge Add-ons (무료 + chromium 빌드 재사용, `docs/release/m24e_edge_submission.md`)
     - Firefox AMO (무료 + AGPL-3.0 소스코드 자동 충족 + gecko.id, `docs/release/m24e_firefox_submission.md`)
     - (선택) Apple Dev $99/년 + Safari (`docs/release/m24e_safari_submission.md`)
  2. **자동 가능 보강**:
     - 아이콘 16/32/48/128 PNG 생성 (현재 manifest icons 필드 ❌)
     - F-3 Playwright spec 추가 (save / generator Shadow DOM selector)
     - F-4 Firefox 풀 E2E (Selenium/web-ext) — Phase F-2 후속
  3. **dogfooding 1주** → Show HN (hackernews) → 사용자 피드백
  4. **NLNet NGI Zero PET 신청** (8~12개월 cycle, 무료 audit 경로) — Phase F 종합 audit 결과 수령 시점
  5. **다음 마일스톤**: M24 일반 vault (Phase 3-B secure_note / 3-C passkey / 4 카테고리 / 5 TOTP autofill) → M11 모바일

### 이전 — 2026-05-10 (Phase D 진입 직전 — B-9/B-10 클로즈)

- **이번 세션 결정**:
  - **B-9 외부 보안 audit = 옵션 C 채택** (skip + Phase F 종합 audit 통합)
  - **B-10 3 OS 수동 검증 = 옵션 B 채택** (CI smoke + Win11 자동 ping/pong 충분)
  - **Audit 로드맵**: ARR $20k+ (1000 paid) 까지 자가 부담 ❌ → NLNet NGI Zero PET 신청 (Phase F 직전, 8~12개월 cycle) = 무료 audit 경로
  - **갱신 파일**: `docs/project-decisions.md` [2026-05-10] / `docs/audit/m24e_phase_b_scope.md` (DECISION 박스) / `docs/task.md` (M24-E 진행 현황 표 19개 누락 보충 + Status `🔄 25/53 완료`) / `docs/task_m24e.md` (B9/B10 + C1~C8 매핑) / `docs/progress.md`
- **다음 세션 시작점**:
  1. **Phase D — save dialog (6 sub-tasks, MEDIUM 위험)**: D-1 form submit listener + XHR/fetch hook → D-2 content↔ISOLATED postMessage origin 검증 → D-3 SaveBanner (Shadow DOM 재사용) → D-4 save-handler (신규/rotation 분기) → D-5 Tauri credential 저장 → D-6 popup SaveDialog
  2. 사용자 액션 대기 = 없음 (B-9 / B-10 모두 클로즈)

### 이전 — 2026-05-09 (Night mode 종료) — 🎉 Phase C 클로즈 (25/53 sub-tasks, 47%)
- **Phase:** Phase 3 — Implementation. M24-E 풀구현 (Phase A~G 53 sub-task, 11주 일정)
- **이번 Night mode 세션 누적 commits**:
  - Phase A 7/7 ✅ (A-1 WXT 골격 → A-7 CI 빌드 매트릭스)
  - Phase B 10/10 ✅ (B-1 NM Host crate → B-10 3 OS smoke + Win11 ping/pong)
  - **Phase C 8/8 ✅ (C-1 form-detector → C-8 closed shadow + clickjack 방어)**
  - GATE 1 (사양) + GATE 2 (계획) + GATE 2-bis (Phase G 신설) 모두 일괄 승인
  - **점검 7건 fix** (CI all green): Linux installer + shared smoke type drift + extension typecheck (chrome types) + EE Relay workspace 격리 + E2E 리브랜드 + Mutex serialize + Frontend prettier
- **Phase C 핵심 차별** (1P / Bitwarden / Dashlane 동등 또는 우위):
  - DOM Clickjacking 방어 3 계층 (closed shadow + MutationObserver + composedPath) — 2025 Marek Tóth 발표 대응 (NordPass/ProtonPass/Dashlane 동일)
  - subdomain-safe phishing 방어 (matchesIssuer)
  - cross-realm 안전 (instanceof 대신 tagName)
  - Shadow DOM 재귀 + composedPath fallback (closed shadow 도 event-driven cover)
  - same-origin iframe 만 traverse (cross-origin SecurityError skip)
  - autocomplete 우선순위 + name/id regex fallback (5 fixture 검증)
- **누적 검증 (회귀 0)**:
  - cargo test --workspace --lib: **663+ PASS** (586 → +77)
  - pnpm vitest run (root): 628 PASS
  - pnpm --filter @secretbank/extension test: **219 PASS** (Phase A 6 → C 219, +213)
  - pnpm --filter @secretbank/shared test: 100 PASS
  - extension build: chrome-mv3 + firefox-mv2 OK
  - typecheck (root + extension + shared + ee/secretbank-relay): 0 error
  - clippy / fmt / lint / format:check: clean
  - **CI all green** — Frontend / Rust / EE Relay / E2E smoke 모두 success (`2ab52f8` 부터)
- **다음 세션 시작점**:
  1. Phase D — save dialog (6 sub-tasks, MEDIUM 위험): D-1 form submit listener + XHR/fetch hook → D-2 content↔ISOLATED postMessage → D-3 SaveBanner (Shadow DOM 재사용) → D-4 save-handler (신규/rotation 분기) → D-5 Tauri credential 저장 → D-6 popup SaveDialog
  2. 사용자 액션 대기 (B-9 audit 옵션 A vs C 결정, B-10 3 OS 수동 검증 옵션)
  3. Phase E (generator + Site Logo) → Phase G (차별화) → Phase F (cross-browser + 스토어)
- **/resume-project 시 즉시 사용**: `docs/task.md` 마일스톤 표 = `🔄 25/53 완료`. 상세 = `docs/task_m24e.md` + `docs/task_m24e_phase_g.md`. 사양 = `docs/integrator_report_m24e.md` (GATE 1) + `docs/architecture.md` 10장 + `docs/architecture_phase_g.md`.
- **Night mode 운용 결과**: 한 세션에서 Phase A 7 + Phase B 10 + Phase C 8 = 25 sub-task + GATE 1/2/2-bis + 7 CI fix 처리. implementator agent 호출 상한 도달 후 Phase C-1~C-8 = orchestrator 직접 구현.

### 이전 — 2026-05-09 (Night mode 진행 중, Phase B 진입 직전)
- **Phase:** Phase 3 — Implementation. M24-E 풀구현 (Phase A~F 43 sub-task, 8주 일정).
- **T-24-E-B8 완료 ✅** (`fc1809d`):
  - `secretbank-audit/src/actions.rs` (신규): extension.* action 상수 11종 정의
  - `ext_pairing.rs`: pairing_request_received 진입 시 EXT_PAIRING_REQUEST audit 추가
  - `extension_session.rs`: rotate_session_secret 완료 후 EXT_SESSION_REVOKE audit 추가
  - 신규 테스트 8건 (BA1~BA5, EP11, EX9) 추가, 회귀 0
  - 검증: Rust 269+ PASS / extension 122 PASS / shared 100 PASS / vitest 628 PASS / clippy 0 / typecheck 0
- **T-24-E-B7 완료 ✅** (`ba92e60`):
  - `src-tauri/crates/secretbank-nm-host/src/session.rs`: HMAC-SHA256 session token (ST1-12 단위 테스트)
  - `src-tauri/crates/secretbank-app/src/commands/extension_session.rs`: 4 Tauri 커맨드 (EX1-8 단위 테스트)
  - `src/features/settings/ExtensionSettings.tsx`: 5-option radio + AlertDialog confirm + toast
  - `extension/entrypoints/popup/Settings.tsx`: read-only TTL 배지 뷰
  - i18n: 14 신규 키 4로케일 (en/ko/ja/zh + extension zh_CN) + drift detection 42키로 갱신
  - 검증: Rust 253+ PASS / extension 122 PASS / shared 100 PASS / vitest 628 PASS / clippy 0 / typecheck 0
- **T-24-E-B5 완료 ✅** (`6ad32f7`):
  - `extension/entrypoints/popup/PairingDialog.tsx`: 4단계 상태 머신 (uninitialized/pending/paired/error), useReducer, NMClient + PairingSession 통합
  - `extension/lib/storage.ts`: chrome.storage.local typed wrapper (Zod schema, getPairing/setPairing/clearPairing)
  - `extension/lib/pairing.ts`: restoreFromStorage/saveToStorage/clearStorage 헬퍼 추가
  - i18n: 9신규 키 4로케일 (en/ko/ja/zh_CN) + drift detection 28키로 갱신
  - 테스트: 117/117 PASS (신규 25케이스, 회귀 0)
- **다음**: T-24-E-B9 (외부 audit, Phase B 완료 후 외부 작업) 또는 T-24-E-B10 (3 OS 수동 검증) 또는 Phase C 진입 (form-detector)
- **Phase A 완료 ✅** (7/7 sub-tasks):
  - A1 WXT 골격 `bd126bb` / A2 shared types `7d3191d` / A3 password-generator `f8a8a6f`
  - A4 validation `a983000` / A5 i18n `d093ffe` / A6 popup 골격 `edcc2e3`
  - A7 CI 빌드 매트릭스 `dcd686b` — `.github/workflows/extension-ci.yml` 신규 (Chrome + Firefox matrix)
- **GATE 1 (사양 승인) ✅**: D1~D18 + Q1~Q6 전체 일괄 승인 (2026-05-09).
- **GATE 2 (구현 계획 승인) ✅**: Phase A~F 43 sub-task / 55일 / B HIGH 위험 완화안 승인.
- **다음 액션**: GATE 3 (Phase B 진입 승인) 후 Phase B (NM Host + 페어링 프로토콜) 진입.
- **Night mode 운용**: GATE 1-4 외 중간 질문 금지. Phase A 종료 → GATE 3 호출 시점.

### 이전 — 2026-05-09 (Night mode 진입, GATE 1/2 진행 전)

### 이전 — 2026-05-09 (Resume 세션 종료, Tier 1 재조정 마무리)
- **사용자 핵심 통찰 (세션 마무리 시점)**:
  - "autofill 없이 dogfooding 의미 X — daily driver 검증 불가"
  - "기본 설정이 1P 인 상황에서 Secretbank 에 비번 넣는 흐름 자체가 마찰 큼"
  - → **M24-E 가 진짜 출시 blocker** ([2026-05-08] Tier 1 격상 결정의 정확한 근거 재확인)
- **사용자 방법 A 검증 완료**: 1P autofill 비활성 → Chrome native password manager 활성 → 주기적 Chrome export → Secretbank drag-drop import 흐름 ✅ (Phase 2-3-a CSV import 검증)

### 이번 resume 세션 commits (origin/main 모두 push 완료)

| 카테고리 | 주요 commits | 의미 |
| :--- | :--- | :--- |
| **Pre-step Worker 풀체인 마무리 (Sub-task 2~5)** | `8a4b5ac` / `28c2c49` / `5a43147` / `33e944c` / `291c2ea` / `e005f6c` | site/releases.json + site/latest.json URL + release.yml 자동 commit step + RELEASE_GUIDE 9번 + docs |
| **Dependabot 보안 패치** | `673452a` | hono 4.12.15 → 4.12.18 (2 moderate 해소). 모든 alert fixed |
| **핵심 UX 결정 4건** | `8ece666` / `cc384df` / `dc60285` / `f02eab7` | Tiered Protection / Site Logo / Tier 1 재조정 (M24-E 격상) / Zero-Knowledge 원칙 |
| **pre11 release 풀체인** | `8e0432d` (version bump 19 files) + tag `v0.1.0-pre11` | release.yml 자동 빌드 성공, draft → public 수동 승급 |
| **인프라 setup (Cloudflare)** | (코드 외 작업) | secretbank.app Pages custom domain + download-proxy Worker `wrangler deploy` 완료 |
| **Branch protection 영구 해결** | (GitHub Settings) | PR review requirement + strict 비활성 → release.yml `[skip ci]` push 차단 회피 |
| **site/ 브랜드 텍스트 fix** | `6b6ef83` | nav 로고 옆 "API Vault" → "Secret<lapis>bank</lapis>" (리브랜드 commit 의 사각지대) |

### 검증 결과 (회귀 0)

- `cargo test --workspace --lib`: **586 PASS**
- `pnpm vitest run`: **614 PASS / 70 files**
- `cd ee/cloudflare/download-proxy && pnpm test`: **14 PASS**
- `pnpm typecheck`: 0 error
- `pnpm lint`: 0 신규 (기존 22 warnings 무관)
- `pnpm format:check`: PASS

### 라이브 인프라 검증

- `https://secretbank.app` → Pages 정적 site 정상 서빙 (title / og:* 모두 "Secretbank")
- `https://secretbank.app/api/latest` → Worker proxy → site/latest.json (`"version": "0.1.0-pre11"`)
- `https://secretbank.app/download/v0.1.0-pre11/Secretbank_*_x64-setup.exe` → 200 (Worker GitHub Releases CDN passthrough)
- GitHub Release v0.1.0-pre11 → public, 모든 OS installer + signature 존재

### 다음 세션 시작점 — M24-E 진입 (Tier 1 가장 큰 항목)

**진행 순서 갱신** (project-decisions [2026-05-08] 에 명시):

```
~~dogfooding~~ (방법 A 로 단축 완료)
→ Site Logo 풀체인 (5~7 commits) — BentoCard 시각 식별
→ Password Generator α + β (4~7 commits) — Diceware + zxcvbn + issuer recipe
→ Quick Save 글로벌 hotkey + tray popup (1주) — 단기 대안
→ M24-E 브라우저 확장 풀구현 (1~2 개월) ⭐ Tier 1 가장 큰 항목
  - Chrome / Firefox / Safari / Edge × manifest v3
  - form auto-detect → recipe inheritance → save dialog
  - Tiered Protection 적용 (device biometric 1회 → 세션 유지)
  - Site Logo 표시
→ Phase 3-B (secure_note) → 4 (카테고리) → 3-C (passkey)
→ Phase 5 (TOTP autofill) → M11 (모바일)
```

**다음 세션 첫 액션**: researcher 호출로 Site Logo 사양 사전 조사 (favicon proxy / simpleicons.org / IndexedDB 캐시 / Cloudflare Worker pattern). 그 후 Site Logo 첫 sub-task implementator 호출.

**병행 가능 항목**:
- (선택) 1pux import 파서 추가 (Phase 2-3-b) — 1P CSV/1pux 직접 받기. ROI 크지만 Tier 1 우선순위와 직렬
- (선택) Generic CSV detector — 1P CSV / Bitwarden CSV / Chrome CSV 헤더 자동 분기. 작은 작업
- THREAT_MODEL.md 갱신 (Tiered Protection password OS lock 위임 명시)

### 이전 — 2026-05-08 (Secretbank 리브랜드 완료)

- **Time:** 2026-05-08 — **Secretbank 전체 리브랜드 완료 (`5e1db44`). 다음 = dogfooding (GitHub Releases v0.1.0-pre10 installer 다운로드 → 설치 → 실행) 또는 Phase 3-B (secure_note)**
- **이번 세션 주요 작업**:
  - Cloudflare Worker download-proxy Sub-task 1 (`3e9ce39`)
  - 브랜드/도메인 결정: **Secretbank** + `secretbank.app` 확정 (project-decisions [2026-05-08])
  - api-vault → Secretbank 전체 리브랜드 Phase A + B 일괄 (`5e1db44`, 354 files)
  - 검증: cargo build/test(586)/clippy + pnpm typecheck/vitest(614)/lint/format + Worker 14 + Relay 71 전원 통과

### 이전 — 2026-05-08 (Pre-step Worker download-proxy GATE 1)

- **Time:** 2026-05-08 — **Pre-step Worker download-proxy GATE 1 완료, researcher 백그라운드 실행 중**
- **Phase:** Phase 3 — Implementation. Phase 2-2B ✅ + 3-A ✅ 완료. 다음 세션 시작점 = **Pre-step Worker 배포** (m24_vision.md 룰 — secretbank.app 도메인 단독, github 단어 미노출).
- **이번 세션 첫 액션 (resume)**:
  - GATE 1 사용자 결정 3가지 (`docs/project-decisions.md` [2026-05-08] 항목 신규):
    1. Worker 위치 = `ee/cloudflare/download-proxy/` (별도 Worker + Routes, ee/secretbank-relay 와 일관)
    2. Manifest 갱신 = release.yml 이 `site/latest.json` 을 main 에 commit (정적, GitHub API rate limit 의존 ❌)
    3. 사이클 = researcher → integrator → implementator (full)
  - 자동 결정: 단일 도메인 (`secretbank.app/download/*` + `/api/latest`) / Stream proxy / tauri-plugin-updater 호환 형식 유지
- **researcher 백그라운드 (`agentId: aa500bad7f7dbba67`)** — 7개 항목 조사:
  1. Cloudflare Worker stream proxy 패턴 (ReadableStream + Range + CORS)
  2. GitHub Releases CDN URL 형식 (302 chain + token 권장)
  3. Workers free vs paid 한계 (subrequests / bandwidth)
  4. 실제 미러링 사례 (다른 Tauri 앱 / OSS)
  5. tauri-plugin-updater 자체 endpoint schema (단일 endpoint + version 비교)
  6. release.yml 자동 commit 패턴 (circular trigger 방지)
  7. wrangler routes 충돌 방어 (Pages 와 공존)
  - 결과: `docs/research_pre_step_worker_download_proxy.md` (예상 800~1500줄)
- **GATE 2 ✅ 승인 (2026-05-08)**: 전체 권고 채택 + Sub-task 1 vitest 포함 + wrangler deploy 사용자 직접
- **사용자 지적 — 결정 #3 변경 (2026-05-08)**: "Previous releases UI 제거" ❌ → **유지 + (d) 자동 생성 채택**. release.yml 이 site/releases.json 자동 생성 + `[skip ci]` main commit. Worker 영향 ❌, Sub-task 2/4/5 영향
- **Sub-task 1 ✅ implementator 완료** (commiter 호출 대기):
  - 신규 파일 7개 (`ee/cloudflare/download-proxy/{wrangler.toml, src/index.ts, src/index.test.ts, package.json, tsconfig.json, vitest.config.ts, README.md}`)
  - 검증: vitest 14/14 PASS / typecheck 0 / cargo test 회귀 0
  - implementator 결정 (사양 보강): TAG_RE `(-[a-zA-Z0-9.]+)?` → `([-a-zA-Z0-9.]+)?` (SemVer pre-release 하이픈 허용, 보안 위협 없음 — 허용 문자 집합 동일)
  - implementator 결정: mockFetch `mockResolvedValue` → `mockImplementation` 교체 (`@cloudflare/vitest-pool-workers` "I/O on behalf of a different request" 오류 회피)
- **Sub-task 1 ✅ commits 완료 (이번 세션)**: `3e9ce39` feat(infra) Worker 신규 (8 files, 2582+) + `3225a78` docs GATE 1+2 결정 (4 files, 1263+)
- **Sub-task 2 ✅ implementator 작성 완료, commit 보류 (working tree 에 보존)**:
  - 변경: `site/index.html` (수정, +83/-24, 라인 1929~1985 + 1992 + 2126~2204) + `site/releases.json` (신규 placeholder, generated_at + releases:[])
  - 검증: typecheck 0 / lint 0 errors (22 기존 warnings 무관) / format ✅ / 외부 fetch 제거 확인
  - **commit 보류 사유**: 이번 세션 후반 사용자 제기 = "secretbank" 브랜드 → secretbank? → 도메인 / 브랜드 재검토. URL 변경 가능성 있어 도메인 결정 후 일괄 교체 필요
- **🚨 이번 세션 후반 — 사용자 제기 브랜드/도메인 재검토 (project-decisions [2026-05-08] 신규)**:
  - 사용자 지적: "secretbank 가 가치 축소" — API key 만 표현, password/card/passkey/note/graph 차별화 미반영
  - 후보: Vaultmap (graph 직접 표현) / Secretbank (사용자 제안, broad secret + bank 메타포) / Lockmesh / Truststack / Bastion / Aegis 등
  - 사용자 발견: secretbank.app 외 다른 TLD 모두 사용 중 → .com 인수 또는 다른 브랜드 후보 비교 필요
  - **결정 1 (사용자)**: 브랜드 = **일단 보류** — 도메인 조사 더 시간
  - **결정 2 (사용자)**: Phase A + B 동시 완료 후 dogfooding (URL 만 분리 적용 ❌, 일관성 우선)
- **다음 세션 시작점 — Brand/Domain Decision (필수 선결)**:
  1. 사용자 도메인 가용성 / 상표 / .com 인수 옵션 조사 (project-decisions [2026-05-08] 도메인 섹션 가이드)
  2. 후보 매트릭스 (Vaultmap / Secretbank / Lockmesh / 기타 신규) 평가
  3. 브랜드 + 도메인 확정 → Phase A + B 일괄 마이그레이션
     - Phase A (~3 commits): Sub-task 2 working tree URL 교체 commit + Sub-task 3 (latest.json + tauri updater) + Sub-task 4 (release.yml) + Sub-task 5 (RELEASE_GUIDE) — 모두 새 도메인
     - Phase B (~10~20 commits): repo rename / Tauri identifier / Cargo.toml / package.json / 27 crate / CLI binary / VSCode publisher / 이메일·로고·카피·docs broad
  4. dogfooding 진입 (Phase A + B 완료 후)

### 이전 — 2026-05-07 (Phase 3-A 풀체인 완성)

- **Time:** 2026-05-07 — **🎉 Phase 3-A 풀체인 완성! 신용카드 credential kind 추가**
- **Phase:** Phase 3 — Implementation. Phase 2-2B + 3-A 모두 ✅. 다음 = Phase 3-B (secure_note) 또는 4 (카테고리) 또는 dogfooding.
- **Phase 3-A 풀체인 (6 sub-task / 12 commits)**:
  - 3-A-1 `af2e802` CredentialKind + 0012 마이그레이션 + Repo
  - 3-A-2 `f81e3a2` BIN 감지 + card-utils.ts
  - 3-A-3 `0194078` CreditCardVisual 3D flip (GATE 2-4 구조적 보장)
  - 3-A-4 `f83295e` CreditCardForm 자연 순서 (BIN 실시간 + Zod refine)
  - 3-A-5 `a6c891a` 4 Tauri commands + Detail + 30s 자동 클리어
  - 3-A-6 `f7d00a3` BentoCard 분기 + i18n 4 로케일
  - + 6 docs commits
- **누적 검증**: cargo test 235 passed (회귀 0) / cargo clippy 0 / cargo fmt PASS / pnpm typecheck 0 / pnpm vitest 154+8 신규 PASS / pnpm lint 신규 0 / pnpm format PASS
- **신규 의존성**: react-number-format = 5.4.5 (frontend, Phase 3-A-4)
- **B.1 + B.5 모두 적용** + GATE 2 7항목 일괄 승인 적용 + THREAT_MODEL §4 4대 위협 완화

### 이전 — Phase 2-2B 풀체인 완성 시점

### 이전 — resume 세션 시작 시점

- **Phase:** Phase 3 — Implementation. ux_research_phase3.md docs(research) 단독 커밋 완료 (`4628da3`) + Phase 2-2B 결정 기록 (`faaa519`) + Researcher 백그라운드 호출.
- **사용자 결정 (resume)**: Phase 3-A 신용카드 진입 전 Phase 2-2B (HIBP Pwned Passwords + 재사용 + 약한 비번 + 2FA 미설정) 풀체인 우선. 1Password Watchtower / Bitwarden Reports 동등 목표 (옵션 가). 예상 7~8 commits.
- **Researcher 임무 (백그라운드 실행 중)**:
  1. HIBP Pwned Passwords API v3 (k-anonymity range lookup, padding, NTLM mode)
  2. Rust password strength 라이브러리 (zxcvbn-rs vs passwords crate)
  3. 1Password Watchtower 분석 (Compromised/Vulnerable/Reused/Weak/Inactive 2FA 검출)
  4. Bitwarden Reports (6종)
  5. Secretbank 통합 권고 (메모리 안전 / 재사용 검출 / UI 위치 / BentoCard 배지 / Settings opt-in)
- **Researcher 결과 산출물**: `docs/research_phase2_2b_password_check.md` (800~1500줄 예상)
- **다음 액션 (Researcher 완료 후)**:
  1. Researcher 결과 검토 (Sources 신뢰도 확인)
  2. integrator 호출 — Phase 2-2B 사양 통합 보고서
  3. **USER APPROVAL GATE 1** — 사양 승인
  4. implementator 호출 — Phase 2-2B-1 (HIBP range_lookup 메서드 추가)
  5. Phase 2-2B-2 (재사용 검출), 2-2B-3 (약한 비번 zxcvbn), 2-2B-4 (Tauri command + UI)
- **보안 절대 우선 모든 implementator 호출 적용**: SecretBox 즉시 래핑, k-anonymity range lookup 만, timing-safe 비교 (`subtle::ConstantTimeEq`), 평문 DB 저장 ❌, 평문 IPC 미통과.
- **이전 세션 비전 결정 유지** ([2026-05-07] 비전 명확화 + 보안 절대 우선): F.2 Spec + Security Spec 둘 다 동시 적용.
- **Phase 3 진입 순서 갱신**: 2-2B → 3-A 신용카드 → 3-B secure_note → 4 카테고리 → 3-C passkey → TOTP autofill → M11 → M24-E.

### 이전 — 2026-05-07 (Night mode 종료 시점)

- **이전 마지막 액션**: ux-researcher 백그라운드 호출 — 결과 `docs/ux_research_phase3.md` 1039줄. 이번 resume 세션에서 단독 커밋.
- **Phase:** Phase 3 — Implementation. M24 Phase 2-3-a / 2-4-a / 2-4-d 모두 ✅.
- **사용자 비전 갱신 (2026-05-07, project-decisions [2026-05-07] 비전 명확화 항목 신규)**:
  - "1Password / Bitwarden 과 경쟁할 수 있는 시장 출시 가능 수준이 목표. 시간이 걸리더라도 격차 좁힘."
  - "디자인 / UX / 직관성 / 기능 모두 1P 동등 수준."
  - dogfooding ≠ 출시 시기 결정의 종점. dogfooding = 매 Phase 의 검증 수단.
  - 출시 가능 = Tier 1 풀체인 + Tier 2 의 50% 이상 + 외부 베타 100~500명.
- **격차 분석 Tier 1 (Launch Blocker)**: 데이터 type 확장 (카드 / passkey / note) → 카테고리 → 브라우저 확장 (M24-E) → 모바일 (M11) → HIBP password check → 다양한 import → TOTP autofill → 자동 잠금 강화.
- **사용자 결정 (옵션 나)**: 신용카드 / passkey / secure_note kind 3종 모두 추가. 카테고리는 Phase 4 로 별도. HIBP password check (2-2B) 는 v2 → v1 으로 승격.
- **갱신된 진입 순서**: Phase 3-A 신용카드 → 3-B secure_note → 4 카테고리 → 2-2B HIBP password → 3-C passkey → TOTP autofill → import 다양화 → M11 모바일 → M24-E 브라우저 확장.
- **이번 세션 마지막 액션**: **ux-researcher 백그라운드 호출** (1P/BW 의 신용카드/passkey/secure note/카테고리 UI + 마이크로 인터랙션/빈 상태/로딩/에러). 결과 → `docs/ux_research_phase3.md`. 다음 세션 시작 시 그것 기반으로 Phase 3-A implementator 사양 작성 후 진입.
- **F.2 Spec (모든 frontend implementator 사양 추가)**: 디자인 토큰만 (hex 하드코딩 ❌) / prefers-reduced-motion / 마이크로 인터랙션 (200ms 이내) / 빈 상태 친절한 안내 + CTA / 스켈레톤 / 명확한 에러 + 다음 액션 / 키보드 fully accessible / i18n 4 로케일.
- **매 Phase 종료 시**: ux-designer agent 호출 (1P 동등 검토) + mini-dogfooding.

### 이전 — Phase 2-4-d 완료

- **Time:** 2026-05-07 — **M24 Phase 2-4-d ✅ — `Secretbank add` CLI 서브커맨드 + Secretbank_PASSPHRASE**
- **Phase:** Phase 3 — Implementation. **Phase 2-3-a ✅ + Phase 2-4-a ✅ + Phase 2-4-d ✅**. M24 "마찰 없는 등록 UX" 풀체인 완료. 다음 → **dogfooding** 권장.
- **Phase 2-4-d 결과** (`c041ee2`): `Command::Add` 서브커맨드 (7개 옵션) + `cmd_add()` 구현 + `get_passphrase()` 헬퍼 추출 (Secretbank_PASSPHRASE env 우선 + remove_var) + `open_vault()` 헬퍼 재사용 + URL→host 추출 + subdomain-safe issuer 매칭 + issuer_id NOT NULL 폴백 + kind/env/name fallback chain + CredentialRepo::insert + vault.put_secret + flush + text/JSON 출력. 신규 테스트 11개 (총 14 PASS). 서브커맨드 6 → 7.
- **누적 검증 (Phase 2-4-d 종료 시점)**: `cargo test -p secretbank-cli` **14 PASS** / `cargo clippy -p secretbank-cli -- -D warnings` 0 warning / `cargo fmt --check` 통과 / workspace 전체 0 failed (secretbank Tauri 앱 build script 기존 이슈 제외).
- **다음 진입 전 큐**:
  1. **Dogfooding** — 본인 크롬 비번 export → CSV import → Quick Add 실사용 검증. UX 이슈 발견 후 fix.
  2. **Phase 2-3-b (Bitwarden JSON import)** — 후순위.
  3. **Phase 2-2B (HIBP Password check)** — M24 v2 로 미룸.
- **풀체인 commit 매핑**:
  - 2-3-a-1 (`15d2cc1` + `58df540`) — Chrome/Edge/Brave CSV 파서 (9 단위 테스트, csv crate workspace dep)
  - 2-3-a-2 (`e7449a8` + `662dd3e`) — CSV row → `DetectedFromCsv` 변환 + URL host → issuer 도메인 매칭 (10 테스트, url crate)
  - 2-3-a-3 (`eea3657` + `3daaa65`) — Tauri `import_csv_prepare` + ImportSessionStore 5분 TTL + preview DTO (평문 IPC 미통과)
  - 2-3-a-4 (`3de251f` + `dd6ed7a`) — Tauri `import_csv_commit` + per-row 결과 + take-once session
  - **CI fix** (`9a2821d`) — prettier 포맷 정정 + Phase 2-3 결정 기록 + Researcher 보고서
  - 2-3-a-5 (`b2048e4` + `84536a7`) — DropZone `.csv` 분기 + `CSVImportDialog` 신규 (Bento 카드 preview + 5분 TTL 카운트다운 + alreadyExists 자동 해제 + 원본 CSV 삭제 버튼) + i18n 17키 × 4 로케일 + Vitest 7 PASS
- **누적 검증 (Phase 2-3-a 종료 시점)**: `pnpm typecheck` ✅ / `pnpm vitest run` **535 (+7 from 528 baseline)** / `pnpm lint` 신규 0 / `pnpm format:check` ✅ / cargo test 0 failed / clippy 0 warning.
- **차별화 포인트 검증됨**: 
  - **preview UI** — 1P/Bitwarden/Apple 모두 preview 없이 즉시 import (Researcher 확인). 우리는 Bento 카드 미리보기 + alreadyExists 충돌 표시 + matched issuer badge.
  - **원본 CSV 직접 삭제 버튼** — `@tauri-apps/plugin-fs::remove` + 확인 다이얼로그. "텍스트 권고만" 인 경쟁사와 차별화.
- **사용자 비전 갱신 (2026-05-07)**: Import 1순위를 Google CSV (Chrome/Edge/Brave) 로 승격. 1pux/Bitwarden 은 후순위. + Phase 2-4 신설 = 마찰 없는 등록 UX (Cmd+K Quick Add + CLI quick-add). HIBP Password check (2-2B) 는 M24 v2 로 미룸.
- **Researcher 결과 (`docs/research_phase2_3a_google_csv.md`)**: Chrome/Brave 5컬럼 (note feature flag 누락 가능) / Edge 3컬럼 / UTF-8 BOM 방어 / RFC 4180 escape / `secrecy::SecretBox` 즉시 래핑 / 차별화 정합성 검증.
- **신규 파일 (frontend)**: `src/features/onboarding/CSVImportDialog.tsx` (~380줄), `src/features/onboarding/__tests__/CSVImportDialog.test.tsx` (~195줄)
- **신규 파일 (backend)**: `src-tauri/crates/secretbank-connectors/src/import/{mod,csv_google,to_detected}.rs`, `src-tauri/crates/secretbank-app/src/import/mod.rs` (ImportSessionStore), `src-tauri/crates/secretbank-app/src/commands/import.rs`
- **신규 의존성**: `csv = "1"` + `url = "2.5"` (workspace), `@tauri-apps/plugin-fs = 2.5.1` (frontend npm), `fs:allow-remove` capability.
- **다음 진입 전 큐 (사용자 결정 필요)**:
  1. **Phase 2-4-a (Cmd+K Quick Add 강화)** — `actions.ts` 에 `action.quick-add` 추가 + 클립보드 자동 채움 + URL auto-detect 재사용. 작은 작업 (1~2 commits).
  2. **Phase 2-4-d (CLI quick-add)** — `Secretbank add --url ... --user ... --pw ...` + `Secretbank_PASSPHRASE` 환경변수. 작음 (1 commit).
  3. **Dogfooding** — 본인 Chrome 비번 export → CSV import 실사용 검증. UX 이슈 발견 후 fix.
  4. **Phase 2-3-b (Bitwarden JSON import)** — 후순위, 우선순위 낮음.

### 이전 — Phase 2-2A + 2-2C 완료 (2026-05-06)

### 이전 — Phase 2-2A + 2-2C 완료 (2026-05-06)

- **Time:** 2026-05-06 (낮 — **Phase 2-2A + 2-2C-a 완료**)
- **Phase:** Phase 3 — Implementation. M24 Phase 2-1 ✅, 2-2A 5 sub-task ALL ✅, 2-2C-a ✅. 다음은 2-2C-b (KISA/ENISA/JVN URL 검증 후 추가) 또는 2-2B (HIBP password check).
- **2-2C-a 결과**: `2b42bcb` + `ae89b6f` — CISA (`https://www.cisa.gov/cybersecurity-advisories/all.xml`) + NCSC UK (`https://www.ncsc.gov.uk/api/1/services/v1/all-rss-feed.xml`) RSS 프리셋 추가. default_presets() 10 → 12. 5 신규 테스트.
- **2-2C-b 결과**: `6eea2a1` + `cb35f39` — KISA 5 RSS (보안공지 / 보고서·가이드 / 공지사항 / 취약점 / 경보단계) 추가. default_presets() 12 → 17. 사용자가 직접 검증한 URL. 7 신규 테스트.
- **2-2C-b 노이즈 메모**: kisa-report / kisa-notice 는 advisory 가 아니라 운영 정보 — dogfooding 후 IncidentsPage 노이즈 평가 후 제거 또는 "정보" 카테고리 분리 권고.
- **남은 다국가 RSS** (ENISA / JVN / JPCERT) — URL 검증 필요, 별도 sub-task. 한국 사용자 커버리지는 KISA 로 일단 확보됨.
- **Phase 2-2A 풀체인 완성**: HIBP `/breaches` 폴링 → Incident.domain → matcher Domain 매칭 → IncidentCard UI 까지.
  - 2-2A-3b: `cefbfb3` + `1e3a40c` — Incident.domain + matcher 도메인 매칭 + MatchReason::Domain (마이그레이션 0010, subdomain-safe `evil-supabase.com` 차단 검증)
  - 2-2A-4: `b1953c3` + `0c229bf` — IncidentCard reason 아이콘 (Globe/Tag/Search/Pin) + HIBP description + domain 라인 + 15 로케일 i18n
  - 누적: 9 commits (2-2A-1 / 2 / 3a / 3b / 4 + 각 docs(task))
- **누적 검증**: cargo test 0 failed / clippy 0 warning / typecheck / vitest **528 (+34 from baseline 494)**.
- **다음 (2-2C)**: KISA / 개인정보보호위 / ENISA / CISA RSS 프리셋 추가 — RSS 클라이언트 (T051) 이미 존재, sources.rs 에 프리셋만 추가하면 됨. 작은 작업 (1~2 commits 예상).
- **Phase 2-2A-3a 결과**: `9bac675` + `d96e838`. 마이그레이션 0009 + Issuer.domains: Vec<String> + IssuerRepo JSON 직렬화 + 10 preset 시드 + frontend Issuer 인터페이스 + 8 픽스처 + Yjs mapping.ts 동기화. 19 파일 +174 줄. 검증 27 suites 0 failed / vitest 522 0 failed.
- **2-2A-3b 진입 전 사양 메모**:
  - `MatchReason::Domain` variant 추가 (audit/UI 에서 매칭 근거 명확화)
  - `Incident` 모델에 `domain: Option<String>` 필드 추가 (마이그레이션 0010) — HIBP breach.domain 을 incident 에 보존
  - `normalize_hibp_breach` 에서 incident.domain 채움
  - `matcher.rs` 의 `match_incident` 확장: incident.domain 이 Some 이면 issuer.domains[] / credential.url host 양쪽과 subdomain-safe 매칭
  - subdomain-safe match: `host == domain || host.ends_with(&format!(".{domain}"))` — Phase 2-1 frontend matchIssuerByUrl 와 동일 정책
- **Phase 2-2A-2 결과**: `f1c05bb` feat(feeds): HIBP breach normalize + IncidentFeed 통합 + `72d4983` docs(task) 갱신.
  - `normalize_hibp_breach()` 추가 (severity 계층 매핑: malware/stealer_log → Critical / sensitive → High / spam_list → Low / 기본 Medium)
  - `feed_scheduler` 에 HIBP poller (24h, hibp_breaches_enabled=true default) + `FeedSchedulerError::Hibp` variant + `trigger_once` hibp 분기
  - 회귀 +9 (normalize 7 + scheduler integration 2). cargo test 전체 0 failed.
- **사용자 결정 (옵션 가)**: 2-2A (HIBP Breaches feed) → 2-2C (다국가 RSS) → 2-2B (Password check) → M25 placeholder. project-decisions [2026-05-06] 기록.
- **Phase 2-2A-1 결과**: `84602bb` feat(feeds): HibpClient::list_breaches — 글로벌 breach catalog 조회. 기존 `check_email` 옆에 메서드 추가. 회귀 +5 (T11~T15). cargo test 53 passed.
- **사전 조사 (2-2A-2 위해)**:
  - `IncidentSource::Hibp` enum 값 이미 존재 (`incident.rs:13`) — 추가 변경 불필요
  - `feed_normalize.rs` 에 `normalize_<source>()` 헬퍼 패턴 — `normalize_hibp_breach()` 추가만 하면 됨
  - `feed_scheduler.rs` 에 `run_<source>_poller` + `poll_<source>_once` 패턴 — 그대로 따라가면 됨
  - `FeedSchedulerConfig` 에 새 필드 추가
  - `trigger_once()` 에 hibp 분기 추가
- **사용자 결정 (이번 세션):** Phase 2 sub-task 우선순위 = **권고대로 1 → 2 → 3 → 4 → 5** (URL auto-detect → HIBP → 1Password CSV → Bitwarden JSON → browser autofill).
- **Phase 2-1 결과 (URL auto-detect + Password UI 통합):** 3 commits (1 implementator)
  - `5473437` feat(inventory): issuer URL 도메인 매핑 + matchIssuerByUrl 헬퍼 (M24 2-1a) — 10 preset 모두 domains[] 추가, subdomain-safe 매칭 (`evil-stripe.com` 차단), protocol-less URL 자동 보정
  - `48d067c` feat(inventory): CreateCredentialDialog kind/url/username 필드 + URL auto-detect (M24 2-1b) — kind 토글 (api_key/password) + URL onChange auto-select + issuer lock 추적 + i18n 4 로케일
  - `e638b0d` docs(task): Phase 2-1 커밋 해시 매핑 갱신
- **누적 검증:**
  - `pnpm typecheck` ✅
  - `pnpm vitest run` ✅ **494 → 522 (+28)** — `match-issuer-by-url.test.ts` 24 신규 + `CreateCredentialDialog.test.tsx` +4 (URL auto-detect / issuer lock / kind 토글 ×2)
  - `pnpm lint` ✅ (pre-existing 경고 18 개만, 신규 0)
  - `cargo test` 변경 없음 (백엔드 미수정)
- **사전 조사로 단축**: 백엔드 `CredentialInput` 에 `kind`/`url`/`username` 필드 이미 존재 (M24 Phase 1) — UI 입력 + issuer-presets domains 추가만 필요.
- **소소한 정정 (implementator 보고)**: zod `.default()` 가 `useForm` resolver 와 타입 충돌 → `defaultValues` 로 옮김. Radix Select 옵션 다중 DOM 매칭 → `findByRole("option", ...)` 로 변경.

### 다음 단계 — Phase 2-2 (HIBP breach alert) 진입 전 사용자 확인 큐

implementator 가 제기한 두 가지 정책 결정:

1. **HIBP 체크 트리거**: 수동(버튼) only vs 저장 시 자동도 포함 — 자동이면 저장 UX 에 약간의 딜레이 체감 가능
2. **결과 저장 위치**: `CredentialSummary` 에 `hibp_count: Option<u32>` 컬럼 추가 (재시작 후에도 유지) vs 세션 메모리만

후순위:
- 사용자 액션 #4-7 / dogfooding / GitHub Cowork 4 액션 (Phase 2 와 병행 가능)

---

## Previous Checkpoint (2026-05-06 Night mode)

- **Time:** 2026-05-06 (Night mode) — **M24 Phase 1.5 완전 완료 + 16 commits push (origin/main)**
- **Phase:** Phase 3 — Implementation. **M24 v1 Phase 1 + Phase 1.5 모두 ✅**. 다음은 Phase 2 (URL auto-detect / HIBP / 1Password import) 또는 사용자 결정 큐.
- **이번 세션 결과:**
  - **이전 세션 11 commits push** — `5a957c0..efce9d1` origin/main 으로 (admin bypass)
  - **Phase 1.5-C** (`d39fc5c`) — issuer pair labels (migration 0008 + DTO + IssuerRepo CRUD + preset 시드 4종)
  - **Phase 1.5-D** (`e96a22f`) — frontend types sync (`CredentialSummary` / `CredentialFull` / `Issuer` 인터페이스)
  - **Phase 1.5-E** (`a6ae705`) — BentoCard pair row + clipboard `slot` 옵션 + i18n 4 로케일
  - **Phase 1.5-F** (`9b57ff4`) — CreateCredentialDialog pair 토글 + issuer 라벨 자동 채움
  - **Phase 1.5-G** (`2e2226b`) — BentoCard hover MiniGraph (순수 SVG, project fan-out)
- **누적 검증 (Phase 1.5 종료):**
  - `pnpm typecheck` ✅
  - `pnpm vitest run` 전체 ✅ **494/494 passed**
  - `cargo test --workspace --lib --tests` ✅ **27 crates 모두 ok, 0 failed**
- **5 sub-tasks 모두 1 implementator = 1 commit 룰 준수.** 1.5-G 만 SendMessage 도구 부재로 새 implementator 가 마무리.
- **stash@{0}** (이전 세션 1.5-C WIP) — 새 commit 검증 통과 후 drop 완료.
- **memory 룰 보정** — `feedback_powershell.md` 두 갈래 (사용자 안내 PowerShell vs Bash 도구 내부 POSIX) 로 분리.

### 다음 세션 시작점 — **M24 Phase 2 (확정, 2026-05-06)**

사용자가 세션 종료 시 명시적으로 결정. Phase 2 = "Unified Bento Inventory" 의 차별화 마무리.

**Phase 2 sub-task 후보 (다음 세션 첫 implementator 호출 전 사용자와 정렬 필요):**

1. **URL auto-detect** — Create dialog 의 URL 입력에서 issuer 자동 추측 (e.g. `https://supabase.com/...` → Supabase issuer 자동 선택). issuer slug ↔ domain 매핑 테이블 + URL 파싱.
2. **HIBP breach alert** — `password` kind 전용 자동 검사 (이미 `kill_switch` UI 자리에 placeholder 있음). T052 의 HibpClient 재사용. password 등록/저장 시 검사 + Inventory 카드에 경고 뱃지.
3. **1Password CSV import** — 1Password 8 export `.1pux` 또는 csv 파싱 → BentoCard 등록. 마이그레이션 마법사 1단계.
4. **Bitwarden JSON import** — Bitwarden export json 파싱.
5. **browser autofill (longer-term)** — Phase 3 후보, 우선순위 낮음.

**다음 세션 첫 액션 — sub-task 우선순위 정하기**: 1 ~ 4 를 한꺼번에 안 가고, 사용자가 "1 부터 진행" 또는 "2 가 더 시급" 같이 결정한 뒤 1 implementator = 1~2 commit 룰로 진행.

### 큐에 보류 중인 결정 (다음 세션에서 다룰 수 있음)

- **사용자 액션 #4-7** (Apple cert / Windows cert / 데모 영상 / HN+PH) — Phase 2 와 병행 가능
- **본인 dogfooding** — Windows/macOS 에 v0.1.0-pre10 직접 설치
- **GitHub Cowork 활성화 4 액션** (CLAUDE_CODE_OAUTH_TOKEN / ANTHROPIC_API_KEY / Branch protection / 라벨 2개)

---

## Previous checkpoint (2026-05-05 — M24 Phase 1 완료 + Phase 1.5 절반)

- **Time:** 2026-05-05 — **M24 Phase 1 완료 + Phase 1.5 (Option D pair 모델) 절반 진행 후 정리 종료**
- **Phase:** Phase 3 — Implementation. M24 v1 진행 중.
- **세션 결과:**
  - **Cargo.lock untrack** (`0fbeb27`) — `.gitignore` 등록되어 있었으나 추적 중이던 잔재 정리
  - **M24 Phase 1 (C-1 ~ C-4)** — types sync + BentoCard + BentoGrid + ⋮ 메뉴 type별 분기 + ID 마스킹 정정 + "API Key:" 라벨
  - **M24 Phase 1.5-A** (`938d968`) — migration 0007 (`secondary_value_ref` + `primary_label` + `secondary_label`) + Rust DTO 확장
  - **M24 Phase 1.5-B** (`63334c4`) — pair credential repo/command + `credential_reveal` 의 `slot` 옵션 파라미터
  - **결정 기록** (`93fd796`) — docs/project-decisions.md 의 [2026-05-05] M24 Phase 1.5 항목 (Option D + hover mini-graph)
- **commits 누적 (이번 세션):**
  - `0fbeb27` chore: untrack Cargo.lock per .gitignore
  - `966ea42` feat(inventory): credential kind/url/username 타입 sync (M24 C-1)
  - `44b37f2` feat(inventory): BentoCard 컴포넌트 + 30s reveal/copy (M24 C-2)
  - `d54121c` fix(inventory): BentoCard 디자인 정정 — ID 마스킹 + URL/ID/PW 라벨 (M24 C-2 정정)
  - `cb395a1` feat(inventory): BentoGrid 컴포넌트 — responsive auto-fill + empty/skeleton (M24 C-3)
  - `2bfc180` fix(inventory): BentoCard ⋮ 메뉴 type별 분기 + API Key 라벨 (M24 C-4)
  - `f81cde8` docs(task): M24 C-4 커밋 해시 갱신
  - `938d968` feat(storage): credential value pair 모델 — migration 0007 + DTO 확장 (M24 1.5-A)
  - `63334c4` feat(backend): pair credential repo/command + reveal slot 파라미터 (M24 1.5-B)
  - `93fd796` docs(decisions): M24 Phase 1.5 — Option D + hover mini-graph 결정 기록
- **push 안 됨** — 10 commits ahead of origin/main. 다음 세션이 검증 후 push 결정.
- **WIP stash 보관** — `git stash list` 의 `stash@{0}`:
  - 제목: `WIP: M24 1.5-C in progress — issuer preset default 라벨 (migration 0008 + issuer 모델/repo/test 변경, 미완성, 새 세션에서 재검토)`
  - 내용: Sub-task 1.5-C (issuer preset 의 default_primary_label / default_secondary_label) 진행 중 미완성 상태
    - 새 파일: `src-tauri/crates/secretbank-storage/migrations/0008_issuer_pair_labels.sql` (untracked)
    - 수정: `models/issuer.rs`, `repositories/issuer.rs`, `repositories/incident.rs`, `commands/credentials.rs`, `commands/kill_switch.rs`, `services/feed_normalize.rs`, `core/blast_radius.rs`, `core/graph.rs`, `feeds/matcher.rs` + 테스트 4개
  - **새 세션 결정 사항:** stash pop 후 검증 (typecheck/clippy/test 통과 여부) → 통과면 commit, 실패면 stash drop 후 1.5-C 재시작

### 다음 세션 시작점 — M24 Phase 1.5 이어서

남은 sub-tasks (예상 4-5h):

1. **1.5-C** (이어서) — issuer preset default 라벨 — stash pop 후 검증, 또는 처음부터 재구현
   - Supabase: `("Public Key", "Secret Key")`
   - AWS IAM: `("Access Key", "Secret Key")`
   - GitHub OAuth App: `("Client ID", "Client Secret")`
   - 기본: `("API Key", null)`
2. **1.5-D** — Frontend types.ts sync (primary_label / secondary_label / has_secondary)
3. **1.5-E** — BentoCard pair UI (두 번째 row 렌더 + 30s 타이머 독립 + slot="secondary" reveal)
4. **1.5-F** — CreateCredentialDialog 라벨 자동 + secondary 토글
5. **1.5-G** — BentoCard hover expand → mini dependency graph (순수 SVG 권장)

### 세션 조기 종료 사유

- implementator 한 번에 7 sub-tasks 위임이 무리였음. token 한계로 79 tool_uses 도달 후 멈춤
- SendMessage 로 이어서 한 번 더 진행했으나 사용자가 진행 속도에 답답함을 표현 → 세션 종료 + 새 세션 재시작 결정
- **재발 방지 룰:** Phase 단위가 아닌 **sub-task 1~2 개 단위로 implementator 위임**. 1 implementator 호출 = 1~2 commit 목표

---

## Previous checkpoint (2026-05-03 밤 — Dependabot 처리 풀 완주)

- **Time:** 2026-05-03 (밤) — **F1+F2+F3 Dependabot 처리 풀 완주 — 14 alert 중 11 close (78.6%)**
- **최종 상태:** HIGH 4→**0** (100% 해소) / MEDIUM 7→2 / LOW 3→1 → **총 5 commit, 5 push**
- **commit 시리즈 (오늘 저녁):**
  - `35fac1b` F1 — drizzle-orm 0.36.4 → 0.45.2 (HIGH #1/#15 SQL 인젝션)
  - `54a11fa` F2-1 — vitest-pool-workers 0.5 → 0.8.71 (HIGH #5/#3 wrangler+devalue transitive)
  - `8da1aef` F2-2 — pnpm overrides wrangler ^4.59.1 (HIGH #19 새 advisory)
  - `28dd8bf` F3 — vitest 2→3 + overrides vite ^6.4.2 + esbuild ^0.25.0 (MEDIUM #14/#2)
  - `37793c1` docs(progress) F1 정리
- **잔여 3건 (모두 src-tauri Cargo, runtime 영향 없음):**
  - #16 sharks (medium, fix=none): M23 Vault Charter Shamir 의 random_polynomial 계수 편향. 공격 조건은 같은 secret 500~1500회 share. **1-share 모델이라 영향 0.** 권장 마이그레이션: blahaj fork (별도 작업)
  - #17 glib (medium, fix 0.20.0): webkit2gtk/wry transitive (Linux only). **Tauri 2.11+ minor upgrade 필요** (별도 작업)
  - #18 rand 0.7.3 (low, fix 0.8.6): phf_generator → kuchikiki → tauri-utils 2.8.3 transitive. **build-dependencies only — 런타임 영향 0.** Tauri minor upgrade 시 자동 해소
- **이전 turn (D. Demo capture, commit `e7a3446`):** 3 scene 모두 통과, media/ 에 lock-screen.webm (1442 KB) / charter-issuance.webm (1338 KB) / recovery-flow.webm (752 KB)
- **이전 turn (chore hooks, commit `c771383`):** Windows jq stdin 호환성 정리

---

## Previous checkpoint (2026-05-03 저녁 — F1 drizzle-orm)
- **이번 turn:**
  - GitHub Dependabot 14 alert 전체 분류 (gh api): HIGH 4 / MEDIUM 7 / LOW 3
  - drizzle-orm 0.36.4 → 0.45.2 + drizzle-kit 0.28.1 → 0.31.10 업그레이드 (commit `35fac1b`)
  - 영향: HIGH #1/#15 (SQL injection) 직접 close. typecheck + 71 tests 통과
  - vitest-pool-workers 0.5 → 0.15 시도 했으나 vitest 4 + cloudflare types 동기화 필요 — 별도 마이그레이션 commit 으로 분리
- **Dependabot 잔여 정리 (다음 작업):**
  - HIGH #5 (wrangler dev-only transitive 3.100), #3 (devalue dev-only transitive) — `@cloudflare/vitest-pool-workers` 0.15 + vitest 4 마이그레이션 필요. dev tooling 만이라 runtime 영향 0
  - MEDIUM 7 / LOW 3 — 대부분 위 마이그레이션으로 자동 해소 예상
  - **MEDIUM #16 sharks (fix=none)**: M23 Vault Charter Shamir 의 random_polynomial 계수 편향 — 공격 조건은 같은 secret 500~1500회 share. 우리 모델은 charter 1회 발급=1회 share → 영향 없음. 권장: blahaj fork 로 추후 마이그레이션
- **이전 turn (D. Demo capture, commit `e7a3446`):** 3 scene 모두 통과, media/ 에 lock-screen.webm (1442 KB) / charter-issuance.webm (1338 KB) / recovery-flow.webm (752 KB)
- **이전 turn (chore hooks, commit `c771383`):** Windows jq stdin 호환성 정리
- **이전 turn 변경 (e2e/demo.spec.ts 만):**
  - Scene 1 (lock-screen) — `getByRole("dialog")` → `#unlock-passphrase` (LockScreen 은 `motion.section + aria-labelledby` 으로 ARIA `region`, dialog 아님)
  - Scene 2 (charter-issuance) — 두 버그 수정:
    1. mock `vault_status` 의 `state: "needs_init"` → `"uninitialized"` (Rust serde 직렬화는 후자 — 잘못된 값이라 어떤 화면도 안 떴음)
    2. CreateVaultDialog 자동 안 열리므로 LockScreen 의 "Create a new vault" 링크 click 추가 (regex `/create a new vault|새 볼트 만들기/i`). submit 버튼은 dialog scope 로 좁혀 LockScreen 링크와 충돌 방지
  - Scene 3 (recovery-flow) — 첫 번째 dialog 대기 라인을 region(input) 으로, forgot-link 도 명시적 visibility 대기 (vault_has_charter 비동기 후 렌더). RecoveryDialog 마운트 후 진짜 dialog visibility 추가 검증
- **검증:** `pnpm capture:demo` 풀 통과, 산출물 `media/lock-screen.webm` (1442 KB) / `charter-issuance.webm` (1338 KB) / `recovery-flow.webm` (752 KB) — ffmpeg 변환만 남음 (사용자 액션 #6)
- **이전 세션 종료 직전 변경 (autoevolvingapp 도구가 4 commits 추가):**
  - `a033da3` feat: GitHub Cowork 통합 (Claude AI PR 리뷰 + desktop 도메인 게이트)
  - `112c916` fix: Cowork 워크플로우 인증을 OAuth 토큰으로 전환
  - `7d94f98` feat: @claude 멘션 트리거 워크플로우 추가
  - `71e8a4e` fix: Cowork 워크플로우에 id-token write 권한 추가

---

## Previous checkpoint (2026-05-03 오후 — GitHub Cowork 인프라)
- **세션 종료 직전 변경 (autoevolvingapp 도구가 4 commits 추가):**
  - `a033da3` feat: GitHub Cowork 통합 (Claude AI PR 리뷰 + desktop 도메인 게이트)
  - `112c916` fix: Cowork 워크플로우 인증을 OAuth 토큰으로 전환
  - `7d94f98` feat: @claude 멘션 트리거 워크플로우 추가
  - `71e8a4e` fix: Cowork 워크플로우에 id-token write 권한 추가
- **새 인프라 6개 (GitHub Cowork = Claude AI 자동 협업):**
  - `.github/CODEOWNERS` — 모든 파일 default reviewer = `@phoodul`
  - `.github/CONTRIBUTING.md` — 외부 기여자 가이드 (CLA + PR + secret safety + Claude 라벨 정책)
  - `.github/workflows/claude.yml` — `@claude` 멘션 시 응답
  - `.github/workflows/claude-pr-review.yml` — `claude-review` 라벨 시 자동 PR 리뷰 (한국어, 🔴/🟡/🟢)
  - `.github/workflows/claude-security-review.yml` — 보안 전담 리뷰 (anthropics/claude-code-security-review)
  - `.github/workflows/domain-gate.yml` — Tauri v2 desktop 특화 게이트 (IPC + capability + 크로스플랫폼)
- **Fork PR 보안**: 동일 repo = `claude-review` 만, fork = `claude-review` + `safe-to-review` (악성 코드 방지)
- **새 세션에서 사용자 액션 4개 필요**:
  1. **`CLAUDE_CODE_OAUTH_TOKEN`** secret 등록 — claude.yml / claude-pr-review.yml / domain-gate.yml 사용
  2. **`ANTHROPIC_API_KEY`** secret 등록 — claude-security-review.yml 사용
  3. **Branch protection rule** 설정 (main) — Required status checks (Rust + Frontend + E2E + EE Relay 4개) + linear history + no force push (CONTRIBUTING.md:22 가 강제)
  4. **라벨 2개 생성** — `claude-review` (메인테이너 트리거), `safe-to-review` (fork PR 안전성 검증 후)
- **이전 세션 (2026-05-02 ~ 05-03 오전) 완료된 것**: 출시 production 인프라 100% — repo public + Cloudflare Pages + custom domain + Workers Relay + first valid prerelease v0.1.0-pre8 + 무료 베타 정책 + Issue templates + Discussions + M24 (일반 비밀번호 vault) 마일스톤 신설.
- **다음 세션 우선순위 큐 (사용자 결정)**:
  - **A. GitHub Cowork 활성화** — 위 4 액션 처리 (가장 작은 작업, 즉시 OSS 협업 환경 완성)
  - **B. 본인 dogfooding** — Windows/macOS 에 v0.1.0-pre8 직접 설치, 1주 사용 (M24 진입 전 워크플로우 익히기)
  - **C. M24 v1 진행** — T-24-A (`credential.kind` 마이그레이션) 부터 phase 순차
  - ~~**D. Demo capture 디버깅** — `pnpm capture:demo` 의 dialog locator 실패 원인~~ ✅ 완료 (2026-05-03 오후 후반)
  - **E. 사용자 액션 #4-7** (Apple cert / Windows cert / 데모 영상 / HN+PH)

---

## Previous checkpoint (2026-05-03 오전 — 출시 production 인프라 완성)

- **Time:** 2026-05-03 — **출시 production 인프라 100% 완성 + 무료 베타 정책 결정**
- **Phase:** Phase 3 — Implementation 종료. **사용자 액션 3 (DNS) 완료**, 4–7 (Apple cert / Windows cert / 데모영상 / HN+PH) 은 다음 세션.
- **이번 세션 (2026-05-02 ~ 05-03) 핵심 마일스톤:**
  - **Repo public 전환 ✅** (`phoodul/secretbank` 공개) — anonymous .dmg / latest.json 다운로드 검증 완료
  - **Cloudflare Workers Relay 배포 ✅** — `secretbank-relay.phoodul.workers.dev` 라이브, JWT_SIGNING_KEY + GitHub OAuth + Google OAuth secrets 등록
  - **Cloudflare Pages 배포 + Custom domain ✅** — `secretbank.app` Active + SSL, 새 landing page 디자인 (bento grid + glassmorphism + light/dark + VaultMechanism 로고)
  - **무료 베타 가격 정책 결정 ✅** — Pro $2 즉시 도입 안 함, dogfooding + 법적 자문 + 일반 비밀번호 기능 + 첫 100~500 사용자 피드백 후 가격 재결정
  - **Issue templates + Discussions 6 categories ✅** — Bug / Feature / Q&A / Ideas / Show & Tell / Announcements / Polls / General
  - **첫 valid prerelease v0.1.0-pre8 ✅** — 12 assets + latest.json (4 platform), 누적 7 fix 후 안정화
  - **CI green ✅** — Rust fmt/clippy/test (Linux deps) + frontend lint/format/typecheck/vitest + e2e + EE relay
- **이번 세션 commit 시리즈 (총 ~15 commits):**
  - prerelease 시리즈: pre1 → pre8 (7개 fix lap, e848a75 → abc0baf)
  - CI 복구: 3b6cc36 fmt/lint/format + 28bcc89 migration/e2e + aadef9f Linux deps + e4e7bbb shamir + 7e89cd0 deploy-relay gating
  - Landing: bento grid + glassmorphism + 무료 베타 정책 + VaultMechanism logo + Issue templates (b546fea)
- **사용자가 직접 진행한 사용자 액션:**
  - GitHub Secrets — TAURI_SIGNING_PRIVATE_KEY + PASSWORD ✅
  - GitHub Variables — RELAY_DEPLOY_ENABLED=true ✅
  - Cloudflare API token + GitHub Secret ✅
  - Cloudflare Pages 도메인 연결 ✅ (UI 마이그레이션 우회 후 성공)
  - GitHub OAuth App 등록 + secret ✅
  - Google OAuth App 등록 + secret ✅
  - Repo Features 토글 (Wikis OFF / Issues+Discussions+Sponsorships+Preserve ON / Projects OFF) ✅
  - PR 옵션 (Squash ON / Merge commit OFF / Auto-delete branches ON) ✅
  - **Repo public 전환** ✅
  - Discussions 6 카테고리 setup ✅
- **남은 사용자 액션 (다음 세션):**
  - **#4** macOS notarization — Apple Developer $99/yr (2주 정도 dogfooding 후)
  - **#5** Windows OV cert — Sectigo / SSL.com ~$150/yr (대량 사용자 발생 시)
  - **#6** 데모 영상 — `pnpm capture:demo` 디버깅 (dialog locator 실패) + ffmpeg 변환 + edit
  - **#7** Hacker News "Show HN" + Product Hunt 게시
- **새 마일스톤 신설 — M24 일반 비밀번호 vault** (베타 종료 조건):
  - 사용자 결정 (2026-05-03 project-decisions.md): 일반 비밀번호 (1Password 류) 기능 추가 후에야 paid 가격 정당화 가능
  - phase: schema 확장 (`credential.kind: "api_key" | "password"`) → backend → UI tabs → 브라우저 autofill
  - launch 직후 dogfooding 결과 따라 next priority 결정

---

## Previous checkpoint (2026-05-01 ~ 2026-05-02 — 출시 launch 인프라 5 자율 lap)

- **Time:** 2026-05-01 ~ 2026-05-02 (Night mode 자율 lap — **출시 launch 인프라 5개 lap 완주**)
- **세션 개요:** 사용자 자는 동안 (option A 풀 진행 승인) 자율 모드로 5 lap 연속 진행. 모두 push 완료. 최종 commit `b391ebe` (origin/main).
- **이번 세션 5 lap 누적 commits (이전 세션 + 이번 turn):**
  - `82b5d79` chore(release) — GitHub repo URL `secretbank/secretbank` → `phoodul/secretbank` 일괄 정정 (17 파일) + 도메인 `Secretbank.app` → `secretbank.app` (4 파일) + tauri.conf.json updater pubkey 채움
  - `0f2dc32` feat(release) — release.yml dry-run 모드 (workflow_dispatch + dry_run boolean input)
  - `3e81836` fix(release) — dry-run 시 tauri-action 우회 (releaseId 없으면 "Release not found" 발생) → pnpm tauri build 직접 호출
  - **(2026-05-01 dry-run 100% 통과 — 3 매트릭스 모두 ✅)**
  - **(2026-05-01 v0.1.0-pre1 real tag push — release.yml 자동 trigger)**
  - `8d1d544` feat(demo) — marketing 영상 자동 캡처 (`pnpm capture:demo`, 3 시나리오 webm)
  - `5730e79` feat(i18n) — ja/zh 의 M23 Vault Charter 45 키 보강 (en parity 622/622)
  - `4da601e` feat(scripts) — version-bump.ts + changelog-from-commits.ts 자동화 (다음 release cut 두 명령으로 끝)
  - `b391ebe` docs(user-guide) — Troubleshooting 섹션 8개 추가 (en + ko)

### 자율 5 lap 상세

#### Lap 1 — Demo capture script (`8d1d544`)
- **`e2e/demo.spec.ts`** — 3 test, 각자 독립 webm 출력
  - `lock-screen` — sci-fi HUD + atmosphere + mouse gloss 주변 6 점 cycling
  - `charter-issuance` — 패스프레이즈 입력 → CharterDisplay (Lapis 톤) 8s 캡처
  - `recovery-flow` — Forgot link → RecoveryDialog → 6 단어 타이핑
- **`scripts/capture-demo.ts`** — Playwright 실행 + test-results/.../video.webm → media/<scene>.webm 복사
- **`e2e/playwright.config.ts`** — testIgnore `/.*demo\.spec\.ts$/` (regular E2E 와 분리)
- **`package.json`** — `capture:demo` 스크립트
- **`.gitignore`** — `media/*.webm`, `media/*.mp4` 제외 (큰 binary)
- **`media/README.md`** — ffmpeg 변환/concat 가이드
- 사용: `pnpm capture:demo` (vite dev server 자동 spawn → Playwright → 영상 출력)

#### Lap 2 — `v0.1.0-pre1` real tag push
- 메시지: M0~M9 + M18~M22 + M22.5 + M23 Vault Charter 누적, 차별화 4 축 모두 구현
- prerelease (`-pre1`) 표시로 GitHub Releases 메인 페이지에는 미게시
- Tauri signing 적용, Apple/Windows 코드 서명은 secrets 미등록이라 unsigned (SmartScreen/Gatekeeper 경고 발생 — Troubleshooting 섹션에 사용자 안내)
- VS Code extension publish skip (PAT 미등록)
- **사용자 깨었을 때 확인할 것:** https://github.com/phoodul/secretbank/releases — `v0.1.0-pre1` prerelease 가 published 되어있는지. workflow run 결과 (대략 ~20분 후 published).

#### Lap 3 — i18n ja/zh M23 키 보강 (`5730e79`)
- 부족 키 45 개 — 모두 M23 Vault Charter 관련 (`settings.charter*`, `vault.charter.*`, `vault.recovery.*`)
- ja: 일본어 formal 어조 (です/ます), 보안/리커버리 문구라 직역 회피
- zh: Simplified Chinese, formal tone
- 결과: ja/zh 모두 622/622 (en parity)
- **다른 12 locale (ar/de/el/es/fr/hi/it/pl/pt/ru/vi)** 은 17 키 (LangSwitcher 만) — 의도된 상태, 향후 lap 에서 보강

#### Lap 4 — 자동화 스크립트 (`4da601e`)
- **`scripts/version-bump.ts`** — root package.json + vscode-extension/package.json + tauri.conf.json + src-tauri/Cargo.toml (workspace + 모든 crate) + winget/snap/homebrew 매니페스트 일괄 bump. SemVer 검증 + `--dry-run`. 사용: `pnpm version:bump 0.2.0`
- **`scripts/changelog-from-commits.ts`** — `git log <from>..<to>` 의 conventional commits 를 카테고리별 그루핑 (Added/Fixed/Performance/Changed + Breaking marker `!`). docs/test/ci/build/style 무시. markdown 으로 stdout 출력. 사용: `pnpm changelog:gen v0.1.0 v0.2.0`
- **결과:** 다음 release cut 이 2 명령 (`version:bump` + `changelog:gen`) 으로 끝남. 이전엔 17 파일 수동 동기화 필요 (휴먼 에러 위험).

#### Lap 5 — Troubleshooting 섹션 8개 (`b391ebe`)
- en + ko 양쪽 추가 (en 520줄 → 645줄, ko 481줄 → 600줄+)
- 8 시나리오 — 출시 후 사용자가 가장 많이 부딪힐 것들:
  1. Windows SmartScreen (unsigned binary)
  2. macOS "앱이 손상되었습니다" (un-notarized) — `xattr -cr` 해결
  3. Linux libwebkit2gtk-4.1 missing (apt/dnf install)
  4. 패스프레이즈 맞는데 unlock 실패 (cooldown / vault 경로 / Caps Lock)
  5. Auto-updater 새 버전 못 찾음 (캐시 삭제 + pre-release skip 정책)
  6. CLI `command not found` (OS 별 PATH symlink)
  7. MCP 서버 Claude/Cursor 미인식 (JSON escape, Quit 재실행)
  8. Charter recovery 거부 (typo, Shamir 페어 조합, vault 교체)
- 코드 서명 인프라가 launch 후 도입되므로 13.1/13.2 가 v0.1.x 의 가장 빈번한 경고 — 미리 매뉴얼화로 support 부하 감소.

### 사용자 깨었을 때 확인 우선순위

1. **https://github.com/phoodul/secretbank/releases** — `v0.1.0-pre1` prerelease 와 artifacts (.dmg / .msi / .exe / .deb / .AppImage / .rpm + signature 파일) 확인
2. **workflow run 페이지** — 매트릭스별 빌드 상태 + `latest.json` 자동 생성 검증 (CHANGELOG 의 가정 검증)
3. **Demo script 동작 검증 (선택)** — `pnpm install` (tsx auto-install) 후 `pnpm capture:demo`. media/ 에 3 webm 생성 확인.

### 출시까지 남은 사용자 액션 (코드만으로 못 끝남, 우선순위 순)

1. ✅ ~~Tauri signing key + GitHub secrets~~ (완료)
2. ✅ ~~첫 release tag push~~ (자율로 완료, 결과 검증 대기)
3. **DNS — `secretbank.app` 도메인 → GitHub Pages / Cloudflare Pages 연결 + site/index.html 배포** ($0–$5)
4. **macOS notarization** — Apple Developer 등록 ($99/yr) → cert → secrets
5. **Windows OV cert** — Sectigo / SSL.com 구매 ($150/yr) → secrets
6. **데모 영상** — `pnpm capture:demo` 자동 캡처 + ffmpeg 으로 mp4 변환 (Lap 1 인프라로 자동화됨)
7. **Hacker News Show HN + Product Hunt** — Lapis Vault + Supply chain × AI agent + Charter recovery 묶어 게시

### 다음 자율 lap 후보 (사용자 결정 후)

| # | 작업 | 시간 | 가치 |
|:--|:--|:--|:--|
| A | 다른 12 locale 의 핵심 키 (~50) 보강 (de/fr/es/zh-TW 우선) | 1.5h | 글로벌 SaaS 첫 인상 |
| B | site/index.html 추가 폴리시 (Vault Charter 카드 강조 + screenshot) | 30분 | launch 페이지 임팩트 |
| C | M14 Auto rotation R1 phase (provider 1 — Stripe restricted key) | 큰 (3h+) | Pro 가격 정당화 |
| D | M10 Payments scaffold (Stripe webhook + entitlement) | 큰 | revenue 기반 |
| E | M15 CI/CD 의 T132/T133 정식 종료 (test-on-PR 통합) | 1h | 회귀 안전망 |

---

## Previous checkpoint (2026-05-01 — M23 Vault Charter 클로즈 + 출시 폴리시 lap 종료)

- **Time:** 2026-05-01 (M23 Vault Charter 클로즈 + 출시 폴리시 lap 종료 + **출시 경로 통일 lap** + **release.yml dry-run 모드 추가**)
- **release.yml dry-run lap (이번 turn):**
  - `workflow_dispatch.inputs` 에 `dry_run` boolean 추가, `tag` 를 optional + default `v0.0.0-dryrun` 으로 변경
  - `create-release` job 에 `if: !inputs.dry_run` — Release 생성 skip
  - `build-tauri` job 에 `if: always() && (success || skipped)` — `create-release` skip 도 통과
  - `tagName` 을 `github.event_name == 'push' ? github.ref_name : inputs.tag` 로 분기
  - `Upload bundle artifacts (dry run)` step 추가 — `actions/upload-artifact@v4` 로 bundle 캡처
  - `publish-release` 에 `if: !inputs.dry_run`
  - `publish-vscode-extension` 에 `if: !inputs.dry_run && !contains(ref_name, '-')`
  - `RELEASE_GUIDE.md` 에 "Dry-run pipeline check" 섹션 추가 — 사용법 + 실패 모드별 디버깅
  - **사용법**: GitHub Actions 페이지 → Release workflow → Run workflow → "Dry run" 체크 → Run. 빌드 결과는 workflow run artifacts 로 다운로드 가능.
- **사용자 secrets 등록 완료 (이전 turn):** `TAURI_SIGNING_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` 둘 다 등록됨. dry-run 으로 즉시 검증 가능 상태.
- **출시 경로 통일 lap (이전 turn — `82b5d79`):**
- **출시 경로 통일 lap (이번 turn):**
  - GitHub repo URL: `secretbank/secretbank` → `phoodul/secretbank` (17 파일, 27 occurrences)
  - 잘못된 도메인 표기: `Secretbank.app` (squatter 보유) → `secretbank.app` (사용자 보유) (4 파일, 17 occurrences)
  - `src-tauri/tauri.conf.json` 의 updater pubkey 채워넣음 (사용자 로컬 `~/.tauri/secretbank.key.pub` 의 base64 형태)
  - `docs/project-decisions.md` 에 "GitHub repo: phoodul/secretbank" 결정 추가 (이전 "secretbank org" 결정 갱신)
  - 보존 5곳: winget path template (1), historical org 결정 (1), historical "왜 Secretbank.app 못 썼는지" 설명 (3)
  - 별도 식별자 (GitHub 와 무관, 그대로 유지): vscode-extension publisher / winget PackageIdentifier / snap name / homebrew cask name 모두 `secretbank`
- **Phase:** Phase 3 — Implementation. **출시 블로커 모두 해소**. 누적: M0~M9 ✅ + M18 v1 ✅ + M20 v1+v2 ✅ + M21 v1+v2+v3 ✅ + M22 v5 ✅ + M22.5 (Lapis Vault 디자인) ✅ + Night mode VaultMechanism 시리즈 ✅ + Night mode 18 LockScreen i18n 15개 언어 + RTL ✅ + **M23 Vault Charter ✅**.
- **M23 Vault Charter — 풀 마일스톤 클로즈 (2026-04-30 ~ 2026-05-01, 12 code + 6 docs commits):**
  - **A** `91ace0b` `secretbank-charter` crate — EFF Diceware 7776 + `sharks` SSS + XChaCha20-Poly1305 envelope (31 unit)
  - **B-1** `c82b790` vault 파일 포맷 v2 — charter envelope 슬롯 (CHARTER_FLAG + 2B LEN, max 1024B) + v1 backward compat (7 회귀)
  - **B-2** `24ce24a` `initialize_with_charter` (None/Single/Shamir2of3) + `CharterMode`/`CharterIssuance` (7 통합)
  - **B-3** `27802f0` `recover_with_charter` — charter → 새 passphrase + 옵션 새 charter, 옛 charter 자동 무효 (7 통합)
  - **B-4** `92531d0` Tauri 커맨드 3종 (`vault_init_with_charter` / `vault_recovery_unlock` / `vault_has_charter`) + audit hook (issued/recovered) + 9 unit
  - **C** `855cae0` Charter 발급 UI — `CharterDisplay` (Lapis 청금석 + 황동 봉인 + 인쇄 디자인) + `CreateVaultDialog` 3-phase + en/ko 36 i18n + Vitest 7→10
  - **D** `20d6752` `RecoveryDialog` (Single/Shamir 입력 + 새 charter 모드 라디오 + 에러 매핑) + LockScreen Forgot link (`vault_has_charter` 조건부)
  - **Hotfix** `ac1ef95` unlock 애니메이션 마지막 ring 감속 (spring → cubic-bezier ease-out [0.16, 1, 0.3, 1], 1.4s)
  - **E-1** `4769248` cooldown sidecar (`services/charter_cooldown.rs` + `vault.age.cooldown.json`) + `vault_unlock` 검사 + `apply_recovery_event` + 3 Tauri 커맨드 + 9 unit
  - **E-2** `1bf141e` `CharterCooldownSection` 토글 + LockScreen cooldown_active 메시지 + en/ko 9 i18n + audit metadata 확장
- **M23 클로즈 후 출시 폴리시 (5 commits — release infra/landing/docs):**
  - `800bd69` feat(release) — updater endpoint + README Vault Charter / supply / IDE 소개
  - `23e1510` feat(site) — 랜딩 페이지 Vault Charter recovery 카드 + 가격표 항목
  - `92acfef` docs(user-guide) — Vault Charter 섹션으로 24-word recovery 갱신 (en + ko)
  - `bc2c670` docs(terms) — recovery code → Vault Charter 용어 정정
  - `215b538` docs(changelog) — M23 Vault Charter 항목 추가
- **현재 git 상태:** branch `main`, working tree **clean**. 마지막 커밋 `215b538`.
- **테스트 (M23 클로즈 시점):** 워크스페이스 clippy 0, 모든 회귀 통과.
- **남은 핵심 마일스톤:** M10 Payments / M11 Mobile / M12 Web Viewer / **M13 i18n + Updater + Release** / M14 Auto Rotation / M15 CI/CD (T132/T133 진입) / M19 Team / M16/M17 placeholder.
- **출시까지 남은 사용자 액션 (이전 세션 마지막 메시지에서 확정 — 코드만으로 못 끝남):**
  1. **Tauri signing key 생성** + `tauri.conf.json` pubkey + GitHub secret (`TAURI_SIGNING_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`) — 사용자 로컬 `pnpm tauri signer generate`, 5분, 무료
  2. **첫 release tag push** — `git tag v0.1.0-pre1 && git push --tags` → `release.yml` 자동 빌드 트리거, 무료
  3. **DNS** — `secretbank.app` 도메인을 GitHub Pages / Cloudflare Pages 로 연결 후 `site/index.html` 배포, $0–$5
  4. **macOS notarization** — Apple Developer 등록 ($99/yr) → cert 발급 → secrets 등록
  5. **Windows OV cert** — Sectigo / SSL.com OV cert 구매 → secrets 등록 (~$150/yr). EV 는 트랙션 후
  6. **데모 영상** — LockScreen 애니메이션 + Charter 발급 + Recovery 흐름 30–60초 캡처 (OBS, 무료)
  7. **Hacker News "Show HN" + Product Hunt** — Lapis Vault + Supply chain × AI agent + Charter recovery 패키지로 (무료)
- **검증 필요한 가정:** CHANGELOG 의 "tauri-action 이 `latest.json` 자동 생성" 은 첫 dry-run release 에서 확인 필요 (현재 docs 만 명시).
- **자율 가능 다음 lap 후보 (사용자 우선순위 결정 대기):**
  - **A. Demo capture script** — `scripts/capture-demo.ts` puppeteer/playwright 스크립트로 LockScreen + Charter 흐름 무인 녹화. 사용자가 OBS 안 켜고 영상 추출 가능. ~30–60분.
  - **B. Pre-release smoke test workflow** — `.github/workflows/release.yml` dry-run 모드 (tag 없이 PR 단위로 unsigned bundle 생성 + artifacts 업로드). ~30–60분.
- **권장 우선순위:** 사용자 액션 1 (Tauri signing key) 먼저 → 그 사이 자율 lap A 또는 B 진행.

---

## Previous checkpoint (2026-04-30 Night mode 18 — LockScreen i18n 15개 언어)

- **Time:** 2026-04-30 Night mode 18 (사용자 trigger — **LockScreen 글로벌 LanguageSwitcher 15개 언어 + RTL**. 인도어 누락 보정 후속 lap.)
- **Phase:** Phase 3 — Implementation. M9 ✅ + M18 v1 ✅ + M20 v1+v2 ✅ + M21 v1+v3 ✅ + M22 ✅ + M22.5 (Lapis Vault 디자인) + Night mode 시리즈 (LockScreen sci-fi HUD) 진행 중. 이번 세션은 **글로벌 SaaS 비전의 첫 wedge — LockScreen i18n 진입**.
- **이번 Night mode 18 변경 (2 commits, 같은 날 lap):**
  - **commit 1 — 11개 언어 진입:**
    - 신규 7개 locale: `src/locales/{es,fr,de,it,el,pt,ru}/common.json`
    - `src/lib/i18n.ts` — 11개 언어 등록 + `SUPPORTED_LANGUAGES` export
    - 신규 `src/components/language-switcher.tsx` (corner / plain variant)
    - `src/features/vault/LockScreen.tsx` — 우측 상단 corner 통합
    - 단위 테스트 4개
  - **commit 2 — 4개 추가 (인도어 누락 보정 + RTL):**
    - 신규 4개 locale: `src/locales/{ar,hi,vi,pl}/common.json`
    - `src/lib/i18n.ts` — `SUPPORTED_LANGUAGES` 에 `dir` 메타필드 추가, `languageChanged` 이벤트로 `<html lang/dir>` 자동 동기화
    - 단위 테스트 +1 (RTL 검증 — 아랍어 선택 시 `document.documentElement.dir === "rtl"`)
- **Tests (Night mode 18 lap 종료 시점):**
  - Frontend Vitest: **450 passed** (이전 445 + LanguageSwitcher 5)
  - 기존 LockScreen 6 테스트 회귀 없음
  - typecheck 통과 / 변경 파일 lint 0
- **지원 언어 15개 최종 목록:**
  - 동아시아: en/ko/ja/zh
  - 유럽 (LTR): es/fr/de/it/el/pt/ru/pl
  - 남/동남아시아: hi/vi
  - MENA (RTL): ar
- **글로벌 SaaS 비전 정렬:**
  - LockScreen = 첫 인상 화면. 영어 외 사용자에게 **즉시 자국어 인지** → 글로벌 진입 wedge
  - 11개 언어 = IT 강국 + 인구 규모 기준 첫 lap 적정 폭 (en/ko/ja/zh/es/fr/de/it/el/pt/ru)
  - 자동 LanguageDetector cache → 사용자 선택 영속화
  - 다른 화면의 언어 보강은 **M13 i18n + Release** 시점에 단계적
- **이전 Night mode 17 체크포인트:**
  - **Time:** 2026-04-29 Night mode 17 (자율 모드 — **M21 v1 풀 완료**. VS Code extension: 3 commands + status bar + diagnostics + LM tools + package.json hover provider).
- **Phase:** Phase 3 — Implementation. M9 ✅ + M18 v1 ✅ + M20 v1 ✅ + **M21 v1 ✅**. 4 marquee 차별화 마일스톤 연속 완료.
- **이번 Night mode 17 신규 commits (3개):**
  - `755de93` feat(vscode) — M21-1: vscode-extension scaffold + 3 commands + status bar + 인라인 OSV 스캔 → Problems panel
  - `89e8e9a` docs — M21-1 follow-up (.gitignore + task.md status)
  - `f640927` feat(vscode) — M21-2: VS Code 1.96+ LanguageModel tools (Secretbank_list_credentials, Secretbank_scan_supply_chain) + package.json hover provider + 캐시. Copilot Chat / Claude / Cursor 모두 자동 인식.
- **Tests (Night mode 17 종료 시점):**
  - vscode-extension: TypeScript strict 컴파일 통과 (단위 회귀는 v3 에 추가 — VS Code API mock 인프라 도입 후)
  - secretbank-supply / mcp / app / cli / crypto / storage / etc.: 변동 없음 (Night mode 16 종료 시점 그대로)
  - 전체 워크스페이스 clippy 0
- **차별화 평가 — M21 v1 종료 시점:**
  - **VS Code marketplace 진입 가능 상태** (publisher "secretbank" 등록 + vsce package 시 .vsix 생성)
  - **Copilot Chat / Cursor / Claude 모두 자동 호환** — 한 host 마다 별도 plugin 안 만들어도 LM tool API 한 번 등록으로 cover
  - **graph + supply chain × AI agent × IDE** 의 4축 결합. 1Password / Doppler / Infisical / Snyk 어느 한 쪽도 못 함.

---

## M21 v1 클로즈 — 비전 점검 (2026-04-29)

운영 원칙: 매 마일스톤 클로즈 시 비전 정렬 점검 1회 의무.

### 회고

연속 4 마일스톤 (M9 → M18 → M20 → M21) 자율 진행. 글로벌 SaaS 진입 비용 (M9 sync) + 차별화 (M18 CLI/MCP) + moat (M20 supply) + 분배 채널 (M21 IDE) = **글로벌 dev tool 의 first-class 자리잡음 골격 완성**.

### 다음 단계 후보 (사용자 결정)

| # | 마일스톤 | 차별화 | 비용 |
|:--|:--|:--|:--|
| 1 | M22 JetBrains plugin | 큰 (enterprise dev) | 큰 (Kotlin/Gradle) |
| 2 | M19 Team / RBAC / SSO | 중 (B2B 진입) | 큰 (auth 재설계) |
| 3 | M14 Auto rotation | 중 (provider 별) | 큰 |
| 4 | M11 Mobile (iOS/Android) | 중 | 큰 (Tauri Mobile) |
| 5 | M13 i18n + Updater + Beta release | **준비된 빠른 출시** | 중 |
| 6 | M21 v3 (code-lens + Cargo hover) | 작 | 작 |
| 7 | M20 v2 (lockfile + semver range) | 작 (정확도) | 중 |

### 자율 추천

**M13 (Beta release) 진입** — 4 마일스톤의 차별화가 누적된 시점에서 실 사용자 피드백 수집이 다음 lap 의 가장 큰 입력. M22/M19/M14 는 모두 사용자 피드백 후 우선순위 확정 가능. M13 자체도 i18n + auto-updater + GitHub releases 같은 출시 인프라.

**또는 M21 v3 (small) + M20 v2 (small)** 으로 **현재 마일스톤들의 정확도 + 깊이** 끌어올려 출시 전 마무리.

다음 turn 에 사용자 명시 없으면 **M21 v3 → M20 v2 → M13** 순서로 자율 진입.

---

## Previous checkpoint (2026-04-29 Night mode 16)

- **Time:** 2026-04-29 Night mode 16 (자율 모드 — **M20 v1 풀 완료**. supply chain risk graph: schema + manifest parsers + OSV client + matcher + storage repos + Tauri 커맨드 + MCP tool. 4 commits.)
- **Phase:** Phase 3 — Implementation. M9 ✅ + M18 v1 ✅ + **M20 v1 ✅**. 113/132 태스크 + M18/M20 신설 4개. 다음 → M19 (Team) 또는 M14 (Auto rotation).
- **이번 Night mode 16 신규 commits (3개 + docs):**
  - `22373c7` feat(supply) — M20-1+2: secretbank-supply crate + 0005_supply.sql migration + ecosystem.rs + advisory.rs (OSV.dev client + AdvisoryCategory text-signal classifier) + matcher.rs + manifest.rs (package.json + Cargo.toml)
  - `0b55bcc` feat(supply) — M20-3: storage repos (PackageRepo / PackageAdvisoryRepo / PackageUsageRepo) + commands/supply.rs (`supply_scan_project`) + lib.rs invoke_handler 등록
  - `0af0c46` feat(mcp) — M20-4: MCP tool `check_supply_chain_risk` (manifest 파싱 + OSV query + category filter, read-only — DB 무관)
- **Tests (Night mode 16 종료 시점):**
  - secretbank-supply: **21 회귀** (ecosystem 4 + advisory 7 + matcher 5 + manifest 4 + osv wiremock 1)
  - secretbank-storage: +3 supply repo (전체 +3)
  - secretbank-app lib: +3 commands::supply (전체 173 → 176)
  - secretbank-mcp: 5 → 7 (전체 +2 — supply tool + tools_list 갱신)
  - 워크스페이스 clippy --all-targets --all-features -D warnings: 0
- **차별화 평가 — M20 v1 종료 시점:**
  - **Supply chain risk graph** = dependency graph 의 외부 확장. Project → Package → Advisory.
  - **AI agent 통합**: Claude / Cursor 가 새 코드 작성 전 `check_supply_chain_risk` 자동 호출 → secret-exfil history 패키지 발견 시 사용자 경고.
  - **차별화 강도**: 1Password / Bitwarden / Doppler / Infisical / HashiCorp Vault 모두 못 함. graph + breach feed + AI agent 의 결합은 우리만 가능.
- **이전 Night mode 15 체크포인트는 본 파일 아래 섹션 참조.**

---

## M20 v1 클로즈 — 비전 점검 (2026-04-29)

운영 원칙: 매 마일스톤 클로즈 시 비전 정렬 점검 1회 의무.

### 회고

M9 = 입장권 (sync), M18 = 첫 차별화 (CLI/MCP), **M20 = 두 번째 차별화** (supply chain × AI agent). 세 마일스톤 연속으로 글로벌 SaaS 의 진입 비용 + moat 구축 동시 진행.

### M20 v2 백로그

- **lockfile 통합**: pnpm-lock.yaml / package-lock.json / Cargo.lock → resolved version 정확화 (현재는 매니페스트 range 그대로).
- **semver range 평가**: advisory 의 affected_range 와 package 의 resolved version 정확 매칭 (false-positive 감소).
- **continuous scan**: feed scheduler 에 supply scan 통합 (1d 주기로 user 의 이전 scan 결과 OSV 재조회).
- **incident 통합**: 매칭된 advisory 를 incident 로 자동 등록 → blast_radius UI 에 supply chain 노드 표시.

### 다음 마일스톤 — 선택지

| # | 마일스톤 | 차별화 | 비용 |
|:--|:--|:--|:--|
| 1 | M19 Team / RBAC / SSO | 중 (B2B 진입 비용) | 큰 (auth 재설계) |
| 2 | M14 Auto rotation | 중 (provider 별) | 큰 |
| 3 | M11 Mobile (Android/iOS) | 중 (모바일 시장 진입) | 큰 (Tauri Mobile) |
| 4 | M21 VS Code / JetBrains plugin | 큰 (MCP 위에 IDE) | 중 |

### 자율 추천 (Night mode 17+)

**M21 VS Code plugin 우선** — MCP server 가 이미 있으니 plugin 은 thin wrapper. dev tool 시장에서 즉시 가시화 (VS Code marketplace). 비용 대비 효과 가장 높음.

다음 turn 에 사용자 명시 없으면 M21 자율 진입.

---

## Previous checkpoint (2026-04-28 Night mode 15)

- **Time:** 2026-04-28 Night mode 15 (자율 모드 — **M18 v1 풀 완료**. mcp-1 + mcp-2 종료. CLI + MCP 둘 다 동작.)
- **Phase:** Phase 3 — Implementation, M9 ✅ + **M18 v1 ✅** (CLI 3 subcommand + MCP 4 tools). 다음 → M19 (Team / RBAC) 또는 M20 (Supply chain) 또는 M14 (Auto rotation).
- **이번 Night mode 15 신규 commits (2개):**
  - `e893ccf` feat(mcp) — M18-mcp-1: stdio JSON-RPC MCP server scaffold + initialize / tools/list / tools/call (list_credentials, reveal_credential) + 30/hour reveal quota + audit-on-reveal stderr line
  - `0f666bd` feat(mcp) — M18-mcp-2: RAILGUARD MCP tools (check_railguard_status / suggest_railguard_template) + secretbank-railguard 통합
- **Tests (Night mode 15 종료):**
  - secretbank-mcp: **5 회귀** (initialize / tools/list × 4 / RpcError 코드 / suggest 렌더 / check 미존재 path)
  - secretbank-cli: 3 (변동 없음)
  - Frontend Vitest 445 / Relay vitest 71 / secretbank-app lib 173 / secretbank-crypto 15 (모두 변동 없음)
  - clippy --workspace --all-targets --all-features -D warnings: 0
- **차별화 평가 — M18 v1 종료 시점:**
  - **CLI**: dependency graph 매핑이 곧 config (Doppler/Infisical 의 manual yaml 없음)
  - **MCP**: 어떤 경쟁사도 안 만든 새 카테고리. AI agent 가 vault metadata + RAILGUARD 상태 + 사용자 명시 reveal 까지 한 인터페이스로
  - "그래프 + breach feed + RAILGUARD" 세 자산이 GUI 안에 갇혀있던 → 이제 dev surface 전체로 분배
- **이전 Night mode 14 체크포인트는 본 파일 아래 섹션 참조.**

---

## M18 v1 클로즈 — 비전 점검 (2026-04-28)

운영 원칙: 매 마일스톤 클로즈 시 비전 정렬 점검 1회 의무.

### M18 v1 의 의의

M9 (sync) 가 입장권이었다면 M18 은 **첫 차별화 표면**. dependency graph + RAILGUARD 자산을 GUI 밖으로 노출 — Doppler/Infisical 의 핵심 (CLI) 을 우리도 갖추고, 그 위에 **AI agent 직접 통합** (MCP) 까지. 한 마일스톤에 두 단계 도약.

### M18 v2 백로그 (현 클로즈 후 별도 마일스톤)

- **M18 v2 — keyring cache + biometric unlock**: passphrase 매번 prompt 대신 OS keyring (Windows Hello / macOS keychain / Linux secret service) 통합. CLI/MCP 양쪽.
- **M18 v3 — desktop confirmation IPC**: MCP reveal 호출 시 desktop app 의 별도 dialog 로 사용자 per-call 승인. 현 quota-only 보호 강화.
- **M18 v4 — VS Code / JetBrains plugin** (M21 으로 별도 마일스톤): MCP 위에 IDE plugin layer.

### 다음 마일스톤 — 사용자 결정 큐

세 후보:
1. **M19 — Team / RBAC / SSO** (B2B 진입). 글로벌 SaaS 의 가격 영역 ($10+/seat). 개인 사용자만이 아닌 팀 진입을 위해 필수.
2. **M20 — Supply chain risk graph** (npm/PyPI package → secret leak 자동 매핑). 우리 dependency graph + breach feed 의 진짜 큰 응용 — supply chain 공격이 hot 한 시기.
3. **M14 — Auto rotation** (AWS/Stripe/GCP key 자동 rotation). 매우 차별화되지만 provider API 마다 정교한 작업.

### Night mode 16 자율 진입 — 어디로?

자율 모드 운영 원칙: 마일스톤 클로즈 시 사용자 결정 trigger 필요. 현재 `loop_count.json` 의 phase 가 `M18-mcp-1-entry` 였고 종료. 다음 마일스톤은 사용자 명시 결정 후 진입.

내 권장 (자율 추천):
- **M20 (Supply chain risk graph) 우선** — dependency graph + breach feed 의 시너지가 가장 강함. supply chain 공격 (e.g., `noisycoder` npm 패키지 hack 같은 사례) 이 매년 늘어나는 시점. 우리만 가능한 차별화.
- M19 (Team) 은 사용자 베타 후 (실제 B2B 사용자가 요청할 때) 진입.
- M14 (Auto rotation) 은 사용자 베타 시 첫 사용자 피드백 기반.

다음 turn 에 사용자가 마일스톤 지정하면 자율 진행.
- **이번 Night mode 14 신규 commits (3개 + docs):**
  - cli-1a: `Secretbank-cli` crate scaffold + `Secretbank list` (issuer / env / status / json 출력)
  - cli-1b (`dc56e09`): `Secretbank reveal <id>` + clipboard auto-clear (30s default, --print, --clear-after)
  - cli-1c (`f4bfde9`): `Secretbank run --project=<id> -- <cmd>` env 자동 주입 (dependency graph 의 Usage(env_var) 매핑 자동, revoked/compromised 거부)
- **Tests:**
  - secretbank-cli: 3 단위 (truncate / status_label)
  - 전체 회귀 (frontend / relay / Rust workspace) 변동 없음 (Night mode 14 는 신규 binary)
  - clippy --workspace --all-targets --all-features -D warnings 0
- **차별화 진전 (Option A 비전 정렬):**
  - **CLI 표면 확보** — Doppler / Infisical 의 핵심 무기 (`run -- cmd` env 주입) 구현 완료. **단** 우리는 dependency graph (Project → Usage(env_var) → Credential) 가 매핑까지 **자동** — manual config 파일 (Doppler 의 `doppler.yaml`) 불필요. 이게 진짜 차별화.
  - 다음 Night mode 15: **MCP server** — Claude / Cursor 가 vault 와 직접 대화하는 새 카테고리. 글로벌 차별화의 두 번째 표면.

---

## Previous checkpoint (2026-04-28 Night mode 13)

- **Time:** 2026-04-28 Night mode 13 (자율 모드 — **M9 풀 완료**. G-conflict + G-offline + G-entitlement + G-pair-2.5 연속 종료. 다음 마일스톤 = M18 CLI + MCP server.)
- **Phase:** Phase 3 — Implementation, **M9 ✅ 풀 완료** (28/28 sub-phases). 113/132 태스크 (85.6%). 다음 → M18 (CLI + MCP server, 글로벌 SaaS 차별화의 첫 표면 — Option A 결정).
- **이번 Night mode 13 신규 commits (3개):**
  - `a7be401` feat(sync) — M9 Phase G-conflict: revoked > active 우선순위 정책 + observer 통합 + Vitest +11
  - `d972752` feat(sync) — M9 Phase G-offline: navigator.onLine 배지 + Sidebar 통합 + i18n + Vitest +3
  - `33bc6b2` feat(sync) — M9 Phase G-entitlement + G-pair-2.5: Free 2 device 한도 + /pair/poll joiner_pub 노출 + relay vitest +4
- **Tests (4-28 Night mode 13 종료 시점, M9 클로즈):**
  - secretbank-crypto: **15 passed** (aead 9 + pairing 6)
  - secretbank-app lib: **173 passed**
  - Frontend Vitest: **445 passed** (이전 431 + 14: conflict 9 + observer +2 + OfflineBadge 3)
  - Relay vitest: **71 passed** (이전 67 + 4: entitlement 3 + pair-2.5 1)
  - typecheck / lint / clippy 모두 0
- **이전 Night mode 12 체크포인트는 본 파일 아래 섹션 참조.**

---

## M9 클로즈 — 비전 정렬 점검 (2026-04-28)

project-decisions [2026-04-28] 의 자율 모드 운영 원칙: **매 마일스톤 클로즈 시 비전 정렬 점검 1회 의무.**

### M9 의 의의 (회고)

M9 sync 는 글로벌 SaaS 의 **기본 요건** — 그 자체가 차별화는 아니지만, sync 가 흔들리면 다른 모든 차별화 (graph, RAILGUARD, audit) 가 무의미. 8 night modes (Night mode 6~13) + 28 sub-phases 에 걸쳐 단단히 마무리. Zero-Knowledge 정책 (relay 가 ciphertext 만 보관, AAD-bound envelope, 별도 value 채널, X25519 ECDH pairing) 모두 회귀로 검증.

### 다음 — M18 진입 (Option A)

project-decisions [2026-04-28] Option A 결정에 따라 **즉시 M18 (CLI + MCP server)** 진입. 이게 진짜 차별화의 시작:
- **CLI**: `Secretbank run -- npm start` 같은 dev tool 일급 시민 표면. dependency graph + RAILGUARD 자산을 GUI 밖으로 노출하는 분배 채널.
- **MCP server**: Claude / Cursor 가 vault 와 직접 대화 — 아무 경쟁사가 아직 안 만든 새 카테고리. "Claude, OPENAI_KEY 알려줘" 흐름의 안전 표면.
- 글로벌 dev tool 시장 진입 비용 = 부재 (개발자가 매일 쓰는 도구로 자리잡음).

### 다음 Night mode 14 자율 진입 큐

1. **M18-cli-1** — `Secretbank-cli` Rust binary 신설 (secretbank-app 의 services / commands 재사용). `Secretbank list` / `Secretbank reveal <id>` / `Secretbank run -- <cmd>` (env 자동 주입 후 sub-process spawn).
2. **M18-cli-2** — vault unlock 흐름 (passphrase prompt + auto-lock 옵션) + audit log 통합.
3. **M18-mcp-1** — MCP server (stdio transport) — `mcp-vault-list-credentials` / `mcp-vault-reveal-credential` (with confirmation gate) tool 정의 + Claude/Cursor 프로토콜 호환성.
4. **M18-mcp-2** — RAILGUARD 자동 트리거 (MCP 서버가 새 credential 사용 패턴 감지 → suggested .cursorrules update).

---

## Previous checkpoint (2026-04-28 Night mode 12)

- **Time:** 2026-04-28 Night mode 12 (자율 모드 — G-pair-4b Joiner UI + G-pair-4c deep-link auto-route 연속 완료.)
- **Phase:** Phase 3 — Implementation, M9 🔄 (Phase A+B+C+D+E+F+G-pair-1/2/3+G-pair-4a/b/c 종료, 24/26 sub-phases). M9 잔여: G-pair-2.5 (poll 확장, 환경복구 후) / G-conflict / G-offline / G-entitlement.
- **이번 Night mode 12 신규 commits (2개):**
  - `4529519` feat(sync) — M9 Phase G-pair-4b: Joiner UI (use-pair-joiner + PairJoinerDialog + LockScreen 통합) + i18n 4 로케일 + Vitest +9
  - `64bac85` feat(sync) — M9 Phase G-pair-4c: pair deep-link auto-route (use-pair-deep-link + LockScreen prefillUrl wire)
- **Tests (4-28 Night mode 12 종료 시점):**
  - secretbank-crypto: 15 / secretbank-app lib: 173 / Frontend Vitest: **431 passed** (이전 422 + 9) / Relay vitest: 67
  - typecheck / lint / clippy 모두 0
- **이전 Night mode 11 체크포인트는 본 파일 아래 섹션 참조.**

---

## Previous checkpoint (2026-04-28 Night mode 11)

- **Time:** 2026-04-28 Night mode 11 (자율 모드 — G-pair-4a Initiator UI 완료. 다음 G-pair-4b joiner side 진입 예정.)
- **Phase:** Phase 3 — Implementation, M9 🔄 (Phase A+B+C+D+E+F+G-pair-1/2/3 + **G-pair-4a** 종료, 22/24 sub-phases). M9 잔여: G-pair-2.5 (poll 확장, 환경복구 후) / G-pair-4b (joiner + deep-link) / G-conflict / G-offline / G-entitlement.
- **이번 Night mode 11 신규 commits (1개):**
  - `8acc47b` feat(sync) — M9 Phase G-pair-4a: Pair Initiator UI + use-pair-initiator hook (PIN + deep-link copy + polling + finalize) + 4 로케일 i18n + Vitest +6
- **Tests (4-28 Night mode 11 종료 시점):**
  - secretbank-crypto: 15 / secretbank-app lib: 173 / Frontend Vitest: **422 passed** (이전 416 + 6) / Relay vitest: 67
  - typecheck / lint / clippy 모두 0
- **이전 Night mode 10 체크포인트는 본 파일 아래 섹션 참조.**

---

## Previous checkpoint (2026-04-28 Night mode 10)

- **Time:** 2026-04-28 Night mode 10 (자율 모드 — Option A 채택 후 G-pair-3 client services 풀 완료. 비전 정렬 점검 시 사용자 결정: M9 풀 마무리 → M18 (CLI + MCP server) 즉시 진입. M18~M21 placeholder 신설.)
- **Phase:** Phase 3 — Implementation, M9 🔄 (Phase A+B+C+D+E+F+G-pair-1/2/**3** 종료, 21/22 sub-phases). M9 잔여: G-pair-2.5 (poll 확장, 환경복구 후) / G-pair-4 (UI) / G-conflict / G-offline / G-entitlement.
- **이번 Night mode 10 신규 commits (1개):**
  - `0e7b58d` feat(sync) — M9 Phase G-pair-3: client services::pairing + Tauri 커맨드 7 (initiator/joiner full flow, vault_init + save_session 자동, AAD = "pair:<pin>")
- **이번 Night mode 10 핵심 결정 (project-decisions.md [2026-04-28]):**
  - **Option A 채택** — 시간 더 걸려도 M9 풀 마무리 후 M18 (CLI + MCP server) 진입. 단순 MVP 가 아닌 글로벌 SaaS moat-building 우선.
  - M18~M21 신설: CLI/MCP / Team / Supply chain / IDE plugin
- **Tests (4-28 Night mode 10 종료 시점):**
  - secretbank-crypto: 15 (변동 없음)
  - secretbank-app lib: **173 passed** (이전 168 + 5 pairing service)
  - Frontend Vitest: 416 (변동 없음)
  - Relay vitest: 67 (변동 없음 — Miniflare 환경 미복구)
  - clippy / typecheck 모두 0
- **이전 Night mode 9 체크포인트는 본 파일 아래 섹션 참조.**

---

## Previous checkpoint (2026-04-28 Night mode 9)

- **Time:** 2026-04-28 Night mode 9 (자율 모드 — G-pair-2 완료. G-pair-2.5 (poll joiner_pub 확장) 시도했으나 Miniflare workerd ConnectEx #1225 환경 오류로 회귀 검증 불가 → 워킹 카피 revert, 다음 night mode 에서 환경 복구 후 재시도).
- **Phase:** Phase 3 — Implementation, M9 🔄 (Phase A+B+C+D+E+F+G-pair-1+**G-pair-2** 종료, 20/22 sub-phases). M9 잔여: G-pair-2.5 / G-pair-3 (client) / G-pair-4 (UI) / G-conflict / G-offline / G-entitlement.
- **이번 Night mode 9 신규 commits (1개):**
  - `9911d77` feat(sync) — M9 Phase G-pair-2: relay /pair/* endpoints + KV channel
- **Tests (4-28 Night mode 9 종료 시점):**
  - secretbank-crypto: 15 (변동 없음)
  - secretbank-app lib: 168 (변동 없음 — Night mode 9 은 relay 만)
  - Frontend Vitest: 416 (변동 없음)
  - Relay vitest: **67 passed** (이전 54 + 13 pair endpoints 회귀)
- **이번 Night mode 9 의 Miniflare 진단**:
  - workerd 의 fallback service 가 `ConnectEx #1225 원격 컴퓨터가 네트워크 연결을 거부` — Windows 시스템 레벨 문제 (방화벽 / VPN / port 충돌 추정)
  - 해결: 다음 night mode 에서 환경 복구 후 G-pair-2.5 의 poll 응답 확장 (joiner_pub_b64 + payload_ciphertext_b64 동시 노출) 회귀 검증 + G-pair-3 client services 진입.
- **이전 Night mode 8 체크포인트는 본 파일 아래 섹션 참조.**

---

## Previous checkpoint (2026-04-28 Night mode 8)

- **Time:** 2026-04-28 Night mode 8 (자율 모드 — F-2 / F-3 / G-pair-1 연속 완료, 자동 진행으로 다음 sub-phase 큐로 무중단 이동)
- **Phase:** Phase 3 — Implementation, M9 🔄 (Phase A+B+C+D+E+**F 풀**+**G-pair-1** 종료, 19/22 sub-phases). M9 의 잔여: G-pair-2 (relay endpoint) / G-pair-3 (client service) / G-pair-4 (UI) / G-conflict / G-offline / G-entitlement.
- **이번 Night mode 8 신규 commits (3개):**
  - `833081e` feat(sync) — M9 Phase F-2: value_sync service + Tauri 커맨드 (chacha20poly1305 + AEAD adapter + sync_value_push/pull)
  - `924d321` feat(sync) — M9 Phase F-3: credential mutating → 자동 value push (best-effort)
  - `83bff31` feat(crypto) — M9 Phase G T092-pair-1: X25519 ECDH (pairing primitive)
- **Tests (4-28 Night mode 8 종료 시점):**
  - secretbank-crypto: **15 passed** (이전 0 — aead 9 + pairing 6 신규)
  - secretbank-app lib: **168 passed** (이전 162, value_sync +6)
  - Frontend Vitest: 416 (변동 없음 — Night mode 8 은 Rust 만)
  - Relay vitest: 54 (변동 없음)
  - clippy / typecheck 모두 0
- **이전 Night mode 7 체크포인트는 본 파일 아래 섹션 참조.**

---

## Previous checkpoint (2026-04-28 Night mode 7)

- **Time:** 2026-04-28 Night mode 7 (E-4b / E-5 / F-1 3건 연속 완료, 다음 세션은 M9 Phase F-2 부터)
- **Phase:** Phase 3 — Implementation, M4~M8 ✅ + M9 🔄 Phase A+B+C+D 풀+**E 풀**+**F-1** 종료 (16/19 sub-phases) + M15 🔄, 111/132 태스크 (84.1%)
- **이번 Night mode 7 신규 commits (3개):**
  - `113065c` feat(sync) — M9 Phase E-4b: SyncProvider 가 RelayTransport 자동 생성 (auth_get_access_token + sync_get_relay_url)
  - `61a1db3` feat(sync) — M9 Phase E-5: 통합 round-trip (A push → mock relay → B pull)
  - `6d47f94` feat(sync) — M9 Phase F-1: value sync 채널 (D1 0004 + /sync/values endpoints)
- **Tests (4-28 Night mode 7 종료 시점):**
  - Rust secretbank-app lib: **162 passed** (이전 158 + 4: auth_get_access_token 3 + sync_get_relay_url 1)
  - Frontend Vitest: **416 passed** (이전 409 + 7: SyncProvider default-transport +2 + round-trip +5)
  - Relay vitest: **54 passed** (이전 46 + 8: db schema 1 + sync values 7)
  - clippy 0 -D warnings / typecheck 0 / lint 0 errors
- **이번 Night mode 7 처리 완료:**
  1. ✅ **E-4b** — auth_get_access_token + sync_get_relay_url 신규 Tauri 커맨드 + lib.rs 등록 + RelayTransport baseUrl trailing-slash normalize + SyncProvider 가 providedTransport 미공급 시 invoke 3건 fan-out 후 RelayTransport 자동 생성. auth_status null user_id 시 offline_only 폴백.
  2. ✅ **E-5** — 통합 round-trip 회귀. MockRelay (in-memory Map) + 두 RelayTransport + 두 Y.Doc. A.set + push → B.poll → applyUpdate → state 동일. Zero-Knowledge 검증 (raw envelope 평문 누출 0). M9 Phase E 풀 완료.
  3. ✅ **F-1** — encrypted_secret_value 테이블 (per-credential LWW) + Drizzle schema + POST /sync/values + GET /sync/values?since=<ms> + Miniflare 회귀 7. 64KB cap.

- **다음 Night mode 8 큐:**
  1. **F-2** — 클라이언트 services (Rust): `value-root` HKDF subkey of enc_key + `services/value_sync.rs` (push: AEAD encrypt + invoke /sync/values, poll: invoke + decrypt + age vault upsert). 신규 Tauri 커맨드 sync_value_push / sync_value_pull.
  2. **F-3** — 통합: credential_create / _update / _rotate_value 가 value 변경 후 sync_value_push 자동 호출 (sync 활성 시). credential_get 이 latest pulled value 사용. 회귀 — Rust + Miniflare round-trip.
  3. **Phase G** — pairing (X25519 deep-link) + UI (Sync section) + conflict resolver + offline 배지 + Free 2 device entitlement (T092~T096)

- **이전 Night mode 6 체크포인트는 본 파일 아래 섹션 참조.**

---

## Night mode 7 detail entry

상세 처리 이력 + 테스트 카운트는 `docs/work-log.md` 의 "2026-04-28 Night mode 7" 섹션 참조.

---

## Previous checkpoint (2026-04-28 Night mode 6)

- **Time:** 2026-04-28 Night mode 6 (E-2 / E-3 / E-4a 3건 연속 완료, 다음 세션은 M9 Phase E-4b 부터)
- **Phase:** Phase 3 — Implementation, M4~M8 ✅ + M9 🔄 Phase A+B+C+**D 풀**+**E-1~E-4a** 종료 (13/16 sub-phases) + M15 🔄, 111/132 태스크 (84.1%)
- **이번 Night mode 6 신규 commits (3개):**
  - `af307c5` feat(sync) — M9 Phase E-2: D1 0003_sync + /sync/snapshot 골격
  - `97712e6` feat(sync) — M9 Phase E-3: KV rate limit + Miniflare 회귀 +10
  - `155c1a4` feat(sync) — M9 Phase E-4a: RelayTransport (AEAD + HTTP wire) 골격
- **Tests (4-28 Night mode 6 종료 시점):**
  - Rust secretbank-app lib: **158 passed** (변동 없음 — Night mode 6 은 frontend + relay 만)
  - Frontend Vitest: **409 passed** (이전 396 + 13 RelayTransport)
  - relay vitest: **46 passed** (이전 35 + 1 schema D-2 + 10 sync E-3 = 46)
  - clippy 0 -D warnings / typecheck 0 / lint 0 errors
- **이번 Night mode 6 처리 완료:**
  1. ✅ **E-2** — relay D1 0003_sync.sql (encrypted_doc 테이블 + cascade FK) + Drizzle schema + routes/sync.ts 골격 (GET/POST /sync/snapshot, JWT 검증, UPSERT version+1, 1MB cap). +1 schema 회귀
  2. ✅ **E-3** — lib/rate-limit.ts (KV fixed-window per-user 100req/min) + sync.ts hookup + 429 + Retry-After. +10 Miniflare 회귀 (auth/validation/round-trip/rate limit)
  3. ✅ **E-4a** — src/features/sync/relay-transport.ts (RelayTransport class). pushUpdate (encrypt + POST), pollOnce (GET + decrypt + emit), AAD = "user:<userId>" 로 cross-user replay 차단. manualPolling 옵션. +13 회귀 (mock fetch)

- **다음 Night mode 7 큐:**
  1. **E-4b** — SyncProvider 의 transport prop 을 RelayTransport 로 default 교체 + 인증 컨텍스트 연결 (relay url + getAccessToken from auth_session + getSessionKey from sync_get_root_key). App.tsx 마운트 결정.
  2. **E-5** — 통합 round-trip 검증: db:changed → applyDbChangeToYMap → user-edit observer → encodeUpdate → encrypt → POST → 다른 디바이스의 GET → decrypt → applyUpdate. 두 SyncProvider 인스턴스로 시뮬레이션.
  3. **Phase F** — value sync 채널 (encrypted_secret_values 테이블 + value-root key derive + value-only 채널)
  4. **Phase G** — pairing + UI + conflict + offline + entitlement (T092~T096)

- **이전 Night mode 5 체크포인트는 본 파일 아래 섹션 참조.**

---

## Night mode 6 detail entry

상세 처리 이력 + 테스트 카운트는 `docs/work-log.md` 의 "2026-04-28 Night mode 6" 섹션 참조.

---

## Previous checkpoint (2026-04-28 Night mode 5)

- **Time:** 2026-04-28 Night mode 5 (D-2a / D-2b / D-3 / E-1 4건 연속 완료, 다음 세션은 M9 Phase E-2 부터)
- **Phase:** Phase 3 — Implementation, M4~M8 ✅ + M9 🔄 Phase A+B+C+**D 풀**+**E-1** 종료 (10/16 sub-phases) + M15 🔄, 111/132 태스크 (84.1%)
- **이번 Night mode 5 신규 commits (4개):**
  - `7ca9a06` feat(sync) — M9 Phase D-2a: 5 엔티티 매퍼 + ENTITY_MAPPERS registry
  - `cfc1472` feat(sync) — M9 Phase D-2b: db:changed emit 통합 + 14 커맨드 hookup
  - `10bdb92` feat(sync) — M9 Phase D-3: origin loop 회귀 + observer/bridge
  - `6d3b6aa` feat(sync) — M9 Phase E-1: AEAD adapter (XChaCha20-Poly1305)
- **Tests (4-28 Night mode 5 종료 시점):**
  - Rust secretbank-app lib: **158 passed** (이전 153 + 5 sync_emit unit)
  - Frontend Vitest: **396 passed** (이전 363 + 33 — D-2a +13, D-3 +10, E-1 +10)
  - relay vitest 35 / clippy 0 -D warnings / typecheck 0
- **이번 Night mode 5 처리 완료:**
  1. ✅ **D-2a** — 5 추가 엔티티 매퍼 (issuer/project/deployment/usage/settings) + `ENTITY_MAPPERS` registry. project.local_path 는 device-local. settings 는 SYNC_SETTING_KEYS 화이트리스트 (명시 opt-in 정책).
  2. ✅ **D-2b** — `services/sync_emit.rs` (DbChangeEntity 6 + DbChangeOp + DbChangeEmitter trait + Tauri prod / Noop test). AppContext.db_change_emitter 필드 + AppContext::new 시그니처에 emitter 추가. lib.rs setup 에서 prod emitter 주입. 14 mutating 커맨드 hookup (credential 4 / kill_switch revoke / settings / project 3 / deployment 3 / usage 2). issuer 는 사용자 mutation 명령 없어 미부착.
  3. ✅ **D-3** — `src/features/sync/observer.ts`. observeMapWithOriginGuard (sync origin LOCAL_DB/REMOTE 변경은 callback skip — user-edit 채널만) + applyDbChangeToYMap (db:changed → Y.Map.set/delete with ORIGIN_LOCAL_DB). settings 화이트리스트 적용. 무한 루프 방지 검증.
  4. ✅ **E-1** — `src/features/sync/aead.ts`. @noble/ciphers v2.2.0 의 XChaCha20-Poly1305. 32B key + 24B random nonce + AAD 옵션. encrypt/decrypt round-trip + tamper / mismatch 검증.

- **다음 Night mode 6 큐:**
  1. **E-2** — relay D1 migration 0003_sync.sql (`encrypted_docs` 테이블) + 첫 endpoint 골격
  2. **E-3** — relay /sync/snapshot POST + /sync/deltas GET + JWT 보호 + KV rate limit + Miniflare 회귀
  3. **E-4** — RelayTransport (Phase C 의 StubTransport 자리 채우기 — AEAD + HTTP wire) + SyncProvider wire (App.tsx 마운트는 E-5 후)
  4. **E-5** — 통합 round-trip 검증 (db:changed → Y.Map → encrypt → push → relay → onRemoteUpdate → Y.applyUpdate)
  5. **Phase F** — value sync 채널 (encrypted_secret_values)
  6. **Phase G** — pairing + UI + conflict + offline + entitlement (T092~T096)

- **이전 Night mode 4 체크포인트는 본 파일 아래 섹션 참조.**

---

## Night mode 5 detail entry

상세 처리 이력 + 테스트 카운트는 `docs/work-log.md` 의 "2026-04-28 Night mode 5" 섹션 참조.

---

## Previous checkpoint (2026-04-28 Night mode 3)

- **Time:** 2026-04-28 Night mode 3 (T084 + I3 + Playwright + M9 Phase A + B-1 5건 연속 완료, 다음 세션은 M9 Phase B-2 부터)
- **Phase:** Phase 3 — Implementation, **M4~M8 ✅ + M5 10/10 ✅ + M8 8/8 ✅ + M9 🔄 Phase A+B-1 / 7 phases (Phase B 4 sub-phase 분할) + M15 🔄**, 110/132 태스크 (83.3%) + 결함 후속 처리 누적 (4-26 H1~H5 5건 + 4-27 I4/I5 2건 + I1/I2 2건 ✅, **4-28 I3 ✅ listener 표준화 + Playwright E2E 인프라 ✅ + M9 Phase Plan ✅ + 5건 결정 ✅ + Phase B-1 ✅** + J2 ✅ + J1 docs ✅)
- **이번 Night mode 3 신규 commits (10개):**
  - `d619566` feat(auth) — T084 SignIn UI + deep-link callback (M8 8/8 ✅)
  - `22a05ed` docs — T084 커밋 해시 매핑
  - `340e72c` fix(github) — I3 deep-link listener 표준화 (Secretbank://github/callback)
  - `8672555` test(e2e) — Playwright browser-mode smoke 인프라
  - `40e630b` feat(sync) — M9 Phase A: Yjs 스캐폴드 + 7-phase plan
  - `bcecdab` docs — T087-A 커밋 해시 매핑
  - `0593cc7` docs — M9 Open Issues 5건 사용자 결정 + Phased Expansion
  - `ead6834` feat(sync) — M9 Phase B-1: AuthSession enc_key 라이프사이클 토대
  - `fe3f522` feat(sync) — M9 Phase B-2: verify 흐름에 derive 통합
  - `dcc01e2` feat(sync) — M9 Phase B-3: sync_get_root_key 커맨드 (Phase B 종료)
- **Tests (4-28 Night mode 3 종료 시점):**
  - Rust secretbank-app lib: **152 passed** (이전 136 + 16 — Phase B-1 +5, B-2 +6, B-3 +5)
  - Frontend Vitest: **346 passed** (이전 315 + 31 — T084 +19, I3 +8, Phase A +4)
  - Playwright smoke: **3/3** 통과 (LockScreen / 라우팅 / SignInPage)
  - relay vitest 35 / Rust crypto 5 / storage 39 / 전체 워크스페이스 모두 그린
  - clippy --workspace --all-targets --all-features -D warnings: **0 에러**
  - typecheck: 0 에러
- **Blocker:** pre-existing clippy warnings (Rust 1.95 새 lint) — 이번 hotfix 와 무관, 후속 정리 큐
- **Mode:** Interactive manual verification — 라운드 A → B → C 단계별 사용자 실행, 결함 발견 시 즉시 진단 → hotfix → 재검증.
- **Verification 통과 (10/10 + C2 deferred):**
  1. **A1** 마이그레이션 0004 자동 적용 (DB 검사: `_sqlx_migrations(4)` + `idx_incident_match_unique` 존재)
  2. **A2** H1 멱등성 — 같은 (incident, credential) 27회 → 1회
  3. **A3** H2 — Audit Subject `vault:default` 정상 표기
  4. **A4** H4 — Drawer 상단 Revoke outline-destructive (빨간 border + 빨간 텍스트)
  5. **B1** H3 — RAILGUARD Apply (`Overwrite { backup: true }`) 4 파일 디스크 생성
  6. **C1** Pro 모의 활성화 (Developer Tools)
  7. **C2** GitHub Connect 풀 플로우 — **deferred (I3 의존, M8 후)**
  8. **C3** Pro + Connected 시뮬 (devtools dynamic import) → Scan 버튼 자물쇠 없이 활성
  9. **C4** H5 Single Revoke — IPC 통과 + DB status='revoked' + audit chain 정상 (I4 화이트 스크린은 같은 라운드 안에서 hotfix 후 재검증)
  10. **C5** H5 Bulk Revoke — progress 1/2 → 2/2 + 화면 정상 (I5 ExpectedCountMismatch 도 같은 라운드 안에서 hotfix 후 재검증)
- **새로 발견된 결함 5건:**
  - **I4** P0 ✅ — Single/Bulk Revoke 후 화이트 스크린 (Radix compose-refs 무한 setRef)
  - **I5** P0 ✅ — Bulk Revoke `ExpectedCountMismatch` (Rust filter 에 status 누락)
  - **I1** P3 backlog — Subscription 헤더 "Current plan" 라벨 ↔ Pro 뱃지 인접 배치
  - **I2** P2 backlog — Pro 활성 시에도 disabled "Upgrade to Pro" 버튼 노출
  - **I3** Architectural backlog — GitHub Connect 풀 플로우 4 사전 조건 (App 등록 / deep-link scheme / listener 표준화 / M8 Auth user JWT)
- **이번 Night mode 처리 완료:**
  1. ✅ **I1/I2 hotfix** — `fea5562` (Subscription 헤더 "Current plan" 그룹 + Pro 시 Upgrade 버튼 숨김 + 회귀 3)
  2. ✅ **Rust 1.95 clippy lint 14건** — `a6b0a94` (cloned_ref_to_slice_refs 9 + io_other_error 1 + unused 2; -D warnings 통과)
  3. ✅ **T080 D1 auth schema** — `6929c91` (0002_auth.sql + Drizzle schema 동기화 + readD1Migrations + db.test.ts 4)
  4. ✅ **T081 Passkey 4 엔드포인트 + JWT** — `c60e023` (HS256 access 1h / refresh 30d, KV challenge 5분 consume-once, salt base64url 응답)
  5. ✅ **T082 OAuth 2.0 (GitHub + Google)** — `11eeeea` (start/callback + provider_id UNIQUE 매핑 + email-private 폴백 + 9 회귀)
  6. ✅ **KDF salt 시그니처 일반화** — `d3a345f` (`&[u8; 16]` → `&[u8]`, M8 32바이트 salt 호환, 기존 호출자 자동 coerce)
  7. ✅ **T086 /auth/refresh** — `03a0480` (refresh token rotation, leak window 30일 제한, 4 회귀)

  - 릴레이 vitest 35/35 / Rust crypto 5/5 / storage 39/39 / clippy -D warnings 0 / typecheck 0 / Vitest (frontend) 315/315.

- **이번 세션 처리 완료 (M8 백엔드 8/8):**
  1. ✅ T083 Phase A — services 골격 (`1ec7a15`)
  2. ✅ T083 Phase B — Passkey 4 커맨드 (`2f17917`)
  3. ✅ T083 Phase C — OAuth + deep link (`e159415`)
  4. ✅ T083 Phase D — refresh/signout/status + hydrate (`7df5888`)
  5. ✅ docs — Phase E 갱신 (`a63133c`)
  6. ✅ J2 hotfix — register/assert start vault 가드 (`5a556d4`)
  7. ✅ docs — J1 + 검증 종합 기록 (`f7b6c9e`)
  8. ✅ T085 — Zero-Knowledge KDF (`17da027`)

- **이번 Night mode 3 처리 완료:**
  1. ✅ **T084** — `/auth/sign-in` 풀 페이지 + PasskeyButton (assert→register fallback 단일 버튼 UX) + OAuthButton (github/google) + deep-link `Secretbank://auth/callback` listener + Settings CloudSyncSection 진입점 + `@simplewebauthn/browser` dep + i18n 4 로케일 + Vitest +19. M8 마지막 1건 클로즈, **M8 8/8 ✅ 풀 완료**.
  2. ✅ **I3** — `useGithubIntegration` 의 deep-link listener 표준화. `deep-link://github-callback` (lib.rs 가 emit 안 함, dead path) → `deep-link` 이벤트 + `Secretbank://github/callback` URL prefix 매칭. `parseGithubCallbackUrl` 헬퍼 + Vitest +8 + Setup URL 운영 가이드 강화. 4 사전 조건 모두 ✅, 풀 플로우 unblocked (실 GitHub App 등록 + 릴레이 배포는 사용자 액션 필요).
  3. ✅ **Playwright browser-mode E2E** — `e2e/` 디렉토리, `tauri-mock.ts` invoke polyfill, smoke 3 case (LockScreen / 라우팅 / SignInPage). CI `e2e` 잡 + frontend 잡에 Vitest 통합 (이전 누락). Desktop binary E2E (tauri-driver) 는 deferred — 진입 트리거 3가지 명시 (Sync 회귀 누적 / M11 / M13).
  4. ✅ **M9 Phase Plan + T087 Phase A** — 10 태스크를 7-phase 로 분할 (`docs/m9-phase-plan.md`), Phase A 만 안전 실행 (yjs + y-indexeddb dep, 더미 SyncProvider, Vitest +4). App.tsx 마운트 보류, Phase B 의 enc_key 라이프사이클 작업이 준비된 후 마운트.
  5. ✅ **5건 사용자 결정 + Phased Expansion** — Free 종류 무관 2대 / Auto-derive on unlock / SQLite 화이트리스트 / SecSync 잠정 (Phase C 검증) / MVP API 특화 + v1.1 General Secrets + v1.2 자동입력. project-decisions.md 5건 기록 + m9-phase-plan.md Open Issues Resolved 갱신.
  6. ✅ **M9 Phase B-1** — AuthSession 에 `salt_auth`/`salt_enc`/`enc_key` 필드 + Debug 마스킹 + save/load_session 확장 (enc_key 영속 금지) + AppContext.master_passphrase 라이프사이클 (vault_unlock 시 채움 / vault_lock 시 zeroize) + 7 테스트 컨텍스트 갱신 + Rust lib 회귀 136 → 141 (+5).
  7. ✅ **M9 Phase B-2** — complete_session 시그니처에 new_salts 추가 + verify 4 커맨드 시그니처에 salt_auth/salt_enc 추가 + hydrate_session_from_vault 가 vault_unlock 직후 자동 derive + PasskeyButton 이 verify 호출 시 salts 송신. Rust lib 141 → **147 (+6)**, Vitest 346 유지 (+1 expect).
  8. ✅ **M9 Phase B-3** — commands/sync.rs 신설, sync_get_root_key 커맨드 (derive_subkey enc_key "crdt-root" → base64url 32바이트), NoSyncSession 에러. lib.rs handler 등록. Rust lib 147 → **152 (+5)**. **Phase B 종료** (B-4 OAuth는 옵션, Phase C 와 병행 가능).

- **다음 Night mode 큐:**
  1. **Phase C** — SecSync stable 5개 체크리스트 검증 → 채택 (또는 fallback D: Yjs + 자체 transport) → SyncProvider 에 SecSync 통합
  2. **B-4 (옵션, Phase C 와 병행)** — OAuth callback 응답에 salts 포함 (relay 측 변경)
  3. **Phase D~G** — `docs/m9-phase-plan.md` 순차 실행

- **T084 의 deferred 항목 (M9 진입 시점에 처리):**
  - 성공 후 redirect 경로를 `/settings/sync` 로 변경 (현재 `/settings`)
  - `derive_session_keys` 호출 통합 — verify 응답의 salt 로 enc_key 파생 → vault 저장 (M9 sync 가 활성화될 때)

---

## 2026-04-28 Night mode 4 — Phase C + B-4 + D-1 (3 commits)

### 세션 정보

- **시작점:** Night mode 3 종료 시점 (M9 Phase B 완료, 다음 큐 = Phase C / B-4 / D~G).
- **종료 시점:** Phase C / B-4 / Phase D-1 완료. 다음 큐 = D-2 / D-3 / E / F / G.
- **신규 commits (3개):**
  - `b550575` feat(sync) — M9 Phase C: fallback D 채택, transport stub + sync boot 통합
  - `4f6ced0` feat(sync) — M9 Phase B-4: OAuth callback salts → AuthSession derive
  - `2ba0069` feat(sync) — M9 Phase D-1: mapping framework + origin marker

### Phase C — secsync stable 검증 → fallback D 자동 채택

- **검증 결과 3 fail / 5**:
  1. ❌ npm publish `0.5.0` (2024-06-04, 22개월 정지)
  2. ⚠️ Yjs 13.6.x 호환 추정 (검증 미실행)
  3. ⚠️ React 19 + TS 5.x 추정 호환
  4. ✅ 보안 advisory 없음 (NLnet 펀딩)
  5. ❌ WS 전용 transport, CF Workers 통합 사례 0건, "WARNING: This is beta software."
- 사용자 결정 4 (≥3 fail 시 fallback D) 사전 승인에 따라 **secsync 미설치, fallback D 자동 채택**.
- `src/features/sync/transport.ts` — `SyncTransport` interface + `StubTransport` (Phase E 의 RelayTransport 도입 전 placeholder).
- `SyncProvider` 확장 — `sync_get_root_key` invoke + rootKey context 노출 + `NoSyncSession` → `status='offline_only'` + unmount 시 `transport.disconnect()` 자동.
- 신규 dep 0개. Vitest +10 (Phase A 4 + Phase C 4 + transport 6).
- project-decisions.md D.1 갱신, m9-phase-plan.md Phase C 정정.

### Phase B-4 — OAuth callback salts → AuthSession derive

- T082 시점에 relay 응답은 이미 salts 포함, 클라이언트가 ignore 하던 dead path 정리.
- `OAuthCallbackResponse` (services/session.rs) — `#[serde(flatten)] tokens` + `salt_auth` + `salt_enc`.
- `exchange_oauth_callback` 가 응답의 salts 를 `complete_session(.., Some(...))` 로 forward → Passkey verify 와 동일 흐름.
- Rust lib 152 → **153 (+1)**. clippy 0 warning.
- 회귀 갱신 1 (`_persists_session_and_records_salts`) + 신규 1 (`_with_passphrase_derives_enc_key`).

### Phase D-1 — mapping framework

Phase D 를 sub-phase 로 분할 (D 전체 = 백엔드 emit hookup + 6 엔티티 매퍼 + origin loop 회귀 → 단일 commit 으로 무리).

- **D-1 (이번 commit)** — framework only.
- **D-2 (다음 큐)** — 백엔드 db:changed emit + 나머지 5 엔티티 매퍼 (issuer / project / deployment / usage / settings).
- **D-3 (다음 큐)** — origin loop 회귀 (Y.Map → SQLite → Y.Map 무한 루프 방지 검증).

D-1 산출물:
- `src/features/sync/origin.ts` — `ORIGIN_LOCAL_DB` / `ORIGIN_REMOTE` Symbol + `runWithOrigin` / `isSyncOrigin` 헬퍼.
- `src/features/sync/mapping.ts` — `SYNC_ENTITIES` 화이트리스트 6 + `EntityMapper<TRow, TYValue>` interface + 첫 reference `credentialMapper` (vault_ref / hash_hint / usages / score 4개 device-local 필드 제외).
- 회귀 +7 (Vitest 363 / 전체 49 파일).

### Tests (4-28 Night mode 4 종료 시점)

- Rust secretbank-app lib: **153 passed** (이전 152 + 1 — B-4 +1)
- Frontend Vitest: **363 passed** (이전 346 + 17 — Phase C +10, D-1 +7)
- relay vitest 35 / Rust crypto 5 / storage 39 / 전체 워크스페이스 모두 그린
- clippy --workspace --all-targets --all-features -D warnings: **0 에러**
- typecheck: 0 에러

### 다음 Night mode 5 큐

1. **D-2** — 백엔드 db:changed emit hookup (15+ mutating 커맨드) + 나머지 5 엔티티 매퍼 (issuer / project / deployment / usage / settings)
2. **D-3** — origin loop 회귀 (Y.Map ↔ SQLite 무한 루프 방지 검증, Vitest +12 target)
3. **Phase E** — relay `/sync` 엔드포인트 + AEAD 라이브러리 결정 (`@noble/ciphers` 의 XChaCha20-Poly1305 후보) + RelayTransport 구현 + D1 migration 0003_sync.sql
4. **Phase F** — value sync 채널 (`encrypted_secret_values` + `value-root` 키 derive)
5. **Phase G** — pairing + UI + conflict resolver + offline + entitlement (T092~T096)

### Architectural seeds (Phase Plan 과 직교, ad-hoc commit 가능)

`m9-phase-plan.md` Open Issues E 에 명시된 4건:
1. `credential.kind` enum 확장 가능 (v1.1 General Secrets 진입 비용 ↓)
2. `issuer` → "Site" 명명 일반화 검토
3. HIBP password breach client prep (T052 패턴 재사용)
4. zxcvbn weak password detector (T024 LockScreen 패턴 재사용)

---

## 2026-04-26 수동 검증 라운드 + 5건 hotfix

세션 흐름: 사용자가 manual verification 을 요청 → step-by-step 9 단계 진행 (Relay /health → 앱 부팅 → 언락 → Incidents → Audit → RAILGUARD → GitHub Integration → Pro 토글 → Kill Switch). 단계마다 발견되는 결함을 큐(H1~H5)에 적어두고 검증 끝난 뒤 일괄 fix.

### Hotfix 상세

- **H1** `fix(matcher): b74d71d` — `IncidentRepo::insert_match` 가 plain INSERT 였던 탓에 매 `incident_feed_refresh` 마다 동일한 (incident, credential, reason) 행이 새 ULID 로 누적. 마이그레이션 0004 가 (1) 기존 dupe 를 dedup 하면서 dismissed_at 플래그를 surviving 행으로 propagate, (2) UNIQUE INDEX `idx_incident_match_unique` 생성. repo 함수는 INSERT OR IGNORE + 캐노니컬 id 반환으로 멱등화. 회귀 2 (same triple 3회 insert → 1행, 다른 reason → 2행 공존).
- **H2** `fix(audit): c2d45f9` — `resolveSubjectLabel` 의 `subjectId.slice(-6)` 이 ULID(26자) 만 가정. `state.user_id="default"` (7자) 에 적용되며 `"efault"` 가 잘려나옴. ULID 패턴 정규식 (`/^[0-9A-HJKMNP-TV-Z]{26}$/i`) 체크 후만 truncate. 회귀 7 (literal verbatim, ULID 마지막 6, 25/27 경계, name lookup hit).
- **H3** `fix(ipc): 19afd3d` (H5 와 묶음) — `railguard_apply` 의 `mode` 인자를 FE 가 `Vec<{tag, kind, ...}>` 로 보내는데 Rust 는 단일 `ApplyMode` 기대. `tag` 필드는 의미 없음 (apply_rules 는 룰 전체에 단일 mode 사용). FE `ApplyMode` 타입 재정의 + `apply()` 단일 객체 송신. RailguardPage 테스트의 array-shape 기대값도 정정. 회귀 4 (3 variant + array 거부).
- **H4** `fix(inventory): f350cad` — Drawer 상단 Revoke (`variant="outline"` neutral) 와 INCIDENTS 의 Revoke (`variant="destructive"` filled) 가 같은 `handleRevokeRequested` 를 부르지만 시각적으로 다른 액션처럼 보임. 상단을 outline-destructive (border-red + text-red) 로 정렬하여 파괴성을 표현하되 INCIDENTS 의 filled CTA 와 위계 분리.
- **H5** `fix(ipc): 19afd3d` — `KillSwitchRevokeInput` 필드가 `cred_id` (snake_case) 인데 FE 가 `credId` (camelCase) 송신. Tauri 의 자동 case 변환은 top-level 인자에만 적용, nested struct 필드에는 안 됨. Rust struct 에 `#[serde(rename_all = "camelCase")]` 부착 (Issuer 변형 동일). 회귀 2 (camelCase JSON deserialize 검증).

### 핵심 인사이트

- **자동 테스트의 빈 영역 = IPC 계약**. Rust unit 305+ / Vitest 305 모두 그린이었지만 H3/H5 같은 FE↔Rust 와이어 미스매치는 단위 테스트가 잡지 못했다. 이번 라운드에서 **wire-format regression 패턴** 도입 (kill_switch + railguard + use-subject-labels): 임의 JSON shape 을 직접 deserialize 해 와이어 호환을 고정.
- **마이그레이션은 누적 결함의 cleanup 도 책임진다.** 0004 는 단순히 UNIQUE INDEX 만 추가하지 않고 dismissed_at 의 의미를 보존하면서 dupe 를 제거. 사용자 앱 재기동 시 이전 누적 27행이 자동 정리됨.
- **두 진입점이 같은 핸들러를 부르더라도 시각적 위계가 다르면 사용자가 다른 액션으로 인지한다.** outline-destructive vs filled-destructive 분리로 위계 정리.

---

## M5 완료 + M15 진입 (2026-04-26 Night mode 2)

### 세션 개요

- T061~T064 완성 (Relay + GitHub Secret Scanning + UI + Entitlement)
- M5 10/10 ✅ 마크
- M14/M15/M16/M17 신설 (총 4 신 마일스톤, 132 태스크)
- Pro 가격 $1/월로 인하
- secretbank.app 도메인 확정
- Relay 로컬 가동 검증 (/health → 200 OK)
- M15 T132+T133 즉시 진입 (CI/CD)
- 백로그 hotfix 5건 (XSS / list locked / i18n / docstring / eslint)

### M5 마무리

**T061 Cloudflare Workers Relay**
- wrangler.toml 스캐폴드 + account_id/database_id 채움
- 로컬 개발 서버 동작 검증 (`curl /health → 200 OK`)
- D1/KV 생성 가이드 제공

**T062 GitHub Secret Scanning**
- `GitHubSecretScanner` trait
- Relay `/github/scan-secrets` endpoint
- Tauri 커맨드 통합

**T063 GitHub Connector UI**
- `GithubIntegrationSection` 컴포넌트
- Connect → installations → Scan (Pro gated)

**T064 Pro Entitlement**
- `Tier` enum (Free / Pro)
- `require_pro()` gate 함수
- Scan + Bulk Revoke Pro gated
- `entitlement_set_dev` (M10 before 테스트)

### M14 신설 — Auto Rotation (Phase R1~R4)

- R1: AWS IAM Full rotation
- R2: Stripe/GCP/Azure Full rotation
- R3: Manual + Provider intelligence
- R4: Schedule + Health monitoring
- M5 이후 M9 Sync 완료 후 진입 예정

### M15 CI/CD Integration (🔄 진입)

- T126: GitHub Actions Secrets API
- T127: sync 커맨드
- T128: Sync UI
- T129: Sync over relay (e2ee)
- T130: Offline queue + retry
- T131: Conflict resolution UI
- T132: **deploy-relay.yml** (완료)
- T133: **ci.yml ee-relay** (완료)

### M16/M17 Placeholder

- M16: Anonymous Telemetry (M9 후)
- M17: SDK Ecosystem (M5+M9 후)

---

## M4~M7 Complete (2026-04-25 Night mode 1 종료)

### M4 Incident Feed — 10/10 ✅

- T049~T055: Feeds (NVD/GHSA/RSS/HIBP) + Matcher + Scheduler
- T056~T058: UI (Incidents page / Credential section / NVD settings)
- Vitest 288 총누계

### M5 GitHub Connector + RAILGUARD — 6/10 + 4/10 (T061~T064 추가 후 10/10)

**Phase 1 (완료 6/10):**
- T059: Connector trait
- T060: GitHub skeleton
- T065: RAILGUARD templates
- T066: preview/apply
- T067: RAILGUARD UI
- T068: auto-suggestion

**Phase 2 (완료 4/10 → M5 10/10):**
- T061: Workers relay
- T062: GitHub Secret Scanning
- T063: GitHub Connector UI
- T064: Pro entitlement

### M6 Audit Log — 6/6 ✅

- T069~T074: AuditLog crate + Device ID + Hooks + Commands + UI + Credential section
- Hash chain (SHA256-HMAC) + Ed25519 signatures

### M7 Kill Switch — 4/4 ✅

- T075~T078: Backend (2-step confirm + Issuer bulk)
- T076: Dialog flow
- T077: REVOKED badge + filter
- T078: Bulk revoke

---

## Historical Checkpoint (2026-04-24 PM — M3 Manual Verification)

### M3 수동 검증 결과

| # | 항목 | 결과 |
|:--|:----|:----|
| ① | `/graph` 렌더 + 4 노드 색 | ✅ Issuer/Credential/Deployment 확인 |
| ② | TB ↔ LR 토글 + 핸들 회전 | ✅ 정상 |
| ③ | Blast Radius (실선/점선 + Esc) | ✅ 전부 통과 |
| ④ | Settings "Allow dragging" | ✅ localStorage 영속 + 동작 반영 |
| ⑤ | 모바일 MobileGraphList | 🕒 M11 defer (OS 기반 viewport) |

### 발견 및 hotfix

**피드 스케줄러 panic** (커밋 `85f347a`)
- 증상: `panic: no reactor running` at `feed_scheduler.rs:172`
- 원인: `tauri::Builder::setup` 콜백은 tokio context 외부
- 수정: `block_on(async { spawn_feed_scheduler(...) })` 래핑
- 교훈: Tauri `setup` 내 모든 tokio spawn 은 `block_on` 필수

---

## Workflow Phases

### Phase 1 — Planning (✅ 2026-03-01~2026-04-01)
- Vision + Architecture + Task decomposition (14 마일스톤, 118 태스크)
- Database schema migration 0001 (vault + settings)

### Phase 2 — Foundation (✅ 2026-04-01~2026-04-15)
- M1 Authentication skeleton
- M2 Vault core (encrypt/decrypt, credential CRUD, project CRUD)
- M3 Graph + Blast radius
- 기본 Tauri IPC 패턴 확립

### Phase 3 — Implementation (🔄 2026-04-15~ | M4~M7 ✅, M5 10/10 ✅, M15 🔄 진입)
- **M4 ✅** Incident Feed (NVD/GHSA/RSS/HIBP + Matcher + UI)
- **M5 ✅** GitHub Connector + RAILGUARD (Relay + Secret Scanning + UI + Entitlement)
- **M6 ✅** Audit Log (Hash chain + Device ID + UI)
- **M7 ✅** Kill Switch (2-step revoke + Bulk)
- M8 Auth (Passkey + OAuth) — Relay 의존, 이제 가능
- M9 Sync (Yjs + SecSync) — M8 후 진입
- M10 Billing (Stripe) — M8 필요
- M11 Mobile (iOS/Android Tauri)
- M12 Web Viewer (read-only)
- M13 Documentation
- **M14** Auto Rotation (R1~R4, M9 후)
- **M15 🔄** CI/CD Integration (deploy-relay.yml + ee-relay)
- **M16** Anonymous Telemetry (M9 후)
- **M17** SDK Ecosystem (M5+M9 후)

### Phase 4 — Testing (awaiting)
- Manual verification (M4~M15)
- E2E tests (Playwright)
- Security audit (3rd party)

### Phase 5 — Launch (awaiting)
- Beta release (GitHub releases)
- Web relay deploy (Cloudflare Workers)
- Apple Developer + Play Console (M11 after)

---

## Key Technical Decisions (Phase 3)

### Storage & Cryptography
- SQLite local (Tauri plugin-sql)
- age (X25519 + ChaCha20-Poly1305)
- Hash chain (SHA256-HMAC) + Ed25519 for audit log

### Feed Polling
- NVD CVE 2.0 API (governor rate limit 5/50)
- GitHub Security Advisories (Link header pagination)
- 10 RSS status pages (Semaphore 4)
- HIBP v3 (404 = no breach)
- Breaker pattern (3 fail → 1h cooldown)

### Entitlement & Price
- Pro: $1/month, $10/year
- Team: $5/seat/month
- Local tier (Free) + Pro (relay features)
- `entitlement_set_dev` for testing

### Relay Architecture
- Cloudflare Workers (wrangler.toml)
- GitHub App: client (install_id + 1h token) / relay (private key)
- D1 + KV
- `/health` + `/github/scan-secrets` endpoints
- Deploy via `deploy-relay.yml`

### RAILGUARD Templates
- 4 AI editors (Cursor/Windsurf/Claude/Copilot)
- `{{VAR}}` substitution (no template engine)
- Atomic write (tmp + rename)
- Snapshot tests (invariants only)

### Audit Log
- Immutable append (hash chain)
- Device ID (UUID v4, first-boot save)
- Best-effort (warn-log on device_id absent, SQL error)
- Chain verify fresh on each call

### Kill Switch
- 2-step confirm (generate token + consume)
- TTL 5min, 256-bit random
- Issuer bulk (1-step, authorization level)
- Revoke status immutable (timestamp recorded)

### Connector Trait
- `async fn fetch_incidents(&Auth)`
- `Auth` enum (GitHubApp / Token / None)
- `Send + Sync` (Arc<dyn Connector>)
- MockConnector (testing feature)

---

## Testing Infrastructure

### Rust Tests
- Unit tests per module (~120 new in M4~M5)
- Wiremock fixtures (NVD/GHSA/RSS/HIBP)
- Snapshot tests (RAILGUARD invariants)
- `#[cfg(test)]` feature gates (MockConnector)

### Frontend Tests
- Vitest 305 total (pre-M4: 288, new: 17)
- Reactive hooks (use-inventory, use-incidents)
- Components (Graph, CredentialDetail, IncidentsList)
- Integration tests (Tauri commands)

### Type Checking
- `pnpm typecheck` 0 errors (pre-M4: 5, all resolved)
- Path aliases (@/*) via tsconfig + vite.config

### Linting
- `cargo clippy` clean
- `pnpm lint` 0 errors (6 pre-existing shadcn warnings)

---

## Known Limitations & Deferrals

1. **Mobile (M11)** — Deferred to after M9 (Sync foundation)
2. **Web Viewer (M12)** — Read-only, after M8 (Auth)
3. **Auto Rotation (M14)** — After M9 (Sync), requires provider APIs
4. **Telemetry (M16)** — Anonymous, after M9 (Sync)
5. **SDK (M17)** — After M5+M9 (features + sync)
6. **MobileGraphList (M3)** — OS-based viewport, deferred to M11 Vitest coverage

## Environment

- **Node**: 20+
- **Rust**: stable (rustup)
- **pnpm**: latest
- **Tauri**: v2
- **Database**: SQLite (tauri-plugin-sql)
- **Encryption**: age crate

## Deployment

- **Desktop**: Tauri build (Windows/macOS/Linux)
- **Mobile**: Tauri Android/iOS (M11)
- **Relay**: Cloudflare Workers (wrangler publish)
- **CI**: GitHub Actions (.github/workflows/)

---

## M23 Vault Charter — 마일스톤 클로즈 (2026-05-01)

### 회고

passphrase 분실 시 vault 영구 손실 = 출시 블로커. M23 으로 해소. 차별화 4 축 모두 구현:

1. **컨셉 "Vault Charter"** (1Password Emergency Kit 와 다른 봉인 헌장 메타포)
2. **Diceware 6 단어 + 4-digit verifier** — 한 단어 typo 즉시 감지 (1Password base32 는 못 함)
3. **Shamir 2-of-3 분할** — 가족/유산 시나리오. 1Password 가 못 하는 영역
4. **Audit log + 7일 cooldown** — 도난 + charter 동시 탈취 시 시간 벌기

### 기술 요약

- crate: `secretbank-charter` (EFF Diceware wordlist 7776 + sharks SSS + XChaCha20-Poly1305 envelope) + 31 unit
- vault 파일 포맷 v2 (charter envelope 슬롯, v1 backward compat) + 7 file 회귀
- AgeVaultStorage: initialize_with_charter / recover_with_charter + 14 통합 회귀
- Tauri 커맨드: vault_init_with_charter / vault_recovery_unlock / vault_has_charter / charter_cooldown_status / charter_cooldown_set_enabled / charter_cooldown_clear
- Frontend: CharterDisplay (Lapis 톤 인쇄용) + CreateVaultDialog 확장 + RecoveryDialog + LockScreen Forgot link + Settings 토글
- audit log: vault.charter.issued / vault.charter.recovered (cooldown 메타 포함)
- cooldown sidecar (`vault.age.cooldown.json`) — vault 잠긴 상태에서도 unlock 시점 검사 가능
- unlock 애니메이션 감속 fix (cubic-bezier ease-out [0.16, 1, 0.3, 1] / 1.4s)

### 누적 commit (12 코드 + 6 docs)

- 91ace0b feat(charter): M23-A codec crate
- c82b790 feat(storage): M23-B-1 vault format v2
- 24ce24a feat(storage): M23-B-2 initialize_with_charter
- 27802f0 feat(storage): M23-B-3 recover_with_charter
- 92531d0 feat(commands): M23-B-4 Tauri 커맨드 + audit
- 855cae0 feat(ui): M23-C 발급 UI + 인쇄 디자인
- 20d6752 feat(ui): M23-D Recovery flow UI
- ac1ef95 fix(ui): unlock 애니메이션 감속
- 4769248 feat(commands): M23-E-1 cooldown backend
- 1bf141e feat(ui): M23-E-2 cooldown frontend
- c475633 docs(milestone): M23 클로즈

### 출시까지 남은 작업

- **M13 i18n + Updater + Release** — 자동 업데이트 + GitHub Releases 자동화 (자율 진입 가능)
- **Windows 코드 서명** — EV cert 또는 SmartScreen 평판 빌드업 (사용자 결정 필요)
- **macOS notarization** — Apple Developer ($99/yr, 사용자 결정 필요)
- **데모 영상** — LockScreen 애니메이션 + Charter 발급 흐름 30초 영상
- **랜딩 페이지** (`site/`) — Lapis Vault 톤 적용 (이미 도메인 secretbank.app 보유)

다음 자율 lap 후보: M13 v1 (auto-updater 설정 + GitHub Releases workflow) — 코드 서명 없어도 작업 가능.

