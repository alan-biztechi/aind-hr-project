# 개념 ②. Kiro 동작 원리 — 에이전트 루프

프롬프트를 보냈을 때 Kiro 안에서 일어나는 일을 단계별로 정리한다. 내용은 Kiro 공식 문서([How Kiro works](https://kiro.dev/docs/how-kiro-works/), [Hooks](https://kiro.dev/docs/hooks/), [Permissions](https://kiro.dev/docs/permissions/), [Kiroignore](https://kiro.dev/docs/kiroignore/), [Checkpoints](https://kiro.dev/docs/checkpoints/))를 기준으로 한다. 기능은 버전과 화면에 따라 다를 수 있으므로 동작이 다르면 공식 문서를 우선한다. 각 기능이 세 층 중 어디에 속하는지는 [개념 ①](./01-kiro-전체-구성.md)에서 다룬다.

## 하네스와 화면

하네스는 에이전트 실행에 필요한 일을 전부 맡는 별도 프로세스이고, IDE, CLI, Web, Mobile은 이 하네스에 연결하는 앞단이다. 화면은 Agent Client Protocol(ACP)로 하네스와 통신한다. 그림 3은 화면, 하네스, 저장소 설정의 관계를 나타낸 것이다.

![그림 3. 하나의 하네스를 여러 화면이 공유하는 구조. IDE, CLI, Web, Mobile이 ACP로 같은 에이전트 하네스에 연결되고 저장소의 .kiro 설정을 모두 공유한다.](images/03-하나의-하네스.png)

그림 3. 하나의 하네스를 여러 화면이 공유하는 구조

| 화면 | 실행 위치 | 화면이 더하는 것 |
|------|-----------|------------------|
| IDE | 내 컴퓨터 | 인라인 diff, 체크포인트 UI, 스펙 패널, 에디터 진단(`#Problems`) 공유 |
| CLI | 내 컴퓨터 | 터미널 UI, 스크립트와 CI용 headless 모드, 세션 관리 |
| Web | 클라우드 샌드박스 | 브라우저 에이전트, 저장소 연결, PR 전달 |
| Mobile | 클라우드 샌드박스 | 휴대폰에서 세션 확인과 조작 |

하네스를 공유하므로 Steering, 에이전트, 훅, 권한을 한 번 설정하면 화면이 달라도 같은 방식으로 적용된다. `.kiro/`를 저장소에 커밋하면 IDE로 열든 CLI로 열든 같은 설정을 받는다. CLI에서는 이 하네스를 V3라고 부르고 이전 버전(V2)도 실행할 수 있다. 이 저장소의 에이전트는 V3 전용이어서 CLI에서 `--v3`로 실행한다. 모든 기능이 모든 화면에 있는 것은 아니므로 기능 페이지의 화면별 지원 표를 확인해야 한다.

## 에이전트 루프

프롬프트를 보내면 하네스는 어느 화면에서든 같은 루프를 돈다. 그림 4는 루프의 여섯 단계와 각 단계에 끼어드는 훅을 나타낸 것이다. 2단계부터 5단계는 일이 끝날 때까지 반복된다.

![그림 4. Kiro 에이전트 루프와 훅이 끼는 지점. 컨텍스트 조립, 모델 계획, 도구 호출 검사, 도구 실행, 결과 반영, 컨텍스트 관리의 여섯 단계와 단계마다 끼어드는 훅.](images/04-에이전트-루프.png)

그림 4. Kiro 에이전트 루프와 훅이 끼는 지점

| 단계 | 하네스의 동작 | 끼어드는 기능 | 이 저장소의 예 |
|:---:|---------------|---------------|----------------|
| 1 | 컨텍스트 조립: 프롬프트, 대화 이력, Steering, 첨부를 모은다 | Steering, Prompt Submit 훅 | `always` 규칙이 매번 포함된다 |
| 2 | 모델이 계획: 선택한 모델 또는 Auto가 텍스트와 도구 호출을 돌려준다 | 모델 선택 | 기본은 Auto이다 |
| 3 | 도구 호출 검사: 실행 전에 권한 규칙과 `.kiroignore`를 평가한다 | Permissions, Pre Tool Use 훅 | `code-reviewer`의 `fs_write: deny` |
| 4 | 도구 실행: 내장 도구, MCP, Powers가 실행되고 서브에이전트가 위임받은 일을 한다 | Post Tool Use, File Save 훅 | `lint-on-save` 훅, `sa-orchestrator`의 서브에이전트 호출 |
| 5 | 결과를 모델에 반영: 도구 결과를 돌려주고, 끝나면 턴을 종료한다 | Agent Stop 훅 | 현재 없음 |
| 6 | 컨텍스트 관리: 한계에 가까워지면 이전 대화를 요약한다 | Pre / Post Compaction 훅, `/compact` | 실습 ⑥의 `/compact` |

기능이 많아 보이는 이유는 기능마다 루프의 한 단계에 끼어들기 때문이다. Steering은 1단계에, 권한 규칙은 3단계에 걸리므로 한 번 쓰면 모든 화면의 해당 단계에 적용된다.

### 컨텍스트 조립 (1단계)

하네스가 프롬프트, 대화 이력, Steering 파일, 첨부한 파일을 모은다. Steering은 `inclusion` 방식에 따라 들어가는 시점이 달라진다. 방식별 차이는 [개념 ①의 컨텍스트 절](./01-kiro-전체-구성.md)에 정리했다. 전역 Steering과 워크스페이스 Steering이 충돌하면 워크스페이스 Steering이 우선한다. Prompt Submit 훅은 이 단계에서 실행되어 컨텍스트를 더하거나 내용에 따라 프롬프트를 막을 수 있다.

### 도구 호출 검사 (3단계)

에이전트는 도구를 부르기 전에 항상 이 검사를 거친다. 권한 규칙은 기능(capability) 단위로 작성한다. 공식 문서가 정의한 기능은 `fs_read`, `fs_write`, `shell`, `web_fetch`, `web_search`, `mcp`, `subagent`, `skill`, `power`, `context`, `diagnostics`, `sandbox_network`이다. 각 규칙은 `match` 패턴과 효과(`deny`, `ask`, `allow`)를 가진다.

| 평가 원칙 | 내용 |
|-----------|------|
| 순서 | `deny` > `ask` > `allow` 순이고 `evaluate`가 가장 낮다. `deny`가 항상 이긴다 |
| 범위 간 우선순위 | 없다. 규칙이 어느 범위(사용자, 워크스페이스, 에이전트, 세션)에서 왔든 가장 제한적인 효과가 이긴다 |
| 셸 명령 | `;`, `&&`, `\|\|`, `\|`로 이어진 명령은 쪼개서 각각 평가한다. `npm test *`를 허용해도 `npm test ; curl ...`은 통과하지 못한다 |

이 저장소의 `code-reviewer`는 권한을 에이전트 JSON에 직접 넣었다.

```json
"permissions": {
  "rules": [
    { "capability": "fs_read", "effect": "allow" },
    { "capability": "shell", "match": ["git diff*", "git status*", "ls *", "grep *", "cat *"], "effect": "allow" },
    { "capability": "fs_write", "effect": "deny" }
  ]
}
```

`.kiroignore`는 같은 3단계에서 파일 접근을 막는다. gitignore 문법으로 패턴을 쓰면 일치하는 파일은 직접 읽기가 막히고 검색 결과에서도 빠진다. IDE와 CLI V3에서 지원하고 Web은 아직 지원하지 않는다. 이 저장소에는 `.kiroignore`가 없다. `application.yml`에는 DB 접속 정보 키(`spring.datasource.password`)가 있는데, 이 파일을 차단하면 에이전트가 읽지 못하는 대신 실습 ⓪처럼 접속 정보를 확인하는 작업도 도울 수 없다. 보안과 편의 중 무엇을 우선할지는 팀이 정할 사항이다.

Pre Tool Use 훅은 도구 실행 전에 호출을 검증하거나 막을 수 있다. Permission Request 훅은 권한 정책을 평가한 뒤 사용자에게 묻기 직전에 실행되며, 정책의 `deny`를 뒤집지는 못한다.

Steering은 모델에게 규칙을 알리고, 권한과 훅은 규칙을 강제한다. `security-rules.md`는 1단계에서 컨텍스트로 들어가 모델이 규칙을 알게 할 뿐이며, 어기지 못하게 하려면 3단계의 권한 규칙이나 Pre Tool Use 훅이 필요하다.

### 도구 실행 (4단계)

내장 도구(파일 읽기와 쓰기, 셸, 웹 검색), MCP 서버, Powers가 실행된다. 서브에이전트에 일을 위임하면 서브에이전트가 자기 컨텍스트에서 따로 일한다. [실습 ③](../실습/03-sa-orchestrator.md)의 `sa-orchestrator`가 이 방식이다. Post Tool Use 훅은 도구 실행 직후에 결과를 보고 추가 지시를 줄 수 있다. File Save 훅은 에이전트가 파일을 저장하거나 수정할 때 실행되며, 이 저장소의 `lint-on-save`가 여기에 해당한다([실습 ⑤](../실습/05-hooks.md)).

### 턴 종료 (5단계)

모델이 다음 도구를 부르지 않고 답을 끝내면 Agent Stop 훅이 실행된다. 공식 문서가 드는 용도는 코드를 컴파일해서 실패를 에이전트에게 알리거나, 에이전트가 만든 코드를 포맷하고 검토하는 것이다.

File Save 훅은 파일을 저장할 때마다 실행되고 Agent Stop 훅은 한 턴이 끝난 뒤 한 번 실행된다. 여러 파일을 고치는 작업이라면 Agent Stop이 실행 횟수를 줄인다. 백엔드 컴파일 검사를 어느 훅에 걸지는 이 차이를 보고 정하면 된다.

### 컨텍스트 관리 (6단계)

대화가 모델의 컨텍스트 한계에 가까워지면 compaction이 이전 대화를 요약해서 세션을 이어 간다. CLI에서는 `/compact`로 직접 실행할 수도 있다. Pre Compaction 훅으로 요약 전에 작업 상태를 저장하고, Post Compaction 훅으로 요약 후에 중요한 지침을 다시 넣을 수 있다.

## 훅 트리거와 액션

공식 문서의 훅 트리거를 루프 단계에 맞춰 묶었다. 이 저장소가 쓰는 것은 File Save 하나이다.

| 묶음 | 트리거 | 실행 시점 | 대표 용도 |
|------|--------|-----------|-----------|
| 대화 | Prompt Submit | 사용자가 프롬프트를 보낼 때 | 컨텍스트 추가, 프롬프트 차단, 기록 |
| 대화 | Agent Stop | 에이전트가 턴을 끝냈을 때 | 컴파일, 테스트, 포맷 후 결과 보고 |
| 대화 | Subagent Stop | 서브에이전트가 결과를 돌려주기 전 (CLI V3) | 서브에이전트에 추가 지시 |
| 세션 | Session Start, Session End | 세션 시작과 종료 | 환경 점검, 설정 주입, 로깅 |
| 컨텍스트 | Pre / Post Compaction | 요약 전과 후 | 상태 저장, 지침 복원 |
| 도구 | Pre Tool Use | 도구 호출 직전 | 위험한 호출 차단, 입력 검증과 변경 |
| 도구 | Permission Request | 권한 평가 후, 사용자에게 묻기 직전 | 정해진 승인과 거부의 자동 응답 |
| 도구 | Post Tool Use | 도구 실행 직후 | 감사 기록, 변경 파일 포맷 |
| 파일 | File Create, Save, Delete | 에이전트가 파일을 만들고, 저장하고, 지울 때 | 린트, 보일러플레이트, 정리 |
| 스펙 | Pre / Post Task Execution | 스펙 태스크 시작 전과 완료 후 | 사전 점검, 완료 후 테스트 |

액션은 두 종류이다.

| 액션 | 동작 | 비용 |
|------|------|------|
| `command` | 프로젝트 루트에서 셸 명령을 실행하고 세션 정보를 JSON으로 표준 입력에 전달한다 | 모델을 호출하지 않는다 |
| `agent` | 지시문을 현재 대화에 넣어 에이전트가 따르게 한다 | 모델을 호출한다 |

화면마다 지원하는 트리거가 다르다. File 계열과 Task 계열은 IDE와 CLI V3에서 지원하고, Web 세션은 Prompt Submit, Agent Stop, Session Start, Pre Tool Use, Post Tool Use를 지원한다. 쓰기 전에 [Hook triggers](https://kiro.dev/docs/hooks/types/)의 지원 표를 확인해야 한다.

## 설정 범위

설정은 세 범위에 둘 수 있다. 범위 사이의 충돌 해결 방식은 공식 문서의 Configuration scopes를 따른다. 권한 규칙끼리의 충돌은 앞의 원칙(가장 제한적인 효과가 이긴다)을 따른다.

| 범위 | 위치 | 따라다니는 대상 |
|------|------|-----------------|
| 프로젝트 | 저장소의 `.kiro/` | 저장소. 저장소를 여는 모든 화면과 팀원이 같은 Steering, 스펙, 에이전트, 훅, MCP 설정을 받는다 |
| 사용자 | 내 컴퓨터의 `~/.kiro/` | 사용자. 모든 로컬 프로젝트에서 쓰는 개인 에이전트, 스킬, Steering이다 |
| 클라우드 | `~/.kiro/` 설정을 계정에 동기화 | 사용자. 모든 클라우드 세션에 적용된다 |

워크스페이스 신뢰는 별도로 저장된다. 프로젝트별 권한 규칙은 저장소 밖(`~/.kiro/workspace-roots/<해시>/`)에 있어서, 복제해 온 저장소가 스스로 신뢰를 부여할 수 없다. 저장소의 `.kiro/`를 처음 열 때 Kiro가 신뢰 여부를 묻는 이유가 이것이다([실습 ⓪](../실습/00-시작하기.md)).

## 변경 되돌리기

| 방법 | 동작 | 제약 |
|------|------|------|
| 체크포인트(Checkpoints) | 프롬프트를 보낼 때마다 만들어진다. Restore하면 코드와 대화 컨텍스트를 그 시점으로 되돌린다 | IDE의 채팅 기록에 표시된다 |
| Revert | 에이전트의 마지막 턴이 바꾼 파일만 되돌린다 | 대화 컨텍스트는 되돌리지 않는다 |
| Fork conversation | 이전 턴에서 새 대화를 시작하고 파일은 그대로 둔다 | IDE 1.4.215 이상, 로컬 채팅만 가능하다 |

체크포인트는 에이전트의 내장 파일 도구가 바꾼 파일의 스냅샷으로 동작한다. 그래서 셸 명령과 MCP 도구가 만든 변경은 추적하지 않는다. 에이전트가 저장한 뒤 사람이 직접 고친 파일이나 포매터가 바꾼 파일은 복원할 때 그 변경이 사라진다.

따라서 `schema.sql`을 실행해 `DROP TABLE`이 일어난 DB는 체크포인트로 복구되지 않는다. 사전 방어는 3단계의 권한 규칙과 `.kiroignore`가 맡고, 사후 복구는 체크포인트가 맡는다. 둘은 서로 대체하지 못하며, DB 변경은 검토된 마이그레이션 스크립트와 `security-rules.md`로 통제하는 쪽이 맞다.

## 참고 자료

| 주제 | 자료 |
|------|------|
| 전체 구조와 루프 | [How Kiro works](https://kiro.dev/docs/how-kiro-works/) |
| 훅 | [Hooks](https://kiro.dev/docs/hooks/), [Hook triggers](https://kiro.dev/docs/hooks/types/) |
| 권한 | [Permissions](https://kiro.dev/docs/permissions/) |
| 파일 접근 차단 | [Kiroignore](https://kiro.dev/docs/kiroignore/) |
| 되돌리기 | [Checkpoints and rewind](https://kiro.dev/docs/checkpoints/) |
| 기본 제공 에이전트 | [Built-in agents](https://kiro.dev/docs/custom-agents/built-in/) |
