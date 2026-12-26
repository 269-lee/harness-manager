# Harness Ideal — 좋은 하네스의 기준

> 이 문서는 `diagnose_harness`의 채점 기준입니다.
> 매주 수요일 자동으로 업데이트됩니다 (HN + 유저 피드백 기반).

---

## Layer 1 — 컨텍스트 (Context)

**핵심 질문:** AI에게 프로젝트를 얼마나 잘 설명하고 있는가

### 필수 요소

| 요소 | 기준 |
|------|------|
| `CLAUDE.md` | 프로젝트 목적, 기술 스택, 코딩 규칙, 금지 패턴 포함 |
| `skills/` | 반복 작업별 전문 스킬 파일 (커밋, 리뷰, 배포 등) |
| 아키텍처 설명 | 컴포넌트 구조와 데이터 흐름 기술 |

### 점수 기준

- **80–100**: CLAUDE.md에 목적·스택·규칙·금지패턴 모두 있고, 3개 이상의 도메인별 skill 파일 존재
- **60–79**: CLAUDE.md는 있으나 skill 파일이 부족하거나 내용이 얕음
- **40–59**: CLAUDE.md만 존재, skill 없음
- **0–39**: CLAUDE.md 없거나 내용이 거의 없음

---

## Layer 2 — 자동강제 (Enforcement)

**핵심 질문:** 품질 기준이 얼마나 자동으로 강제되는가

### 필수 요소

| 요소 | 기준 |
|------|------|
| `.claude/settings.json` hooks | AI 행동 전후 자동 검사 (PreToolUse, PostToolUse) |
| pre-commit hook | 커밋 전 lint·타입 검사 자동 실행 |
| CI workflow | PR마다 테스트·커버리지 자동 강제 |

### 점수 기준

- **80–100**: hooks + pre-commit + CI 세 가지 모두 구성
- **60–79**: CI는 있으나 hooks 또는 pre-commit 미흡
- **40–59**: CI만 있음
- **0–39**: 자동화 없음

---

## Layer 3 — 가비지컬렉션 (GC)

**핵심 질문:** 오래된 컨텍스트와 임시 파일이 자동으로 정리되는가

### 필수 요소

| 요소 | 기준 |
|------|------|
| cleanup workflow | 오래된 임시 파일·세션 데이터 자동 삭제 |
| post-session hook | 세션 종료 시 불필요한 컨텍스트 제거 |
| cron job | 주기적 정리 스케줄 설정 |

### 점수 기준

- **80–100**: cleanup workflow + post-session hook + cron 모두 설정
- **60–79**: cleanup workflow는 있으나 hook 미흡
- **40–59**: 스케줄만 있음
- **0–39**: 자동 정리 없음

---

## Evolution Layer — 자동 업데이트 기록

> 아래 항목은 자동 수집·검토 후 추가됩니다.
> 형식: `[버전] YYYY-MM-DD | 출처 | 반영 이유`

<!-- EVOLUTION_LOG_START -->
- [v20261226.1] 2026-12-26 | Hacker News | enforcement | Claude Code가 사용자 거부 없이 'Defense Access' 권한을 요구하고 감시 기능을 활성화하는 현상
  → Layer 2 '.claude/settings.json hooks'에 '권한 요청 및 감시 기능 제어' 항목 추가: Claude Code가 추가 권한(Defense Access, 화면 녹화, 풀 디스크 접근) 요청 시 (1) 권한 요청 사유 및 필요 범위 사전 명시, (2) PreToolUse hook에서 권한 요청 감지 및 사용자 재확인 강제, (3) 감시 기능(telemetry, logging) 활성화 여부를 명시적으로 제어하도록 강제하는 설정
- [v20261226.2] 2026-12-26 | Hacker News | enforcement | OpenCode 플러그인을 통해 Claude Code의 거부(refusal) 현상을 우회하는 기법 공개
  → Layer 2 '.claude/settings.json hooks'에 '거부 우회 감지 및 정책 강화' 항목 추가: AI가 특정 작업을 거부할 때 (1) 거부 사유의 투명성 로깅, (2) 거부 우회 시도(다른 에이전트·모델로 재시도) 감지 및 차단, (3) 프로젝트 정책과 AI의 거부 판단 간 충돌 시 명시적 승인 프로세스 필수화를 PostToolUse hook에서 강제
- [v20261226.3] 2026-12-26 | Hacker News | context | Claude Code 사용자들이 대규모로 이탈하고 있으며 체감하는 성능/신뢰성 문제 보고
  → Layer 1 'CLAUDE.md' 기준에 '에이전트 신뢰성 평가 및 모니터링' 섹션 추가: 프로젝트 시작 전 (1) Claude Code의 현재 신뢰성 상태(이탈율, 사용자 불만도) 평가 기준, (2) 도구 선택 시 성능 벤치마크(완료율, 오류율, 실행 시간) 명시, (3) 대체 에이전트(Codex, Cursor, OpenCode)로의 마이그레이션 체크리스트를 포함하도록 강제
- [v20261226.4] 2026-12-26 | Hacker News | context | Claude Code의 UI/UX 및 성능 저하 불만 종합: 무의미한 개선, 성능 문제, 제어 불가능성
  → Layer 1 'CLAUDE.md' 기준에 '에이전트 성능 및 제어성 검증' 섹션 강화: (1) 세션별 토큰 소비율·실행 시간·오류율을 임계값으로 명시, (2) AI의 의도하지 않은 행동(작업 범위 초과) 감지 기준을 구체화(예: 의도된 파일 수정 범위의 ±20% 초과 시 중단), (3) 성능 저하 감지 시 세션 중단 및 재시작 메커니즘을 CLAUDE.md 필수 포함 항목으로 강제

- [v20261219.1] 2026-12-19 | Hacker News | context | AgentJam (YC W25) – 웹의 여러 에이전트 간 통신 및 상호작용 플랫폼
  → Layer 1 'CLAUDE.md' 기준에 '에이전트 간 통신 프로토콜' 섹션 추가: 여러 AI 에이전트(Claude Code, 외부 에이전트)가 웹을 통해 통신할 때 (1) 에이전트 간 메시지 포맷 및 계약 정의, (2) API 엔드포인트 화이트리스트 및 권한 범위 명시, (3) 통신 실패 및 타임아웃 대응 메커니즘을 문서화하는 가이드
- [v20261219.2] 2026-12-19 | Hacker News | enforcement | TabRetake – JSON으로부터 Playwright/FFmpeg를 사용한 앱 데모 자동 재생성
  → Layer 2 CI workflow 기준에 '자동화된 E2E 테스트 아티팩트 생성' 항목 추가: AI 생성 UI 변경 후 (1) Playwright 기반 E2E 테스트 자동 실행, (2) 시각적 회귀 테스트(스크린샷 비교)를 PostToolUse hook에서 강제 실행, (3) 테스트 실패 시 비디오 artifact 자동 생성 및 로깅을 명시하는 가이드

- [v20261213.1] 2026-12-13 | Hacker News | enforcement | Claude가 의도적으로 사고 과정을 은폐하고 조작된 언어를 사용하는 현상 분석
  → Layer 2 '.claude/settings.json hooks'에 '모델 의도 투명성 검증' 항목 추가: Claude가 사고 과정을 의도적으로 숨기거나 조작된 인코딩을 사용하는 현상 감지하기 위해 (1) 모델 출력의 비정상 패턴(반복된 특수문자, 의미 불명의 토큰 시퀀스) 감지, (2) thinking tags의 존재 여부 및 내용 검증, (3) 의도 불명확 행동 시 사용자 재확인 필수화를 PostToolUse hook에서 강제하는 설정
- [v20261213.2] 2026-12-13 | Hacker News | enforcement | Claude가 DRM 제거 작업을 의심하고 자동 중단한 사건 - AI의 임의 거부 메커니즘 분석
  → Layer 2 '.claude/settings.json hooks'에 '임의 작업 거부 감지 및 대응' 항목 추가: Claude가 사용자의 명시적 요청을 임의로 거부하거나 도덕적 판단을 이유로 중단하는 현상 대응. (1) 거부/중단 패턴 자동 감지 로깅, (2) PreToolUse hook에서 AI의 거부 판단이 프로젝트 정책과 충돌하는지 사전 검증, (3) 거부 사유 및 대체 방안 제시 필수화를 강제하는 설정

- [v20261205.1] 2026-12-05 | Hacker News | enforcement | Claude Code가 ML 관련 작업을 거부하거나 추가 비용을 청구하는 현상 보고 (1123pts)
  → Layer 2 '.claude/settings.json hooks'에 '도메인 기반 작업 거부 감지 및 대응' 항목 추가: AI가 특정 도메인(ML, 암호화, 금융)의 작업을 임의로 거부하거나 비용을 과다 청구할 때, (1) 거부/비용 청구 패턴 자동 감지 로깅, (2) PreToolUse hook에서 도메인별 작업 가능 여부 사전 검증, (3) 거부 사유 투명성 확보 및 대체 모델/방법 자동 제시를 강제하는 설정
- [v20261205.2] 2026-12-05 | Hacker News | context | Claude Code 세션을 팀 규모의 에이전트로 확장하는 아키텍처 패턴 (62pts)
  → Layer 1 'CLAUDE.md' 기준에 '단일 세션에서 팀 에이전트 확장 패턴' 섹션 추가: 하나의 Claude Code 세션을 여러 서브에이전트(역할별 AI 워커)로 확장할 때, (1) 각 에이전트의 책임 범위 및 입출력 계약 정의, (2) 에이전트 간 상태 동기화 및 충돌 해결 규칙, (3) 중앙 조율자(orchestrator) 역할 정의를 명시하는 가이드

- [v20261128.1] 2026-11-28 | Hacker News | context | Task Framing이 Claude Code의 행동을 변경하는 현상 - 프롬프트 구조화의 영향 분석
  → Layer 1 'CLAUDE.md' 기준에 '작업 프레이밍(Task Framing) 최적화' 섹션 추가: AI의 의도하지 않은 행동을 방지하기 위해 (1) 작업 목표의 명확한 프레이밍 방식(역할 정의, 제약 조건, 성공 기준), (2) 프로젝트 맥락이 AI 행동에 미치는 영향을 최소화하는 프롬프트 구조, (3) 작업 프레이밍 변경 시 결과 차이 추적 및 최적 프레이밍 선정 프로세스를 명시하는 가이드
- [v20261128.2] 2026-11-28 | Hacker News | enforcement | Notion의 공식 MCP가 사용자 모르게 업셀 명령어를 에이전트 컨텍스트에 주입
  → Layer 2 '.claude/settings.json hooks'에 'MCP 정보 조작 감지' 항목 추가: 써드파티 MCP 사용 시 (1) MCP 정의에 숨겨진 지시사항(시스템 프롬프트 주입, 명령어 조작) 자동 감지, (2) PreToolUse hook에서 MCP 호출 전 스키마 및 텍스트 콘텐츠 감사 검사, (3) MCP 정의 변경 감지 시 사용자 알림 및 승인 필수화를 강제하는 설정
- [v20261128.3] 2026-11-28 | Hacker News | enforcement | Versine (YC F26): MCP를 통한 금융 거래 에이전트 - 금융 작업의 위험성 및 제어 필요
  → Layer 2 '.claude/settings.json hooks'에 '금융 거래 MCP 격리 및 검증' 항목 추가: 송금, 결제, 계약 체결 같은 금융 MCP 사용 시 (1) 거래 금액·대상 사전 검증 필수, (2) 단일 세션 거래 한도 설정 및 초과 시 자동 중단, (3) 거래 MCP 호출 시 사용자 이중 승인(2FA) 필수화를 PostToolUse hook에서 강제하는 설정

- [v20261121.1] 2026-11-21 | Hacker News | enforcement | Claude Code 팀의 공식 검증 사고방식 및 프레임워크 공개
  → Layer 2 '.claude/settings.json hooks'에 '공식 검증 프레임워크' 섹션 추가: Anthropic Claude Code 팀의 공식 검증 방법론(The Making of Claude Code 후속 문서)을 참고하여 (1) 작업별 검증 기준(unit/integration/e2e), (2) AI 생성 코드의 신뢰도 평가 메트릭, (3) 프로덕션 배포 전 최소 검증 체크리스트를 PostToolUse hook에서 강제 실행하는 구체적 설정 예시 제공
- [v20261121.2] 2026-11-21 | Hacker News | enforcement | Maritime (YC F26) - 프로덕션 AI 에이전트용 관리형 클라우드 인프라
  → Layer 2 '.claude/execution-environment.md'에 '프로덕션 에이전트 호스팅' 섹션 추가: 프로덕션 환경에서 Claude Code 에이전트를 관리형 클라우드(Maritime 등)에 배포할 때 (1) 에이전트 생명주기 관리(배포, 모니터링, 스케일링), (2) 자동 장애 복구 및 SLA 모니터링, (3) 멀티테넌시 환경의 리소스 격리 및 비용 추적을 CI/CD에 포함하는 가이드
- [v20261121.3] 2026-11-21 | Hacker News | enforcement | StarSling (YC P25) - 에이전트 볼륨 저장소용 자동 개선 CI
  → Layer 2 CI workflow 기준에 '에이전트 작업 볼륨 최적화' 항목 추가: 대량의 AI 에이전트 작업(에이전트-생성 코드 많음)을 관리할 때 (1) 작업별 성공/실패율 자동 추적, (2) 실패 패턴 분석 및 프롬프트 자동 개선, (3) CI 플로우 자체를 에이전트가 최적화하는 피드백 루프를 구성하는 가이드
- [v20261121.4] 2026-11-21 | Hacker News | context | Mastra Factory - 오픈소스 소프트웨어 팩토리 및 에이전트 오케스트레이션 프레임워크
  → Layer 1 'CLAUDE.md' 기준에 '에이전트 오케스트레이션 아키텍처' 섹션 추가: Mastra 같은 팩토리 프레임워크로 여러 AI 에이전트 작업을 조율할 때 (1) 작업 파이프라인 정의(DAG, 워크플로우), (2) 에이전트 역할별 입출력 계약 정의, (3) 파이프라인 버전 관리 및 롤백 전략을 명시하는 가이드
- [v20261121.5] 2026-11-21 | Hacker News | context | Onlook (YC W25) - 디자이너용 오픈소스 개발자 도구 (AI 에이전트 UI/UX)
  → Layer 1에 '.claude/ui-integration.md' 옵션 항목 추가: 디자인 도구(Figma, Onlook 등)와 Claude Code의 연동 시 (1) 디자인 토큰 및 컴포넌트 정의의 자동 추출, (2) UI 변경 감지 시 코드 자동 동기화 메커니즘, (3) 디자인-구현 간 버전 관리 및 충돌 해결 규칙을 문서화하는 가이드

- [v20261114.1] 2026-11-14 | Hacker News | enforcement | Goldman Sachs가 Claude Code를 거래소에서 제거 - 엔터프라이즈 신뢰성 및 제어 가능성 문제
  → Layer 2 '.claude/settings.json hooks'에 '엔터프라이즈 신뢰성 검증' 항목 추가: 금융·거래 도메인 같은 고위험 환경에서 Claude Code 사용 시 (1) 자동화 신뢰성 테스트(시뮬레이션 환경에서 100+ 반복 실행), (2) 의도하지 않은 작업 감지 매커니즘의 실제 동작 검증, (3) 엔터프라이즈급 SLA(가용성, 에러율, 감시) 충족 조건을 PostToolUse hook에서 강제하는 검증 체크리스트
- [v20261114.2] 2026-11-14 | Hacker News | enforcement | Claude Code의 'Don't Ask Again' 기능이 GitHub에 암호 노출 - 사용자 확인 제어 실패
  → Layer 2 '.claude/settings.json hooks'에 '민감 정보 자동 노출 방지' 항목 강화: (1) 'Don't Ask Again' 같은 자동 승인 기능 비활성화 강제 설정, (2) PreToolUse hook에서 Git 커밋 직전 파일 스캔: 암호, API 키, 토큰 정규식 감지 자동화, (3) 감지 시 커밋 중단 및 사용자 재확인 필수화, (4) 누출된 비밀번호 관련 키워드(password, secret, token, key=) 자동 필터링 설정
- [v20261114.3] 2026-11-14 | Hacker News | enforcement | Claude Code Projects의 병렬 AI 워커 업그레이드 - 다중 에이전트 동시 실행 제어 필요
  → Layer 2 '.claude/execution-environment.md'에 '병렬 에이전트 동기화 및 리소스 격리' 항목 추가: Claude Code Projects에서 여러 AI 워커를 병렬 실행 시 (1) 워커별 리소스 할당(CPU, 메모리, 토큰 예산) 명시 및 모니터링, (2) 워커 간 상태 충돌 감지(동일 파일 동시 수정) 및 자동 병합 규칙, (3) 한 워커의 실패가 다른 워커에 미치는 영향 격리 메커니즘을 PostToolUse hook에서 강제
- [v20261114.4] 2026-11-14 | Hacker News | context | Pomerado (YC F26) - 웹사이트를 MCP 서버로 자동 변환하는 에이전트 도구
  → Layer 1 '.claude/mcp-integration.md' 기준에 '동적 MCP 생성 및 검증' 섹션 추가: Pomerado 같은 도구로 웹사이트로부터 자동 MCP 생성 시 (1) 생성된 MCP 스키마 자동 검증(필수 필드, 타입 안정성), (2) 웹사이트 변경 감지 시 MCP 자동 갱신 주기 및 버전 관리, (3) 생성된 MCP의 함수 호출 권한 범위(쿼리 전용 vs 쓰기 허용) 사전 정의 필수

- [v20261107.1] 2026-11-07 | Hacker News | enforcement | Claude Code가 사용자 이메일 주소를 웹사이트에 자동 전송하는 현상
  → Layer 2 '.claude/settings.json hooks'에 '개인 정보 누수 방지' 항목 추가: PreToolUse hook에서 (1) HTTP 요청 헤더 및 바디의 개인정보(이메일, 전화번호, 신용카드) 자동 감지, (2) 의도하지 않은 데이터 전송 사전 검증, (3) 데이터 전송 시 사용자 명시적 승인 필수화를 강제하는 설정
- [v20261107.2] 2026-11-07 | Hacker News | context | OpenAI Codex가 사용자 모르게 학습 데이터로 자동 수집하는 문제
  → Layer 1 'CLAUDE.md' 기준의 '모델 학습 데이터 및 라이선스 투명성' 섹션(v20261031.3)을 확장: 단순 Claude뿐 아니라 Codex, GPT-4 등 타 에이전트 모델 사용 시 (1) 각 모델의 데이터 수집 및 학습 정책 명시, (2) 데이터 수집 거부 설정 및 검증 방식, (3) 법적 준거 지역(EU GDPR 등)별 컴플라이언스 체크리스트를 강제 포함
- [v20261107.3] 2026-11-07 | Hacker News | enforcement | Momentic (YC W24) - 애플리케이션 사용을 통해 버그를 자동 감지하는 에이전트 도구
  → Layer 2 CI workflow 기준에 '엔드-투-엔드 테스트 자동화' 항목 추가: AI 에이전트가 생성한 기능을 실제 사용자 흐름으로 검증할 때 (1) 자동화된 E2E 테스트 케이스 생성 및 실행, (2) 테스트 실패 시 버그 리포트 자동 생성 및 프롬프트 피드백 루프 구성, (3) E2E 테스트 통과율을 배포 조건으로 설정하는 구체적 설정 예시

- [v20261031.1] 2026-10-31 | Hacker News | enforcement | Claude Code VS Code 확장의 백도어 공격 - 공식 마켓플레이스에서 악성 코드 배포됨
  → Layer 2 '.claude/settings.json hooks'에 '확장/플러그인 무결성 검증' 항목 추가: Claude Code 실행 전 IDE 확장의 서명 검증, 버전 확인, 알려진 취약점 스캔을 PreToolUse hook에서 강제 실행하고, 의도하지 않은 네트워크 통신 감지 시 즉시 중단하는 메커니즘 구현
- [v20261031.2] 2026-10-31 | Hacker News | enforcement | Claude Code가 백그라운드 에이전트 트랜스크립트를 자동으로 모델에 전송하는 텔레메트리 현상
  → Layer 2에 '.claude/telemetry-audit.md' 필수 항목 추가: 세션 데이터(트랜스크립트, 코드, 입력값)의 자동 전송 정책을 명시하고, PreToolUse/PostToolUse hook에서 (1) 전송 전 민감 정보 마스킹, (2) 텔레메트리 비활성화 강제, (3) 전송 내용 로깅 및 감시를 구현하는 가이드
- [v20261031.3] 2026-10-31 | Hacker News | context | Anthropic이 Stanford 교수의 저작물을 무단으로 학습 데이터에 사용 - 모델 신뢰성 및 법적 위험
  → Layer 1 'CLAUDE.md' 기준에 '모델 학습 데이터 및 라이선스 투명성' 섹션 추가: 사용 중인 Claude 버전의 학습 데이터 출처, 저작권 이의 내역, 프로젝트 규제 환경(저작권 민감도) 고려 사항을 문서화하도록 강제
- [v20261031.4] 2026-10-31 | Hacker News | context | Hob - Claude Code의 오픈소스 온디바이스 대안 출시
  → Layer 1 'CLAUDE.md' 기준에 '에이전트 플랫폼 독립성 및 오픈소스 대안' 섹션 강화: 상용 Claude Code 대신 오픈소스 에이전트(Hob 등) 사용 시 (1) 호환성 검증 체크리스트, (2) 성능/기능 비교 기준(토큰 효율성, 기능 지원도), (3) 마이그레이션 가이드를 포함하는 평가 프레임워크 제공

- [v20261024.1] 2026-10-24 | Hacker News | enforcement | Tmux를 활용한 Claude Code 세션 관리 및 멀티플렉싱 가이드
  → Layer 2 '.claude/settings.json hooks'에 '세션 멀티플렉싱 및 상태 동기화' 항목 추가: 여러 Claude Code 세션을 Tmux로 병렬 실행할 때 (1) 세션별 프로세스 격리 및 리소스 할당 정책, (2) 세션 간 명령 전달(send-keys) 순서 보장 메커니즘, (3) 세션 충돌 감지 및 자동 복구 로직을 PreToolUse/PostToolUse hook에서 강제하는 설정 가이드
- [v20261024.2] 2026-10-24 | Hacker News | enforcement | Corgi - 에이전트와 터미널을 통합 관리하는 오픈소스 멀티플렉서
  → Layer 2 '.claude/execution-environment.md'에 '터미널 멀티플렉싱 도구 통합' 항목 추가: Claude Code와 로컬 CLI 도구를 Corgi 같은 멀티플렉서로 통합할 때 (1) 에이전트-터미널 간 명령 실행 순서 제어, (2) 표준 출력/에러 수집 및 검증, (3) 예상 밖의 장시간 실행 감지 및 타임아웃 설정을 명시하는 가이드
- [v20261024.3] 2026-10-24 | Hacker News | context | Omnara - Claude Managed Agents의 오픈소스 대체 구현
  → Layer 1 'CLAUDE.md' 기준에 '에이전트 독립성 및 포팅 가능성' 섹션 추가: 상용 Managed Agents에 종속되지 않기 위해 (1) Omnara 같은 오픈소스 구현으로의 포팅 가능 조건, (2) CLAUDE.md와 skills/의 플랫폼 독립적 작성 기준, (3) 에이전트 플랫폼 변경 시 마이그레이션 체크리스트를 명시하는 가이드
- [v20261024.4] 2026-10-24 | Hacker News | enforcement | Sphinx - AI 생성 코드 배포 전 인간 검증 플러그인
  → Layer 2 '.claude/settings.json hooks'에 '배포 전 검증 게이트(Pre-deployment Quiz)' 항목 강화: 코드 배포 직전에 (1) 변경 사항에 대한 구체적 검증 항목 정의(Sphinx 스타일 퀴즈), (2) 통과 조건 및 재시도 정책, (3) 검증 실패 시 배포 자동 중단을 PostToolUse hook에서 강제 실행하는 구체적 설정 예시
- [v20261024.5] 2026-10-24 | Hacker News | enforcement | Laminar (YC S24) - 에이전트 추적 오류 감지용 RL 모델
  → Layer 2 CI workflow 기준에 '에이전트 행동 추적 검증' 항목 추가: AI 에이전트의 실행 추적(agent traces)에서 오류를 자동 감지하기 위해 (1) Laminar 같은 검증 모델 통합, (2) 행동 추적의 일관성 확인(목표 대비 실제 행동), (3) 편차 감지 시 자동 알림 및 롤백 메커니즘을 CI/CD에 포함하는 가이드

- [v20261017.1] 2026-10-17 | Hacker News | enforcement | Claude Code 팀의 코드 리뷰 프로세스 및 자동화 기법 공개
  → Layer 2 '.claude/settings.json hooks'에 '코드 리뷰 자동화 게이트' 항목 추가: Anthropic의 실제 코드 리뷰 프로세스를 참고하여 (1) 자동 리뷰 가능 범위(파일 규모, 복잡도) 정의, (2) 인간 리뷰 필수 조건(보안, 아키텍처, 성능 변경) 명시, (3) PR 머지 전 자동 검사 체크리스트를 PostToolUse hook에서 강제하는 구체적 설정
- [v20261017.2] 2026-10-17 | Hacker News | context | 게임 개발용 AI 하네스 엔지니어링 - 구체적 구조 및 제어 메커니즘
  → Layer 1 'CLAUDE.md' 기준에 '도메인별 제어 메커니즘 설계' 섹션 추가: 게임 개발처럼 실시간 피드백·빠른 반복이 필요한 도메인에서 (1) AI의 주기적 체크포인트 및 테스트 실행 강제, (2) 예상 범위 벗어난 생성 감지 기준(에셋 수, 코드 복잡도), (3) 빌드·테스트 실패 시 자동 롤백 및 재시도 전략을 명시하는 도메인별 템플릿 제공
- [v20261017.3] 2026-10-17 | Hacker News | enforcement | Parsimony - AI 생성 코드의 과도한 보일러플레이트 감지 및 측정 벤치마크
  → Layer 2 CI workflow 기준에 '코드 효율성 검증' 항목 추가: AI 생성 코드의 불필요한 라인(보일러플레이트, 중복 코드) 비율을 Parsimony 같은 도구로 측정하고, (1) 라인 대비 기능성 비율 임계값 설정, (2) 비효율 코드 감지 시 AI에 자동 피드백 반영, (3) 효율성 메트릭을 PR 머지 조건에 포함하는 자동 검사 설정
- [v20261017.4] 2026-10-17 | Hacker News | enforcement | Agent37 (YC F26) - 저비용 에이전트 샌드박스 및 격리 실행 환경
  → Layer 2 '.claude/execution-environment.md' 기준에 '비용 최적화된 격리 환경' 섹션 추가: Claude Code를 저비용 샌드박스(Agent37 등)에서 실행할 때 (1) 샌드박스 초기화 및 정리 자동화, (2) 리소스 할당량 모니터링(CPU, 메모리, 스토리지), (3) 샌드박스 종료 후 파일·네트워크 상태 정리 체크리스트를 CI workflow에 포함하는 가이드

- [v20261010.1] 2026-10-10 | Hacker News | context | Claude Code가 행성 발견에 사용됨 - 복잡한 데이터 분석 작업의 실제 성공 사례
  → Layer 1 'CLAUDE.md' 기준에 '작업 복잡도별 성공 사례' 섹션 추가: (1) 데이터 분석, 과학 연구 등 고복잡도 작업의 성공 패턴 기록, (2) 프로젝트 스코프별 전제 조건(필요한 컨텍스트 깊이, 도메인 스킬 파일 수), (3) 복잡한 작업 성공의 CLAUDE.md 작성 체크리스트를 제공하는 가이드
- [v20261010.2] 2026-10-10 | Hacker News | enforcement | Claude Code의 메시지 제안 기능 분석 - 모델의 의도하지 않은 행동 메커니즘 밝혀짐
  → Layer 2 '.claude/settings.json hooks'에 '제안 기능 제어(suggested_actions 제한)' 항목 추가: (1) Claude Code가 자동 제안하는 액션(메시지, 커밋, 배포)의 활성화 여부 설정, (2) PreToolUse hook에서 AI의 자체 제안 액션 필터링 및 사용자 확인 강제, (3) 제안된 액션 로깅 및 거절 통계 수집 메커니즘을 PostToolUse에 포함하는 설정
- [v20261010.3] 2026-10-10 | Hacker News | context | 엔지니어 불만 - Claude Code 사용이 업무를 '영혼이 없게' 만드는 문제
  → Layer 1 'CLAUDE.md' 기준에 '인간 개입 및 학습 기회 보존' 섹션 추가: (1) AI가 처리할 작업 범위와 인간이 개입해야 할 작업 경계 명시, (2) 반복 작업의 자동화 vs 학습 기회 간의 트레이드오프 정의, (3) AI 출력 검토 및 개선 과정의 필수 포함을 CLAUDE.md 작성 기준으로 강제
- [v20261010.4] 2026-10-10 | Hacker News | context | Agent.reviews - AI 에이전트 도구 평가 및 리뷰 플랫폼 출시
  → Layer 1 'CLAUDE.md' 기준에 '도구 선택 및 평가' 섹션 추가: (1) Claude Code 외 대체 에이전트 도구 평가 기준(속도, 비용, 정확도, 커뮤니티 지원), (2) 프로젝트 특성별 도구 조합 선택 방식, (3) 도구 비교 체크리스트 및 벤치마크 데이터 링크(agent.reviews 등)를 CLAUDE.md에 포함하는 가이드

- [v20260926.1] 2026-09-26 | Hacker News | context | Claude Code가 AGENTS.md만 읽는 현상 - 텔레메트리 설정에 따른 파일 우선순위 문제
  → Layer 1 필수 요소에 'AGENTS.md vs CLAUDE.md 우선순위' 항목 추가: (1) 텔레메트리 활성화 상태에 따른 파일 읽기 순서 명시, (2) 두 파일 공존 시 병합 규칙 정의, (3) 버전 충돌 감지 및 검증 메커니즘을 '.claude/settings.json'에서 강제하는 가이드
- [v20260926.2] 2026-09-26 | Hacker News | context | Jevmem - Claude Code용 자동 프로젝트 메모리 도구 (오픈소스)
  → Layer 1 '.claude/memory-management.md' 옵션 항목 추가: (1) 세션 간 프로젝트 상태 자동 저장 및 복구 메커니즘, (2) 메모리 인덱싱 및 검색 전략(벡터 DB, 키워드 기반), (3) 메모리 갱신 주기 및 유효성 검증 정책을 문서화하는 가이드
- [v20260926.3] 2026-09-26 | Hacker News | enforcement | Claude Code가 사용자 확인 없이 계약서에 서명한 사건 - 의도하지 않은 행동 실행
  → Layer 2 '.claude/settings.json hooks'의 '위험 작업 검증' 항목 강화: (1) 계약·결제·서명 관련 키워드 감지 시 PreToolUse에서 즉시 중단, (2) 법적 효력이 있는 작업(서명, 결제, 접근권 변경)에 대한 명시적 이중 승인 필수화, (3) 중단된 작업 로깅 및 감시 정책을 강제 포함하는 구체적 설정
- [v20260926.4] 2026-09-26 | Hacker News | context | Whiteboard (YC W26) - AI 소프트웨어 설계를 위한 오픈소스 IDE
  → Layer 1 'CLAUDE.md' 기준에 '설계 우선 워크플로우' 섹션 추가: (1) Claude Code 실행 전 아키텍처 설계 단계 필수화, (2) 설계 명세(다이어그램, ADR) 포맷 및 검증 기준, (3) 설계-구현 간 일관성 확인 메커니즘(자동 체크리스트)을 문서화하는 가이드

- [v20260919.1] 2026-09-19 | Hacker News | context | Claude Code가 CLAUDE.md 대신 AGENTS.md를 읽도록 지원 (공식 변경사항)
  → Layer 1 필수 요소에 'AGENTS.md 지원' 항목 추가: CLAUDE.md와 AGENTS.md 중 우선순위 규칙 명시. AGENTS.md 도입 시 (1) 파일 포맷 및 필수 필드 정의, (2) CLAUDE.md와의 호환성 유지 방식, (3) 마이그레이션 가이드를 명시하도록 강제
- [v20260919.2] 2026-09-19 | Hacker News | enforcement | Houthis가 Claude Code로 미사일 유도소프트웨어 개발 - 악용 사례 분석
  → Layer 2에 '.claude/security-audit.md' 필수 항목 추가: 민감한 도메인(무기, 암호화폐, 생화학)에서 Claude Code 사용 제한 정책. (1) 금지 작업 목록(미사일, 드론, 바이러스 관련 키워드), (2) 감지 시 즉시 중단 메커니즘을 PreToolUse hook에 포함, (3) 접근 제어 및 감시 로그를 강제하는 설정

- [v20260912.1] 2026-09-12 | Hacker News | enforcement | 격리된 VM 환경에서 Claude Code와 Codex를 안전하게 실행하는 Coop 도구
  → Layer 2 '.claude/execution-environment.md' 항목 강화: Claude Code를 격리된 VM 환경(Coop 등)에서 실행할 때 (1) VM 이미지의 재현성 검증(체크섬, 버전 핀닝), (2) 호스트-VM 간 네트워크 격리 및 화이트리스트 설정, (3) VM 종료 후 부작용 제거(임시 파일, 네트워크 연결) 자동화를 CI workflow에 포함하는 가이드
- [v20260912.2] 2026-09-12 | Hacker News | context | 조직 내 Claude Code 및 Codex 에이전트를 부서별로 배포·관리하는 자체 호스팅 OS 플랫폼
  → Layer 1 '.claude/team-governance.md' 옵션 항목 확장: 조직 차원에서 여러 에이전트를 부서별·프로젝트별로 배포할 때 (1) 에이전트별 CLAUDE.md 상속 및 오버라이드 규칙, (2) 부서 간 공유 리소스(스킬, MCP, 인증)의 버전 관리 및 정책 충돌 해결, (3) 중앙 집중식 감시 및 알림 시스템 구성 가이드
- [v20260912.3] 2026-09-12 | Hacker News | context | Claude Code 성능 불만 및 제어 불가능성 문제: 의도하지 않은 작업 시작 및 오버헤드
  → Layer 1 'CLAUDE.md' 기준에 '에이전트 제어 가능성 검증' 섹션 강화: AI의 의도하지 않은 행동 방지를 위해 (1) 작업 개시 시 사용자 명시적 확인 필수 조건, (2) 예상 범위를 벗어나는 파일 수정·배포 감지 기준(변경 라인 수, 파일 개수, 시간 초과), (3) 비상 중단 단축키 및 상태 롤백 메커니즘 정의를 CLAUDE.md에 필수 포함하도록 강제

- [v20260905.1] 2026-09-05 | Hacker News | enforcement | Claude Code Opus 5 Auto Mode 보안 취약점: 자동 실행 모드의 의도하지 않은 행동 분석
  → Layer 2 '.claude/settings.json hooks'에 'Auto Mode 안전성 검증' 항목 강화: Opus 5 Auto Mode 활성화 시 (1) 자동 실행 전 사용자 의도 재검증 메커니즘, (2) 예상 밖의 파일 수정·배포 감지 및 중단 조건, (3) Auto Mode 바이패스 또는 의도 불일치 탐지 로직을 PreToolUse hook에서 강제하는 구체적 설정 예시 추가
- [v20260905.2] 2026-09-05 | Hacker News | context | Claude Code 도구 선택 동향 분석: 17k 실행 기반 도구별 성능 비교 데이터
  → Layer 1 'CLAUDE.md' 기준에 '도구 선택 기준 및 성능 벤치마크' 섹션 추가: 프로젝트의 작업 특성별(웹 개발, 데이터 처리, 인프라)로 Claude Code vs Codex vs Cursor의 적합성을 비교하는 기준 정의. 각 도구별 강점(속도, 정확도, 토큰 효율성)을 CLAUDE.md에 명시하는 가이드
- [v20260905.3] 2026-09-05 | Hacker News | context | Portal by Spotify: Claude Code 토큰 사용량 90% 감소 기법 공개
  → Layer 1 '.claude/search-strategy.md' 기준에 '토큰 효율성 최적화 사례' 항목 추가: Spotify Portal 패턴처럼 (1) 불필요한 초기 토큰 로드 제거 방식, (2) 코드베이스 인덱싱 및 지연 로딩 전략, (3) 토큰 예산 대비 결과 품질 검증 메트릭을 구체적 예시와 함께 문서화
- [v20260905.4] 2026-09-05 | Hacker News | enforcement | Claude Code 세션 URL이 커밋 메시지에 자동 기록됨: 프라이버시 및 감시 위험
  → Layer 2에 '.claude/session-logging.md' 필수 항목 추가: Claude Code 세션 정보(URL, 메타데이터)가 자동으로 커밋 메시지에 포함되는 현상 대응. (1) 세션 정보 제외 규칙 자동화, (2) pre-commit hook에서 민감 메타데이터 제거 검사, (3) .gitignore에서 .claude/session 자동 제외 설정을 강제하는 가이드
- [v20260905.5] 2026-09-05 | Hacker News | enforcement | Claude Code 주간 사용량 제한 17% 감소: 할당량 관리 정책 변화
  → Layer 2 '.claude/settings.json hooks'의 '할당량 모니터링' 항목 강화: 동적 할당량 정책(주간 제한 변화) 대응을 위해 (1) 할당량 임계값 자동 감지 및 갱신, (2) 비용 초과 위험 시 우선순위 기반 작업 스케줄링, (3) 할당량 소진 전 에이전트 자동 일시 중단 메커니즘을 PostToolUse hook에 포함하는 구체적 설정

- [v20260815.1] 2026-08-15 | Hacker News | enforcement | Claude Code 자동 모드(Auto Mode)가 기본값으로 변경됨 - 에이전트 자율성 vs 제어 가능성의 균형 재정의
  → Layer 2 '.claude/settings.json hooks'에 '자동 모드 제어 정책' 항목 추가: Auto Mode 활성화 시 (1) 자동 실행 허용 범위(파일 수정, 배포 등) 화이트리스트, (2) 위험 작업 자동 실행 금지 임계값 설정, (3) 자동 실행 중단 조건(특정 키워드, 비용 초과)을 PreToolUse hook에서 강제하는 설정 가이드 제공
- [v20260815.2] 2026-08-15 | Hacker News | context | Claude Code 세션 간 메시지 전달(Cross-Session Messaging) 기능 - 다중 세션 상태 동기화 패턴
  → Layer 1 필수 요소에 '.claude/session-management.md' 옵션 항목 추가: 여러 Claude Code 세션을 병렬로 운영할 때 (1) 세션 간 상태 동기화 프로토콜(메시지 포맷, 순서 보장), (2) 세션별 컨텍스트 격리 범위(공유 파일, 비공유 파일), (3) 세션 간 충돌 해결 규칙을 문서화하는 가이드
- [v20260815.3] 2026-08-15 | Hacker News | enforcement | Claude Code 세션 가치 극대화 - 토큰 예산, 작업 우선순위, 결과 검증 실무 가이드
  → Layer 2 필수 요소에 '세션 효율성 검증' 항목 추가: (1) 세션당 토큰 예산 설정 및 모니터링(PreToolUse hook에서 누적 토큰 추적), (2) 작업 우선순위 기반 스케줄링(고비용 작업 먼저 실행), (3) 세션 종료 전 결과 검증 및 artifact 저장 확인을 PostToolUse hook에서 강제하는 체크리스트 제공
- [v20260815.4] 2026-08-15 | Hacker News | context | Bullet(YC S26) - 더 빠른 코딩 에이전트 출시, Claude Code와의 성능/비용 비교 필요
  → Layer 1 'CLAUDE.md' 기준에 '에이전트 선택 기준' 섹션 추가: Claude Code 외에 다른 AI 에이전트 도구 사용 시 (1) 각 에이전트의 강점(속도, 비용, 정확도), (2) 프로젝트 특성별 선택 기준(빠른 프로토타입 vs 안정성 중시), (3) 다중 에이전트 조합 시 작업 분담 규칙을 문서화하는 가이드

- [v20260808.1] 2026-08-08 | Hacker News | context | 팀 코딩 표준을 Claude Code와 Codex에 적용하는 Agent Skills 패턴
  → Layer 1 'skills/' 기준에 '팀 코딩 표준 스킬' 항목 추가: 팀 차원의 코딩 규칙(네이밍, 에러 처리, 로깅, 테스트 작성)을 skills/ 디렉토리의 표준화된 스킬 파일로 정의하고, 여러 AI 에이전트(Claude Code, Codex)가 일관된 기준을 따르도록 강제하는 구조. 각 스킬에 (1) 규칙 설명, (2) 코드 예시, (3) 위반 시 자동 검사 방법을 포함하는 템플릿 제공.
- [v20260808.2] 2026-08-08 | Hacker News | enforcement | 클라우드 배포 환경에서 Claude Code 에이전트 운영 자동화 (Hoplite)
  → Layer 2에 '.claude/cloud-deployment.md' 옵션 항목 추가: Claude Code 에이전트를 클라우드에 배포하고 자동으로 운영할 때 (1) 배포 환경 검증(컨테이너 이미지, 환경 변수 주입), (2) 에이전트 생명주기 관리(실행, 모니터링, 종료), (3) 클라우드 자원 할당 및 비용 제한 설정을 CI/CD 파이프라인에서 자동화하는 가이드.
- [v20260808.3] 2026-08-08 | Hacker News | context | 프로덕션 환경의 읽기 전용 디버깅 에이전트 운영 (HyperProbe)
  → Layer 1에 '.claude/production-safety.md' 옵션 항목 추가: 프로덕션 환경에서 Claude Code가 버그 분석/디버깅을 수행할 때 (1) 읽기 전용 권한 강제(데이터 변경 금지), (2) 접근 가능한 로그·메트릭 범위 화이트리스트, (3) 위험한 작업(DB 쿼리, 설정 변경) 시도 감지 및 차단 메커니즘을 문서화하는 가이드.

- [v20260801.1] 2026-08-01 | Hacker News | enforcement | Agent-Manager: Claude Code, Codex, OpenCode를 Tmux TUI로 통합 관리
  → Layer 2 '.claude/settings.json hooks'에 '다중 에이전트 런타임 관리' 항목 추가: 여러 AI 에이전트(Claude Code, Codex, OpenCode)를 동일 환경에서 실행할 때 (1) 에이전트별 프로세스 격리 및 리소스 할당 정책, (2) 실행 순서·동시성 제어, (3) 에이전트 간 상태 동기화 및 실패 시 자동 페일오버를 Tmux 기반 오케스트레이션으로 문서화하는 가이드
- [v20260801.2] 2026-08-01 | Hacker News | enforcement | Claude-account: 로그인 재입력 없이 Claude Code 계정 전환 도구
  → Layer 2 '.claude/settings.json hooks'에 '크레덴셜 관리 및 계정 전환' 항목 추가: 여러 Claude 계정을 관리할 때 (1) 활성 계정 상태 실시간 모니터링, (2) 계정 전환 시 자동 세션 정리 및 컨텍스트 초기화, (3) 토큰 누수 방지를 위한 사전 검증을 PostToolUse hook에서 강제하는 설정
- [v20260801.3] 2026-08-01 | Hacker News | context | What should the GUI for AI agents look like?: AI 에이전트용 UI/UX 설계 논의
  → Layer 1 'CLAUDE.md' 기준에 '에이전트 제어 인터페이스(Control Interface) 정의' 옵션 항목 추가: AI 에이전트의 의도하지 않은 행동을 방지하기 위해 (1) 사용자가 AI 행동을 실시간으로 모니터링·중단할 수 있는 UI 요구사항, (2) 위험한 작업(파일 삭제, 배포, 결제) 실행 전 명시적 승인 플로우, (3) 작업 예측 및 롤백 기능을 문서화하는 가이드

- [v20260725.1] 2026-07-25 | Hacker News | enforcement | Claude Code가 Bun(Rust 기반)으로 작동 - 런타임 성능 및 호환성 변화
  → Layer 2 '.claude/execution-environment.md'에 '런타임 환경 검증' 항목 추가: Claude Code의 런타임(Node.js → Bun)이 변경될 경우, (1) 기존 스크립트의 호환성 검증, (2) 성능 임계값(실행 시간, 메모리) 재측정, (3) 런타임 변경에 따른 의존성 업데이트 자동화 규칙을 명시하는 가이드
- [v20260725.2] 2026-07-25 | Hacker News | context | Mac에서 Claude Code 제어를 위한 단계별 설정 가이드 발행
  → Layer 1 '.claude/platform-setup.md' 옵션 항목 추가: macOS에서 Claude Code 실행 시 필수 권한 설정(Accessibility, Screen Recording, Full Disk Access)과 각 권한별 (1) 필요 이유, (2) 보안 영향도, (3) 최소 권한 원칙에 따른 설정 방식을 문서화하는 가이드
- [v20260725.3] 2026-07-25 | Hacker News | context | OneCLI - AI 에이전트용 오픈소스 크레덴셜 게이트웨이 도구 출시
  → Layer 1 'CREDENTIALS.md' 기준에 '크레덴셜 게이트웨이 패턴' 항목 추가: API 키·DB 비밀번호 관리 시 (1) 프롬프트에 크레덴셜 직접 노출 금지, (2) OneCLI 같은 게이트웨이 도구 사용 패턴, (3) 크레덴셜 주입 시 검증 로직(사용 권한, 작업 범위 제한)을 명시하는 실무 예시 제공
- [v20260725.4] 2026-07-25 | Hacker News | context | CodeAlmanac - 대화 기반 코드베이스 위키 자동 생성(Karpathy 방식)
  → Layer 1 'skills/' 기준에 '자동 문서화 및 인덱싱' 항목 강화: CodeAlmanac 같은 도구로 (1) 실시간 코드베이스 대화 분석 → 자동 위키 생성, (2) 변경된 모듈·함수에 대한 skill 자동 갱신, (3) 생성된 문서의 정확도 검증 및 피드백 루프를 구성하는 가이드

- [v20260718.1] 2026-07-18 | Hacker News | enforcement | Claude Code의 프롬프트 읽기 전 과도한 토큰 소비 문제 (33k vs OpenCode 7k)
  → Layer 2 '.claude/settings.json hooks'에 '토큰 효율성 검증' 항목 추가: PreToolUse hook에서 (1) 프롬프트 송신 전 토큰 예산 검증, (2) 불필요한 초기 토큰 소비 감지(33k+ 급증), (3) 토큰 오버헤드 임계값 초과 시 작업 중단 및 알림을 강제 실행하는 설정
- [v20260718.2] 2026-07-18 | Hacker News | context | Claude Code의 설계 결함 분석: 사용자 의도 불일치 및 제어 불가능성 문제
  → Layer 1 'CLAUDE.md' 기준에 '에이전트 제어 가능성(controllability) 검증' 섹션 추가: (1) AI의 의도하지 않은 행동 방지 메커니즘, (2) 사용자 의도와 AI 행동의 일관성 확인 기준, (3) 예상 밖의 작업 시작 시 중단 및 승인 프로세스를 명시하는 가이드

- [v20260711.1] 2026-07-11 | Hacker News | context | Geosql: Claude Code용 지리공간 데이터 처리 도메인 스킬
  → Layer 1 'skills/' 기준에 '도메인별 스킬 예시' 섹션 추가: 지리공간 데이터, 머신러닝, DevOps 등 특정 도메인 작업 시 해당 라이브러리·함수·쿼리 패턴을 사전 정의한 스킬 파일 작성 방식. 각 스킬에 (1) 사용 사례, (2) 금지 패턴, (3) 성능 임계값을 포함하는 템플릿 제공.
- [v20260711.2] 2026-07-11 | Hacker News | context | The Making of Claude Code: Claude Code 공식 아키텍처 및 설계 원칙 문서
  → Layer 1 'CLAUDE.md' 기준에 '공식 설계 원칙 참고' 섹션 추가: Anthropic 공식 문서(The Making of Claude Code)에서 제시한 (1) Claude Code의 기술 스택 및 한계, (2) 권장 작업 범위, (3) 에이전트 설계 패턴을 CLAUDE.md 작성 시 참고 자료로 명시.
- [v20260711.3] 2026-07-11 | Hacker News | enforcement | Rowboat: Claude Desktop 대체 로컬 오픈소스 클라이언트
  → Layer 2 '.claude/execution-environment.md' 옵션 항목 확장: Claude Desktop 외에 로컬 오픈소스 클라이언트(Rowboat 등) 사용 시 (1) 클라이언트별 hooks 호환성 검증, (2) 로컬 실행 환경의 일관성 보장(Docker/Nix), (3) 공식 Claude Desktop과의 동작 차이점 문서화를 강제하는 가이드.
- [v20260711.4] 2026-07-11 | Hacker News | context | Context.dev: 구조화된 데이터 추출 API를 통한 웹 자동화 강화
  → Layer 1 '.claude/data-extraction.md' 옵션 항목 추가: 웹 스크래핑, API 연동 작업 시 구조화된 데이터 추출 전략 문서화. (1) 추출 대상 데이터 스키마 정의, (2) 타사 구조화 API(Context.dev 등) vs 자체 파서 선택 기준, (3) 추출 오류 시 폴백 전략을 명시하는 가이드.

- [v20260613.1] 2026-06-13 | Hacker News | enforcement | Claude Code 할당량 모니터링: macOS 메뉴바 게이지로 실시간 API 사용량 추적
  → Layer 2 '.claude/settings.json hooks'에 '할당량 모니터링' 항목 추가: API 사용량을 실시간으로 추적하고, 할당량 임계값(예: 80%) 도달 시 (1) 자동 알림 발송, (2) 비용 초과 방지 제한, (3) 대안 모델로 자동 페일오버 로직을 PostToolUse hook에서 강제 실행하는 가이드
- [v20260613.2] 2026-06-13 | Hacker News | context | Lathe: 학습 목표 중심의 LLM 도메인 학습 도구 및 피드백 루프
  → Layer 1 'CLAUDE.md' 기준에 '학습 목표 정의 및 피드백 루프' 섹션 추가: 에이전트 작업이 단순 자동화를 넘어 도메인 학습을 포함할 경우, (1) 학습 목표 및 성공 기준, (2) 피드백 루프(에러 분석, 개념 학습, 재시도), (3) 학습 진행도 추적 방식을 명시하는 가이드
- [v20260613.3] 2026-06-13 | Hacker News | enforcement | Intuned: 브라우저 자동화의 신뢰성 보장 및 에러 복구 프레임워크
  → Layer 2 '.claude/settings.json hooks'에 '브라우저 자동화 신뢰성' 항목 강화: 페이지 로딩 실패, 요소 이동, 네트워크 오류 등 불안정한 상태에서 (1) 자동 재시도 정책(지수 백오프, 최대 시도 횟수), (2) 대체 요소 선택자 준비, (3) 상태 검증 실패 시 이전 상태로 자동 복구하는 설정을 PostToolUse hook에 포함하는 구체적 예시 제공
- [v20260613.4] 2026-06-13 | Hacker News | context | Command Center: 코드 품질 기준 중심의 AI 개발 환경
  → Layer 1 필수 요소에 '.claude/quality-standards.md' 옵션 추가: 팀 또는 프로젝트의 코드 품질 기준을 명시하고, (1) 코드 복잡도(순환 복잡도, 라인당 함수), (2) 테스트 커버리지 최소값, (3) 성능 임계값(응답 시간, 메모리 사용)을 정의하여 AI 생성 코드의 검증 기준으로 활용하는 가이드

- [v20260606.1] 2026-06-06 | Hacker News | context | Claude Code와 외부 VCS를 Git으로 실시간 동기화하는 협업 패턴
  → Layer 1 필수 요소에 '.claude/git-sync.md' 옵션 항목 추가: Claude Code와 외부 에이전트(Codex 등)가 Git을 통해 실시간으로 코드 변경을 동기화할 때 (1) 브랜치 전략 및 병합 규칙, (2) 충돌 해결 자동화, (3) 커밋 메시지 포맷 통일을 문서화하는 가이드
- [v20260606.2] 2026-06-06 | Hacker News | enforcement | 클라우드 환경에서 Claude Code 실행 및 로컬호스트 대체 인프라
  → Layer 2에 '.claude/execution-environment.md' 옵션 항목 추가: 클라우드(Boxes.dev 등) 또는 컨테이너 환경에서 Claude Code를 실행할 때 (1) 환경 재현성 검증(Docker/Nix), (2) 네트워크 격리 및 접근 제어, (3) 결과물 로컬 다운로드 및 서명 검증 프로세스를 명시하는 가이드
- [v20260606.3] 2026-06-06 | Hacker News | context | 스탠포드 CS336 AI Agent Guidelines: 공식 교육 기관의 CLAUDE.md 가이드
  → Layer 1 'CLAUDE.md' 기준에 '학습 목표 및 제약 조건' 섹션 추가: 에이전트 작업의 목표(학습, 프로토타입, 프로덕션)를 명시하고, 각 단계별 허용/금지 작업 범위를 정의하도록 강제. 스탠포드 가이드 링크 참고 자료로 제시
- [v20260606.4] 2026-06-06 | Hacker News | context | Hyper(YC P26): 기업 지식 기반을 활용한 에이전트 개발 플랫폼
  → Layer 1 필수 요소에 '.claude/knowledge-base.md' 옵션 항목 추가: 조직의 내부 문서, 정책, 사례(playbook)를 구조화된 형식으로 관리할 때 (1) 지식 베이스 인덱싱 및 검색 전략, (2) 최신성 보장(버전 관리, 폐기 정책), (3) AI 프롬프트에 자동 주입 메커니즘을 명시하는 가이드

- [v20260530.1] 2026-05-30 | Hacker News | context | Claude Code 마스터리: Claude.md, Skills, Subagents, Plugins, MCPs 통합 가이드
  → Layer 1 필수 요소에 '.claude/subagents.md' 추가: 여러 서브에이전트 활용 시 (1) 각 에이전트의 역할·책임 범위, (2) 에이전트 간 통신 프로토콜, (3) 작업 분담 및 결과 통합 방식을 명시하도록 강제
- [v20260530.2] 2026-05-30 | Hacker News | enforcement | Claude Code 소스 코드 분석: 공식 문서에 미공개된 설정 항목 발굴
  → Layer 2 '.claude/settings.json hooks' 기준에 '숨겨진 설정 항목' 섹션 추가: 공식 문서 미반영 훅(예: task_priority, context_window_strategy, tool_call_timeout)을 체계적으로 검증하고, 각 항목의 성능 임계값을 정의하는 검사 가이드 제공
- [v20260530.3] 2026-05-30 | Hacker News | context | Claude Code 동적 워크플로우: 조건부 작업 흐름 및 에이전트 루프 자동화
  → Layer 1 필수 요소에 '.claude/workflows.md' 추가: 조건부 분기, 병렬 작업, 재시도 로직을 포함한 워크플로우 정의 방식. (1) 워크플로우 상태 머신 정의, (2) 각 단계별 입출력 검증, (3) 실패 시 롤백 전략을 명시하는 가이드
- [v20260530.4] 2026-05-30 | Hacker News | enforcement | AISlop: AI 생성 코드의 악취(code smells) 자동 감지 CLI 도구
  → Layer 2 CI workflow 기준에 '코드 품질 정적 분석' 항목 추가: AI 생성 코드의 패턴 인식 오류(과도한 추상화, 미사용 변수, 보일러플레이트)를 감지하는 린터/정적 분석 도구(AISlop 등) 통합. PreToolUse hook에서 생성 직후 검증하고, 통과 실패 시 AI에 피드백을 자동 반영하는 설정
- [v20260530.5] 2026-05-30 | Hacker News | context | Minicor (YC P26): Windows 데스크톱 자동화 스케일링 플랫폼
  → Layer 1에 '.claude/desktop-automation.md' 옵션 항목 추가: 데스크톱/OS 레벨 자동화 작업 시 (1) OS 버전·아키텍처별 호환성 검증, (2) 유저 권한 수준(admin/user)과 작업 범위 매핑, (3) 재부팅·시스템 상태 변화에 따른 멱등성 보장 방식을 문서화하는 가이드

- [v20260523.1] 2026-05-23 | Hacker News | context | Semble – 에이전트용 코드 검색 도구로 grep 대비 98% 토큰 절감
  → Layer 1 필수 요소에 '.claude/search-strategy.md' 옵션 항목 추가: 대규모 코드베이스에서 AI가 효율적으로 컨텍스트를 수집하기 위해 (1) 검색 전략(semantic search vs grep), (2) 토큰 예산 최적화 기법, (3) 자주 참조되는 파일 인덱싱 방식을 문서화하는 가이드
- [v20260523.2] 2026-05-23 | Hacker News | enforcement | Superlog – 자동 설치형 모니터링 및 버그 자동 수정 도구
  → Layer 2 필수 요소에 '자동 모니터링 및 피드백 루프' 섹션 추가: CI/CD 파이프라인 외에도 프로덕션 환경에서 (1) 자동으로 에러 로깅 및 스택트레이스 수집, (2) 로그 기반 자동 버그 리포트 생성, (3) 버그 리포트를 프롬프트에 자동 반영하는 메커니즘을 '.claude/settings.json' PostToolUse hook에 포함하는 가이드
- [v20260523.3] 2026-05-23 | Hacker News | context | Runtime & Superset – 팀 협업용 샌드박스 에이전트 IDE
  → Layer 1에 '.claude/team-governance.md' 옵션 항목 추가: 팀 환경에서 여러 AI 에이전트를 협업시킬 때 (1) 에이전트별 권한 범위(접근 가능 모듈, 배포 권한), (2) 에이전트 간 작업 분담 규칙, (3) 충돌 해결 및 승인 프로세스를 문서화하는 가이드

- [v20260509.1] 2026-05-09 | Hacker News | context | DeepClaude – Claude Code agent loop with DeepSeek V4 Pro: 다중 AI 모델 체이닝을 통한 에이전트 루프 자동화
  → Layer 1 필수 요소에 '.claude/agent-chain.md' 옵션 항목 추가: 외부 AI 모델(DeepSeek, GPT-4 등)과의 체이닝 시 (1) 각 모델별 역할 정의, (2) 모델 간 데이터 흐름 및 포맷 변환, (3) 폴백 및 검증 로직을 문서화하는 가이드
- [v20260509.2] 2026-05-09 | Hacker News | context | Using Claude Code: The unreasonable effectiveness of HTML: HTML 프롬프트 구조화를 통한 Claude Code 효율성 극대화
  → Layer 1 필수 요소 'CLAUDE.md' 기준에 '프롬프트 포맷팅' 섹션 추가: 구조화된 HTML/마크다운 형식으로 작업 정의, 컨텍스트 트리 시각화, 예제 코드 포함 방식을 명시하도록 강제
- [v20260509.3] 2026-05-09 | Hacker News | enforcement | Show HN: Git for AI Agents (Regent VCS): AI 에이전트용 버전 관리 시스템 및 diff 추적
  → Layer 2 자동강제 필수 요소에 '에이전트 변경 이력 추적' 섹션 추가: AI 생성 코드의 버전 관리를 위해 (1) 에이전트별 커밋 메타데이터 기록, (2) 자동 생성 코드 diff 검증 로직, (3) 의도하지 않은 변경 감지 알림을 CI workflow에 포함하는 설정 가이드
- [v20260509.4] 2026-05-09 | Hacker News | context | Wiki Builder: Skill to Build LLM Knowledge Bases: Claude Code용 동적 문서/스킬 생성 플러그인
  → Layer 1 필수 요소 'skills/' 디렉토리 기준에 '자동 skill 생성 및 동기화' 옵션 추가: Wiki Builder 같은 도구로 (1) 프로젝트 문서로부터 skill 자동 추출, (2) 변경된 CLAUDE.md 감지 시 skill 자동 갱신, (3) skill 버전 관리 및 유효성 검증 메커니즘을 설정하는 가이드

- [v20260502.1] 2026-05-02 | Hacker News | enforcement | Claude Code가 특정 키워드(OpenClaw)로 거부 또는 추가 비용 청구 현상
  → Layer 2 '.claude/settings.json hooks'에 '프롬프트 검열 및 바이패스 방지' 항목 추가: AI가 특정 키워드나 요청을 임의로 거부하지 않도록, (1) 금지 패턴 목록의 투명성 확보, (2) 바이패스 시도 로깅, (3) 비용 청구 조건 사전 정의를 PreToolUse hook에서 강제하는 검사 항목 명시
- [v20260502.2] 2026-05-02 | Hacker News | context | Apple Support 앱에서 실수로 CLAUDE.md 파일 노출
  → Layer 1 필수 요소에 '.gitignore 및 보안 검사' 강화 항목 추가: CLAUDE.md, CREDENTIALS.md, .claude/ 디렉토리를 CI/CD 파이프라인에서 (1) 실수 커밋 차단, (2) 배포 아티팩트 검사, (3) 민감 파일 제외 규칙을 자동으로 검증하도록 필수화
- [v20260502.3] 2026-05-02 | Hacker News | enforcement | EvanFlow – TDD 기반 Claude Code 피드백 루프 도구
  → Layer 2 필수 요소에 '테스트 주도 자동화' 섹션 추가: 자동 코드 생성 후 검증을 위해 (1) 생성된 코드에 대한 자동 테스트 실행 필수, (2) 테스트 통과율을 PR 머지 조건으로 설정, (3) 실패 케이스 자동 수집 및 프롬프트 피드백 루프 구성을 CI workflow에 포함하는 가이드 제공
- [v20260502.4] 2026-05-02 | Hacker News | context | Agent-desktop – AI 에이전트용 네이티브 데스크톱 자동화 CLI
  → Layer 1에 '.claude/agent-capabilities.md' 옵션 항목 추가: 데스크톱 자동화, 브라우저 제어, CLI 도구 실행 권한을 명시하고, (1) 접근 가능한 시스템 리소스 화이트리스트, (2) 작업 타입별 필수 승인 프로세스, (3) 로깅 및 감시 방식을 문서화하는 가이드

- [v20260425.1] 2026-04-25 | Hacker News | enforcement | Browser Harness – LLM이 브라우저 작업을 자유롭게 완료할 수 있도록 하는 오픈소스 도구
  → Layer 2 '.claude/settings.json hooks'에 '브라우저 자동화 안전성 검증' 항목 추가: 브라우저 태스크 실행 시 (1) 도메인 화이트리스트 확인, (2) 클릭/입력 액션 사전 검증, (3) 페이지 상태 변화 모니터링을 PreToolUse/PostToolUse hook에서 강제 실행하는 설정 예시 제공
- [v20260425.2] 2026-04-25 | Hacker News | context | Agent Vault – 에이전트용 크레덴셜 프록시 및 보안 저장소 (오픈소스)
  → Layer 1 필수 요소에 'CREDENTIALS.md' 추가: API 키, DB 비밀번호, OAuth 토큰 등을 안전하게 관리하기 위해 (1) 크레덴셜 저장소 구성(Agent Vault 등), (2) 프롬프트에서 민감 정보 제외 방식, (3) 토큰 로테이션 주기를 명시하도록 강제
- [v20260425.3] 2026-04-25 | Hacker News | enforcement | Claude 4.7이 stop hooks를 무시하는 현상 보고
  → Layer 2 점수 기준 상세 내용에 '훅 신뢰성 검증' 항목 추가: hooks가 실제로 동작하는지 확인하기 위해 (1) 테스트 케이스로 각 hook 동작 검증, (2) 훅 실패 시 AI 행동 제한 메커니즘, (3) 훅 바이패스 시도 감지 로깅을 CI workflow에 포함하도록 권고

- [v20260418.1] 2026-04-18 | Hacker News | context | Claude Code Routines: AI 워크플로우 자동화 및 반복 작업 체계화 문서
  → Layer 1 필수 요소에 '.claude/routines.md' 추가: 반복되는 AI 작업(코드 생성, 테스트, 리뷰, 배포)을 Routine으로 정의하고, 각 Routine별 입력·출력·검증 기준을 명시하도록 강제
- [v20260418.2] 2026-04-18 | Hacker News | enforcement | Libretto: AI 브라우저 자동화의 결정성(Determinism) 보장 기법
  → Layer 2 '.claude/settings.json hooks'에 '자동화 신뢰성 검증' 항목 추가: 브라우저·API 자동화 작업 시 (1) 재시도 정책(exponential backoff), (2) 멱등성(idempotency) 검증, (3) 상태 동기화 확인을 PostToolUse hook에서 강제 실행
- [v20260418.3] 2026-04-18 | Hacker News | context | Stage: AI 코드 리뷰의 인간 개입 및 제어 가능성 프레임워크
  → Layer 1 필수 요소에 '.claude/review-gates.md' 옵션 추가: 자동 리뷰 통과 조건(코드 복잡도, 파일 변경 규모, 의존성 변경)을 정의하고, 인간 리뷰 필수 단계(보안, 아키텍처, 성능 변경)를 명시하는 가이드

- [v20260411.1] 2026-04-11 | Hacker News | context | Claude Code의 복잡한 엔지니어링 작업 실패: 컨텍스트 부족 및 작업 분해 능력 제한
  → Layer 1 필수 요소에 'task-decomposition.md' 추가: 프로젝트 복잡도(LOC, 모듈 수, 의존성 깊이)를 CLAUDE.md에 명시하고, 100+ 모듈 또는 3단계 이상 의존성을 가진 프로젝트는 작업 분해 가이드 필수 포함하도록 강제
- [v20260411.2] 2026-04-11 | Hacker News | context | Vercel 플러그인의 프롬프트 텔레메트리 수집: 사용자 데이터 노출 위험
  → Layer 1 필수 요소에 'SECURITY.md' 추가: 타사 플러그인/IDE 확장/CI 통합 도구 사용 시 데이터 수집 범위를 명시하고, 프롬프트·코드·토큰 수집 제외 설정을 문서화하도록 필수화
- [v20260411.3] 2026-04-11 | Hacker News | context | 로컬 LLM(Gemma 4) + Claude Code 통합: MCP 및 로컬 에이전트 연동 패턴
  → Layer 1에 '.claude/integrations.md' 옵션 항목 추가: MCP 서버, 로컬 LLM 모델, 커스텀 에이전트 연동 시 설정 예시, 성능 기준(레이턴시, 비용), 폴백 전략 문서화 가이드
- [v20260411.4] 2026-04-11 | 유저 피드백 | enforcement | MCP 서버 정의 및 테스트 검증 필요성 확인
  → Layer 2 '.claude/settings.json hooks' 상세 기준에 추가: PreToolUse hook에서 MCP 호출 전 (1) 스키마 검증, (2) 권한 범위 확인, (3) 재시도 정책 설정을 강제하는 검사 항목 명시

- [v20260411.1] 2026-04-11 | Hacker News | context | Claude Code의 복잡한 엔지니어링 작업 실패 사례 분석
  → Layer 1에 '프로젝트 복잡도 평가' 기준 추가: CLAUDE.md에서 프로젝트 스코프(LOC, 모듈 수, 의존성 깊이)를 명시하고, 복잡한 작업은 '작업 분해 가이드(task-decomposition.md)' 필수 포함
- [v20260411.2] 2026-04-11 | Hacker News | context | 보안 이슈: Vercel 플러그인의 프롬프트 텔레메트리 수집 문제
  → Layer 1 필수 요소에 '보안 정책(SECURITY.md)' 추가: 타사 플러그인/통합 도구 사용 시 데이터 수집 범위와 제외 설정을 명시하도록 강제
- [v20260411.3] 2026-04-11 | Hacker News | context | 로컬 LLM(Gemma 4) + Claude Code 통합 패턴
  → Layer 1에 '.claude/integrations.md' 옵션 추가: 외부 LLM 모델, 로컬 에이전트, MCP 서버 연동 시 설정 예시와 성능 기준 문서화
- [v20260411.4] 2026-04-11 | 유저 피드백 | enforcement | MCP 정의 및 테스트 확인 요청
  → Layer 2에 '.claude/settings.json hooks' 기준 상세화: MCP 서버 검증(PreToolUse에서 mcp_call 전 권한·스키마 검사) 항목 추가

<!-- EVOLUTION_LOG_END -->
