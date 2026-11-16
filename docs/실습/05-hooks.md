# 실습 ⑤. Hooks — 반복 작업 자동화

> **과정**: 실무 활용
> **난이도**: ★★☆☆☆
> **실습 목표**: Kiro가 프론트 파일을 저장할 때마다 **ESLint 자동 수정을 실행하고 결과를 채팅에 보고하는 훅**을 만든다. (선택) PR 준비 절차를 **슬래시 명령 Steering**(`/pr-workflow`)으로 만들어 필요할 때 실행한다.

---

## 0. 이 실습에서 배우는 것

- Hook이 무엇이고 **언제** 실행되는지 (트리거 → matcher → 액션)
- **Ask Kiro(`agent`) 훅**: 이벤트가 생기면 Kiro에게 지시문을 보내 결과를 채팅으로 받기
- `agent`와 `command` 액션의 차이, 그리고 "항상 자동으로"는 훅, "원할 때 한 번"은 슬래시 명령으로 나누는 기준

> 💡 **왜 Hook인가**: "코드를 고치면 lint 돌리기"처럼 반드시 해야 하는 일을 AI가 매번 기억하길 기대하면 결국 빠집니다. Steering은 **가이드라인**(Kiro가 대부분 따름)이고, Hook은 **규칙**(이벤트가 생기면 반드시 실행)입니다.

> 💡 **왜 lint-on-save인가**: Kiro 공식 문서의 대표 예시가 "TS 파일 저장 시 ESLint 실행"이고, 다른 AI 코딩 도구에서도 가장 많이 쓰는 훅이 "파일 수정 후 lint/format"입니다.

---

## 1. 개념

훅은 `.kiro/hooks/<이름>.json` 파일 하나입니다. 이번에 만들 훅은 이렇게 생겼습니다.

```json
{
  "version": "v1",
  "hooks": [
    {
      "name": "Lint on save (frontend)",
      "trigger": "PostFileSave",
      "matcher": "frontend/src/.*\\.(ts|tsx)$",
      "action": {
        "type": "agent",
        "prompt": "[Lint on save] 방금 frontend/src 의 파일을 저장했습니다. 프로젝트 루트에서 `cd frontend && npm run lint:fix` 를 실행하세요. 오류가 남으면 '린트 오류:'로 시작해 파일:행과 메시지를 채팅에 그대로 보여 주고, 사용자가 시킨 것이 아니면 고치지 마세요. 오류가 없으면 '린트 통과' 한 줄만 적으세요."
      }
    }
  ]
}
```

| 필드 | 뜻 |
|------|-----|
| `trigger` | **언제** 실행하나. `PostFileSave`는 **Kiro가** 파일을 저장·수정한 직후 |
| `matcher` | **어떤 파일**에 반응하나. 파일 이벤트는 경로 정규식. 여기서는 `frontend/src/` 아래 `.ts`, `.tsx`만 |
| `action.type` | **무엇을** 하나. `agent`(Ask Kiro)는 지시문을 Kiro에게 전달하고, `command`(Run Command)는 셸 명령을 직접 실행 |
| `action.prompt` | Kiro에게 보낼 지시문. Kiro는 채팅에 입력된 요청처럼 이 지시를 따릅니다 |

지시문은 세 가지를 정해 둡니다.

| 지시 | 이유 |
|------|------|
| `npm run lint:fix` 실행 | 자동으로 고칠 수 있는 것은 ESLint가 고침 |
| 오류는 "린트 오류:"로 그대로 보여 주기 | 결과가 **채팅에 눈으로 보임** |
| 시키지 않았으면 고치지 않기 | 훅이 사용자 몰래 코드를 바꾸지 않게 함 |

### `agent`와 `command` 비교

같은 lint를 `command` 액션으로도 만들 수 있습니다.

```json
"action": { "type": "command", "command": "cd frontend && npm run lint:fix 1>&2", "timeout": 60 }
```

| 항목 | `agent` (이 실습) | `command` |
|------|-------------------|-----------|
| 결과가 보이는 곳 | **채팅에 "린트 통과" / "린트 오류:"** | 실패할 때만 Kiro에게 전달됨 (오류 출력을 stderr로 돌려야 함) |
| AI 사용량 | 저장할 때마다 1회 호출 | 들지 않음 |
| 실행 환경 | Kiro가 평소처럼 명령 실행 | 별도의 비대화형 셸. `npm`을 못 찾을 수 있음 |
| 속도 | Kiro가 지시를 읽고 실행하는 만큼 느림 | 빠름 |

> 💡 **이 실습에서 `agent`를 쓰는 이유**: 훅이 실행되고 결과가 어떻게 나오는지 **채팅에서 바로 보이기** 때문입니다. 공식 Best practices는 정해진 명령(lint·format)은 `command`가 더 빠르고 크레딧을 쓰지 않는다고 권합니다. 실무에서 저장이 잦다면 위 `command` 버전으로 바꾸세요.

주요 트리거는 이렇습니다.

| 트리거 | 언제 | 많이 쓰는 예 |
|--------|------|--------------|
| `PostFileSave` / `PostFileCreate` / `PostFileDelete` | Kiro가 파일을 저장·생성·삭제할 때 (`matcher`로 경로 필터) | lint/format, 관련 파일 갱신 |
| `PreToolUse` / `PostToolUse` | Kiro가 도구를 쓰기 전/후 (`matcher`로 도구 필터: `write`, `shell` 등) | 민감 파일 수정 막기, 작업 기록 |
| `Stop` | Kiro가 한 턴의 응답을 마쳤을 때 | 컴파일·보안 점검 (매 턴 실행이라 무거움) |
| `PreTaskExec` / `PostTaskExec` | Spec 작업 시작 전/완료 후 | 작업 완료 후 테스트·타입 체크 |
| `SessionStart` / `UserPromptSubmit` | 세션 시작 / 프롬프트 전송 시 | 맥락 주입, 프롬프트 기록 |

> ⚠️ **Kiro가 저장할 때만 실행됩니다**: 사람이 편집기에서 직접 고치거나 터미널에서 실행한 명령에는 Kiro 훅이 돌지 않습니다.

> 💡 **수동 실행 훅은 없습니다**: 예전 IDE의 버튼(수동) 트리거 훅은 지금은 새로 만들 수 없습니다. 공식 문서는 원할 때 실행하는 작업을 `inclusion: manual` Steering, 즉 **슬래시 명령**으로 만들라고 안내합니다. 4절(선택)에서 만들어 봅니다.

---

## 2. 준비 — lint가 실행되는지 확인

프로젝트 루트 터미널에서 실행합니다.

```bash
cd frontend
npm install      # 처음 한 번 (실습 ⓪·②에서 했다면 생략)
npm run lint     # 오류 없이 끝나면 준비 끝
```

> 💡 `agent` 훅은 Kiro가 평소처럼 명령을 실행하므로, 터미널에서 `npm`이 되면 훅에서도 됩니다. `command` 버전으로 바꿀 때만 훅 전용 셸의 PATH를 확인해야 합니다(6절 참고).

---

## 3. 훅 만들고 동작 확인하기

### 3-1. 훅 만들기

IDE 탐색기의 **Agent Hooks** 섹션에서 `+` → **Ask Kiro to create a hook**을 누르거나, 채팅에 그대로 입력합니다.

```text
훅을 하나 만들어줘.
- 이름: Lint on save (frontend), 파일: .kiro/hooks/lint-on-save.json
- 트리거: PostFileSave, matcher: frontend/src/.*\.(ts|tsx)$
- 액션: agent (Ask Kiro)
- 지시문: 방금 frontend/src 의 파일을 저장했습니다. 프로젝트 루트에서 cd frontend && npm run lint:fix 를 실행하세요.
  오류가 남으면 '린트 오류:'로 시작해 파일:행과 메시지를 채팅에 그대로 보여 주고, 사용자가 시킨 것이 아니면 고치지 마세요.
  오류가 없으면 '린트 통과' 한 줄만 적으세요.
```

**기대 결과**: `.kiro/hooks/lint-on-save.json`이 생기고 내용이 1절의 JSON과 같습니다(지시문 앞의 `[Lint on save]` 표시는 없어도 됩니다). Agent Hooks 섹션에 훅이 보입니다.

> 💡 저장소에는 완성본 `.kiro/hooks/lint-on-save.json`이 이미 있습니다. 직접 만들어 보려면 먼저 이 파일을 지우고 시작하고, 시간이 없으면 완성본을 열어 1절과 비교만 해도 됩니다.

> ⚠️ 새로 만든 훅은 **다음 세션부터** 적용될 수 있습니다. 채팅 탭에서 **새 세션**을 연 뒤 다음 단계를 진행합니다.

### 3-2. 오류가 있을 때 채팅에 보이는지

새 세션에서 입력합니다.

```text
실습용이야. frontend/src/components/common/Spinner.tsx 의 Spinner 함수 첫 줄에
const hookTest = 1; 을 추가해줘. 다른 건 고치지 마.
```

**기대 결과**
1. Kiro가 파일을 저장하자마자 훅이 실행되고, Kiro가 `npm run lint:fix`를 실행합니다. 명령 실행 승인을 물으면 허용합니다.
2. `hookTest`는 쓰이지 않는 변수라 ESLint가 자동으로 고치지 못합니다. 채팅에 이렇게 보고됩니다(문구는 조금 다를 수 있음).

   ```text
   린트 오류:
   frontend/src/components/common/Spinner.tsx:8:9  'hookTest' is assigned a value but never used  (@typescript-eslint/no-unused-vars)
   ```

3. 지시문에 "시키지 않았으면 고치지 마세요"가 있으므로 Kiro는 보고만 하고 파일을 고치지 않습니다.

> 💡 사람이 `npm run lint`를 따로 돌리지 않아도, **Kiro가 저장한 순간** 문제가 채팅에 드러났습니다. 실제 작업에서는 이 보고를 보고 "고쳐줘"라고 이어서 요청하면 됩니다.

### 3-3. 문제가 없으면 한 줄로 끝나는지 (생략 가능)

```text
방금 추가한 const hookTest = 1; 줄을 지워서 원래대로 돌려줘.
```

**기대 결과**: 훅이 다시 실행되고, lint를 통과하므로 채팅에 **"린트 통과" 한 줄**만 나옵니다.

**되돌리기 확인**

```bash
git status --short frontend/src   # 아무것도 안 나오면 원래대로 돌아간 것
```

---

## 4. (선택) PR 준비를 슬래시 명령 Steering으로 만들기

PR 준비(format → lint → build → PR 본문 작성)는 **원할 때 한 번** 하는 일이라 훅이 아니라 슬래시 명령으로 만듭니다. `inclusion: manual` Steering은 채팅에서 `/<파일 이름>`으로 실행됩니다.

### 4-1. Steering 만들기

`.kiro/steering/pr-workflow.md`를 새로 만들고 아래 내용을 붙여 넣습니다.

````markdown
---
inclusion: manual
---

PR 준비를 위한 전체 워크플로를 시작합니다:

## Step 1: 코드 품질 체크 (frontend)
`frontend/` 폴더에서 차례로 실행하세요.
1. `npm run format` 실행
2. `npm run lint:fix` 실행
3. `npm run lint` 실행
4. `npm run build` 실행 : 오류가 발생해도 절대 수정하지 마세요. PR 내용과 별도로 안내하세요.
- 1~2단계에서 파일이 바뀌면 바뀐 파일 목록을 보고하세요.
- 각 명령은 한 번에 하나씩 따로 실행하고, 출력을 숨기지 마세요 (`-s`, `> /dev/null`, `;`나 `&&`로 여러 명령 묶기 금지).
- 명령마다 실행 직후 결과를 한 줄로 알려 주세요. 예: "format은 모든 파일이 unchanged로 깨끗합니다."
- Step 1이 끝나면 "점검 | 결과" 요약 표를 보여 주세요.

## Step 2: PR 템플릿 작성
- `git diff main...HEAD --stat`과 `git log --oneline main..HEAD`로 main 브랜치와 비교해 변경사항 분석
- `.github/pull_request_template.md` 기반으로 PR 내용 작성
- 검증 표에는 Step 1에서 실제로 실행한 결과만 적고, 실패하거나 실행하지 못한 항목은 그대로 적으세요.

## Step 3: 최종 확인
- ```markdown (작성된 PR 내용)``` 형식으로 제공
- 추가로 확인이 필요한 사항 안내
- PR 생성(`git push`, `gh pr create`)은 하지 말고, 제가 요청하면 그때 하세요.

모든 단계를 순차적으로 수행하고 결과를 보고해주세요.
````

> 💡 **각 명령을 따로 실행**하게 한 이유: 명령을 `&&`로 묶거나 출력을 숨기면 진행 상황이 보이지 않습니다. 하나씩 실행하면 채팅에서 단계별 로그와 결과를 바로 확인할 수 있습니다.

> 💡 Step 2는 저장소에 이미 있는 [`.github/pull_request_template.md`](../../.github/pull_request_template.md) 형식을 씁니다. 새로 만들 필요는 없습니다.

### 4-2. 실행하기

채팅에 입력합니다.

```text
/pr-workflow
```

명령 실행 승인을 물으면 허용합니다.

| 단계 | 하는 일 |
|------|---------|
| Step 1 코드 품질 체크 | `frontend/`에서 `format` → `lint:fix` → `lint` → `build`를 하나씩 실행하고 결과를 한 줄씩 보고, 마지막에 요약 표 |
| Step 2 PR 템플릿 작성 | `main`과 비교해 변경 분석 → `.github/pull_request_template.md` 형식으로 본문 작성 |
| Step 3 최종 확인 | PR 본문을 마크다운 블록으로 제공, 추가 확인 사항 안내 |

**기대 결과**: 명령마다 실행 로그와 한 줄 결과가 보이고, 마지막에 PR 본문이 마크다운 블록으로 나옵니다. **검증 표에는 실제로 실행한 결과만** 적혀 있어야 합니다.

> 💡 지시문에 "오류가 발생해도 절대 수정하지 마세요"와 "PR 생성은 요청하면 그때"가 들어 있어서, `/pr-workflow`는 **보고만** 하고 코드를 바꾸거나 PR을 올리지 않습니다.

> 💡 `format`·`lint:fix`가 파일을 바꾸면 그 변경은 사람이 확인하고 커밋합니다. 실습 후 되돌리려면 `git status`로 바뀐 파일을 확인한 뒤 `git checkout -- <파일>`.

---

## 5. 완료 체크리스트

- [ ] 훅 파일에서 `trigger`, `matcher`, `action.type`, `action.prompt`의 뜻을 설명할 수 있다
- [ ] `agent`와 `command` 액션의 차이(결과가 보이는 곳, AI 사용량)를 설명할 수 있다
- [ ] Kiro가 쓰이지 않는 변수를 넣었을 때, 채팅에 "린트 오류:"와 파일:행이 나왔다
- [ ] 오류가 없을 때는 "린트 통과" 한 줄만 나왔다
- [ ] 실습 중 바꾼 코드를 되돌렸다
- [ ] (선택) `/pr-workflow` Steering을 만들고, 단계별 로그와 PR 본문을 받았다

---

## 6. 흔한 에러 & 해결

| 증상 | 원인 | 해결 |
|------|------|------|
| 파일을 고쳤는데 "린트 통과/오류" 보고가 없음 | 훅을 만든 세션에서 바로 시험함 | 새 세션에서 다시 시험 |
| 내가 편집기에서 고쳤는데 훅이 안 돎 | 파일 훅은 **Kiro가** 저장할 때만 실행 | Kiro에게 수정을 요청 |
| 린트 오류를 Kiro가 마음대로 고침 | 지시문에서 "시키지 않았으면 고치지 마세요"가 빠짐 | 1절 JSON의 `prompt`와 비교 |
| 매번 명령 실행 승인을 물음 | Supervised 모드이거나 명령이 신뢰 목록에 없음 | 실습 중에는 허용. 자주 쓰면 `npm run lint:fix`를 신뢰 명령에 추가 |
| `eslint: command not found` / 모듈 없음 | `frontend/`에서 `npm install`을 안 함 | `cd frontend && npm install` |
| (`command` 버전) `npm: command not found` | 훅 전용 비대화형 셸의 PATH에 Node 경로가 없음 | `dirname "$(which npm)"`으로 폴더를 확인해 `~/.zshenv`의 PATH에 추가 |
| 다른 폴더 파일에도 훅이 돎 / 아예 안 돎 | `matcher` 정규식이 다름 | 1절 JSON의 `matcher`와 같은지 확인 (JSON 파일에서는 `.` 앞의 역슬래시를 두 번 씀) |
| 훅을 고친 뒤 Agent Hooks에서 사라짐 | JSON 문법이 깨짐 | 1절 JSON과 비교해 쉼표·따옴표 확인 |
| 저장할 때마다 사용량이 늘어남 | `agent` 훅은 실행마다 AI를 호출 | 실습이 끝나면 Agent Hooks에서 훅을 끄거나, 1절의 `command` 버전으로 바꿈 |
| (선택) `/pr-workflow`가 목록에 없음 | 파일 위치·이름이나 front-matter(`inclusion: manual`)가 다름 | `.kiro/steering/pr-workflow.md`와 첫 3줄 확인 |

---

## 7. 돌아보기

- **Hook = 항상 자동으로**, **슬래시 명령(manual Steering) = 원할 때 한 번**. 같은 lint라도 "Kiro가 고칠 때마다"는 훅, "PR 올리기 전 전체 점검"은 `/pr-workflow`입니다.
- `agent` 액션은 결과를 채팅에서 바로 볼 수 있지만 실행마다 AI를 씁니다. 저장처럼 자주 일어나는 이벤트에서 비용이 신경 쓰이면 `command` 액션으로 바꿉니다. 빠르고 크레딧이 들지 않습니다.
- 다른 프로젝트에서는 `matcher`(대상 경로)와 지시문의 lint 명령만 바꾸면 그대로 쓸 수 있습니다.
- 다음(⑥)에서는 이 모든 것을 **내 프로젝트에 이식**하는 방법과, 많이 쓰는 다른 훅 사례를 정리합니다.

---

이전 실습 ← [실습 ④ Skills](./04-skills.md) · 다음 실습 → [실습 ⑥ 실무 적용 가이드 및 FAQ](./06-실무적용-faq.md)
