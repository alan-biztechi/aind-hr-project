# AIND Kiro 실습 커리큘럼

Spring Boot + MyBatis 기반 HR 프로젝트를 소재로, Kiro의 핵심 기능을 **기본 → 실무 활용 → 심화** 순서로 익히는 실습 과정입니다. 실습 하나가 Kiro 기능 하나를 다룹니다.

> 처음 하는 분은 **반드시 [실습 ⓪ 시작하기](./00-시작하기.md)부터** 환경을 맞춘 뒤 ①~⑤를 차례로 따라가세요.

## 실습 목록

| 순서 | 과정 | 실습 | Kiro 기능 | 실습 목표 |
|------|------|------|-----------|-----------|
| [00](./00-시작하기.md) | 기본 | 시작하기 | — | 저장소 준비 및 Spring Boot·MySQL 실행 확인 |
| [01](./01-steering.md) | 기본 | Steering — 개발 표준 설정 | Steering | 기존 Backend 분석 및 개발 규칙 정의 |
| [02](./02-specs.md) | 기본 | Specs — 요구사항·설계 및 구현 | Spec | 기존 HR API를 활용한 React 관리자 화면 개발 |
| [03](./03-sa-orchestrator.md) | **핵심** | SA Orchestrator — 아키텍처 검토 | 커스텀 에이전트 + 멀티에이전트 | `code-reviewer` 직접 고쳐 보기, 샘플 리포트로 설계 리스크 검증 (직접 실행은 선택) |
| [04](./04-skills.md) | 실무 활용 | Skills — 버그 수정 및 회귀 테스트 | Skill | 출퇴근 상태 오류 수정 및 검증 절차 재사용 |
| [05](./05-hooks.md) | 실무 활용 | Hooks — 반복 작업 자동화 | Hook | 파일 저장 시 ESLint 자동 실행 훅, (선택) `/pr-workflow` Steering으로 PR 본문 작성 |
| [06](./06-실무적용-faq.md) | 참고 | 실무 적용 가이드 및 FAQ | — | Starter Kit 활용 및 프로젝트별 적용 방법 |

> 💡 **핵심만 먼저 보려면 ⓪ → ① → ③ 순서로 하세요.** ③ SA Orchestrator가 이 과정의 핵심이고, 앞선 실습 중 ①의 Steering 규칙만 ③에서 쓰입니다.

## 실습별 Kiro 설정 파일 맵

실습 교재(`docs/실습/`)와 Kiro가 실제로 읽는 설정(`.kiro/`)의 연결표입니다. 링크는 이 문서 기준 상대 경로입니다.

| 실습 | 교재 | 사용하는 Kiro 설정·자료 |
|------|------|--------------------------|
| 00 | [시작하기](./00-시작하기.md) | [`pom.xml`](../../pom.xml), [`mvnw`](../../mvnw) |
| 01 | [Steering](./01-steering.md) | [`security-rules.md`](../../.kiro/steering/security-rules.md), [`engineering-rules.md`](../../.kiro/steering/engineering-rules.md), [`architecture-rules.md`](../../.kiro/steering/architecture-rules.md), [`frontend-conventions.md`](../../.kiro/steering/frontend-conventions.md) |
| 02 | [Specs](./02-specs.md) | 완성 예시 `hr-web-frontend` ([requirements](../../.kiro/specs/hr-web-frontend/requirements.md), [design](../../.kiro/specs/hr-web-frontend/design.md), [tasks](../../.kiro/specs/hr-web-frontend/tasks.md)), 대조용 `dashboard-department-summary` ([requirements](../../.kiro/specs/dashboard-department-summary/requirements.md), [design](../../.kiro/specs/dashboard-department-summary/design.md), [tasks](../../.kiro/specs/dashboard-department-summary/tasks.md)) |
| 03 | [SA Orchestrator](./03-sa-orchestrator.md) | 에이전트 [`code-reviewer`](../../.kiro/agents/code-reviewer.json), [`sa-orchestrator`](../../.kiro/agents/sa-orchestrator.json), [`architecture-reviewer`](../../.kiro/agents/architecture-reviewer.json), [`infra-reviewer`](../../.kiro/agents/infra-reviewer.json), [`api-reviewer`](../../.kiro/agents/api-reviewer.json), [`db-reviewer`](../../.kiro/agents/db-reviewer.json), [`risk-aggregator`](../../.kiro/agents/risk-aggregator.json) / 가이드 [`.kiro/docs/README.md`](../../.kiro/docs/README.md), [`TESTING.md`](../../.kiro/docs/TESTING.md) (정답지), [`validate_agents.py`](../../.kiro/docs/validate_agents.py) / 샘플 리포트 [`architecture-review-20261023-142313.md`](../../.kiro/reports/architecture-review-20261023-142313.md) |
| 04 | [Skills](./04-skills.md) | [`api-regression/SKILL.md`](../../.kiro/skills/api-regression/SKILL.md) |
| 05 | [Hooks](./05-hooks.md) | [`lint-on-save.json`](../../.kiro/hooks/lint-on-save.json), PR 템플릿 [`pull_request_template.md`](../../.github/pull_request_template.md), (선택, 직접 생성 — 전체 내용은 [실습 ⑤ 4-1](./05-hooks.md)) `.kiro/steering/pr-workflow.md` |
| 06 | [실무 적용 FAQ](./06-실무적용-faq.md) | 위 `.kiro/` 설정 전체 |

> 💡 `.kiro/reports/`의 샘플 리포트는 실습 ③ 4절의 정답지 대조용입니다. 직접 실행하면 새 타임스탬프 파일이 같은 폴더에 추가됩니다.

## 과정 구성

- **기본 (00~02)**: 환경 준비 → Steering(공통 규칙) → Spec(명세 주도 개발)
- **핵심 (03)**: 커스텀 에이전트 직접 고쳐 보기 → 멀티에이전트 아키텍처 검토
- **실무 활용 (04~05)**: Skill로 버그 수정과 회귀 검증 → Hook 자동화
- **참고 (06)**: 실무 적용 가이드와 FAQ
- **개념 (선택)**: 실습을 마친 뒤 읽는 참고 문서 3편
  - [개념 ① Kiro 전체 구성 — 프롬프트·컨텍스트·하네스](../개념/01-kiro-전체-구성.md): 전체 구성도로 보는 기능의 층별 위치, 하네스 구성 요소와 검증 방법
  - [개념 ② Kiro 동작 원리 — 에이전트 루프](../개념/02-kiro-동작-원리.md): 프롬프트 한 번에 일어나는 6단계, 권한·외부 입력(prompt injection)·훅의 입출력·설정 범위·되돌리기
  - [개념 ③ 실습 범위 밖의 Kiro 기능](../개념/03-실습-범위-밖의-기능.md): 다루지 않은 기능(Bugfix Specs, `.kiroignore`, 체크포인트, MCP 등)과 익힐 순서

## 대상 프로젝트

- **백엔드**: Spring Boot 3.2.5 + MyBatis + MySQL (HR/근태 관리) — 소스 `src/main/java/com/aind/hr/`, 매퍼 `src/main/resources/mapper/`
- **프론트엔드**: React 19 + TypeScript + Vite SPA — `frontend/` (이미 구현되어 있으며, 실습 ②에서 이 결과물을 Spec으로 되짚어 봅니다)

## 처음 시작하는 분을 위한 안내

- 각 문서는 **목표 → 개념 → 따라 하기(복붙 가능한 명령/프롬프트) → 검증 → 체크리스트 → 흔한 에러** 순서로 구성됩니다.
- 코드 블록은 **그대로 복사해서 실행**할 수 있도록 작성했습니다. 실행 전 "어디서 실행하는지"(프로젝트 루트 / `frontend/` / Kiro 채팅)를 먼저 확인하세요.
- `> 💡` 는 실무 팁, `> ⚠️` 는 자주 틀리는 함정입니다.

## 공통 — "Kiro에 입력"이 무슨 뜻인가 (한 번만 읽어두기)

실습 문서에 "**Kiro 채팅에 입력**"이라고 나오면 아래를 뜻합니다. 실행 위치는 세 종류뿐입니다.

| 표기 | 어디서 실행하나 |
|------|-----------------|
| **Kiro 채팅에 입력** | Kiro의 채팅 입력창에 프롬프트를 붙여넣고 보냅니다 (IDE 우측 채팅 패널 또는 `kiro-cli chat --v3`) |
| **터미널 / 프로젝트 루트에서** | 운영체제 터미널에서 `aind-hr-project` 폴더 기준으로 실행 |
| **`frontend/`에서** | 터미널에서 `cd frontend` 후 실행 |

**채팅에 파일을 넣을 때** `#파일경로`를 쓰면 그 파일이 대화 컨텍스트에 포함됩니다. 예: `#frontend/src/api/employees.ts`.

**에이전트 전환** (실습 ③부터 필요):
- IDE: 채팅 입력창 하단의 에이전트 드롭다운 → 원하는 에이전트 선택
- CLI: `kiro-cli chat --v3 --agent <이름>` (예: `--agent sa-orchestrator`). 이 저장소의 에이전트는 V3 전용이라 `--v3`가 필요합니다.

> 💡 ③을 뺀 나머지 실습은 기본(Default) 에이전트로 진행합니다. 에이전트 전환은 ③에서만 다룹니다.

## 사용량을 아끼는 법

- **실습마다 새 대화로 시작하세요.** 앞 실습의 대화가 이어지면 매 요청마다 그 내용이 함께 전송됩니다.
- 프롬프트에 **파일이나 범위를 지정**하세요. 읽는 양이 줄어듭니다.
- 검증은 가능한 한 `curl`, `grep` 같은 **명령으로** 하세요. AI를 쓰지 않습니다.
- ③ SA Orchestrator는 기본이 샘플 리포트 읽기입니다. 직접 실행은 선택이며, 범위를 좁혀 요청하세요.
- **대화가 길어지면 `/compact`로 요약하세요.** 이전 내용이 요약되어 컨텍스트가 줄어듭니다.
- **Steering은 항상 필요한 것만 `inclusion: always`(기본값)로 두세요.** always 파일은 매 요청에 포함됩니다. 나머지는 `fileMatch`(특정 파일을 읽을 때만), `auto`(요청과 설명이 맞을 때만), `manual`(`#`로 지정할 때만)로 바꾸세요. ([실습 ①](./01-steering.md))
- **단순한 질문·수정에는 서브에이전트나 리뷰 오케스트레이터를 쓰지 마세요.** 에이전트마다 자기 컨텍스트를 읽으므로 비용이 커집니다.
- **린트·포맷 같은 반복 검증은 `command` 타입 Hook으로 하세요.** 모델을 호출하지 않습니다. `agent` 타입 Hook은 자주 발동하는 이벤트(저장 시마다 등)에 걸면 비용이 쌓입니다. 실습 ⑤의 훅은 결과를 채팅에서 보려고 `agent`를 쓰니, 실습이 끝나면 끄거나 `command` 버전으로 바꾸세요. ([실습 ⑤](./05-hooks.md))
- **작은 수정은 Spec 대신 일반 대화로 하세요.** Spec(요구사항 → 설계 → 태스크)은 토큰을 많이 씁니다.
- **출력이 긴 명령은 필요한 부분만 보이게 하세요.** 빌드 로그 같은 출력이 그대로 컨텍스트에 쌓입니다.

> 💡 어떤 습관이 사용량을 많이 쓰는지는 Kiro의 사용량 화면에서 확인하고 조정하는 것이 가장 정확합니다.

## 중간 실습부터 보는 경우

| 실습 | 전제 |
|------|------|
| ③ | 기본 경로(샘플 리포트 검증)는 백엔드 없이도 가능. ①의 Steering 규칙을 참고 |
| ④, ⑤ | 실습 ⓪의 백엔드 기동 + 초기 데이터 |

## 사전 지식

Kiro의 기능(Steering, Spec, Agent, Skill, Hook)이 처음이라면, 각 실습 문서의 "개념" 절에서 그 기능만 필요한 만큼 설명하므로 별도 선행 학습 없이 바로 시작할 수 있습니다.
