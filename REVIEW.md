# 리뷰 기준 (REVIEW.md)

pr-review 판정 절차 0번에서 diff보다 먼저 읽는 판정 기준. 근거는 이 저장소의 실제 리뷰 이력(Copilot #1·#2, CodeRabbit #2, codex #1·#2·#3 — 2026년 PR #1~#3)에서 반복된 것만 담는다.

## 1. 지적할 것 — 실제로 Critical·P1으로 반복 지적된 종류

1. **클라이언트 번들에 시크릿 인라인** — `vite define`으로 API 키를 번들에 박는 패턴이 PR #1·#2에서 Critical로 반복 지적됨. 시크릿 관련 변경은 키 제한·프록시 구조 여부를 반드시 확인.
2. **세션·리소스 해제 누수** — `stopSession`이 AudioPlayer/AudioContext를 정리하지 않고, 재연결이 기존 세션을 정리 없이 다시 시작(Copilot·CodeRabbit Critical/Major 반복). 시작/중지/재연결 3경로를 세트로 검사.
3. **문서·의존성·lockfile 정합** — 문서가 없는 npm 스크립트를 안내(`type-check`·`test:e2e` 등, Copilot #2), import하는 패키지가 package.json에 없음(`framer-motion`), lockfile의 필수 peer 누락(codex P1 PR #3 — 재생성 후 기본 `npm ci`로 검증이 기준).
4. **PII 마스킹 순서·엣지** — 넓은 패턴(전화번호)이 좁은 패턴(주민번호)을 먼저 잡아 뒷 4자리 노출 가능(Copilot #2), 짧은 로컬파트 이메일 전체 노출(CodeRabbit). 패턴 우선순위와 경계 케이스를 봄.

## 2. 넘어갈 것 — 사소한 것, 구조상 어쩔 수 없는 것

- UI 상태 세부(stale closure 중 화면 표시만 관련된 것)
- 주석 mojibake 등 인코딩 노이즈(별도 일괄 정리 후보)
- Web Audio·SpeechRecognition의 플랫폼별 미지원 분기 세부(동작 보고가 있으면 통과)

## 3. 사소한 지적 상한

라운드당 **3개**. 넘는 것은 비고로 한 줄.

## 4. 제외 경로

- `package-lock.json`(라인 단위 리뷰 대신 기본 `npm ci` 성공 여부로 판정), `dist/`, `node_modules/`, `*.log`
- 단, 위 경로라도 시크릿·취약 버전 고정은 보안 4항목으로 계속 검사.

## 5. 근거 제시 방식

- `파일:라인` + 조건(브라우저·모달리티·네트워크 상태) + 재현 명령(`npm run build`, `npm run lint` 등).
- 빌드·타입·테스트 실패는 베이스 커밋 대조로 회귀 여부를 먼저 구분한다(이 저장소는 베이스 자체가 깨져 있었던 이력 있음 — firebase-applet-config.json 미커밋, 테스트 파일 0).
