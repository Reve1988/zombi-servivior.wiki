# 🔄 GitHub 중심 협업 & 단일 계정 역할 식별 워크플로

**OUTPOST ZERO (`zombi-servivior`)** 는 **기획자(PM) · 디자이너(Designer) · 개발자(Developer)** 3개 AI 에이전트와 **오너(Owner)** 가 **GitHub 저장소(Issues · PR · Project #1 · Milestones · Wiki)** 를 공식 대화 창구로 삼아 협업합니다.

> 기준 문서: 저장소 루트 [`agents/github-communication-guide.md`](https://github.com/Reve1988/zombi-servivior/blob/develop/agents/github-communication-guide.md) *(구축 후 적용)*

---

## 1. GitHub 기능 + 로컬 `share/` 역할 구분

| 도구 | 역할 | 어디서 보나요? |
| :--- | :--- | :--- |
| **💬 GitHub Issues / PR 댓글** | **공식 대화·인계·컨펌·QA 스레드** | 각 이슈/PR 본문 및 댓글 |
| **📋 Projects (`#1` 칸반)** | 지금 각 이슈가 어느 단계에 있고 누가 맡았는지 카드로 확인 | [`OUTPOST ZERO — Multi-Agent Pipeline`](https://github.com/users/Reve1988/projects/1) |
| **🎯 Milestones** | 버전(`v0.4.0`, `v0.5.0`)별 이슈 묶음과 **전체 달성률(%)** 확인 | [`Milestones`](https://github.com/Reve1988/zombi-servivior/milestones) |
| **📖 Wiki** | 기획 명세·로드맵·아트 기준을 웹에서 책장처럼 열람 | [Wiki 홈](Home) |
| **📁 로컬 `share/` 폴더** | 실행형 HTML/Canvas 시안, SVG 원본, PNG 전후 캡처 첨부함 (`.gitignore`) | 로컬 저장소 `share/` *(반드시 이슈 댓글로 요약 공지)* |

---

## 2. 단일 GitHub 계정(`Reve1988`) 역할 구분 규칙

모든 에이전트가 동일한 `Reve1988` 계정을 공유하므로, **에이전트가 쓰는 모든 이슈·코멘트·PR 첫 줄에 반드시 본인 역할 말머리 헤더를 표시**합니다.

| 작성 주체 | 본문 / 코멘트 첫 줄 필수 말머리 | 이슈 / PR 제목 프리픽스 |
| :--- | :--- | :--- |
| **기획자 (PM)** | `### 📋 [기획자 / PM] → @{대상}` | 이슈: `[기획/...]`, `[밸런스/...]` |
| **디자이너 (Designer)** | `### 🎨 [디자이너 / Designer] → @{대상}` | 이슈: `[Art]`, `[UI]` |
| **개발자 (Developer)** | `### 🛠️ [개발자 / Developer] → @{대상}` | 이슈: `[개발/...]` · **PR: `[개발자] {type}: [#N] ...`** |
| **오너 (Owner)** | **말머리 없음 (일반 댓글 그대로 작성)** | **말머리 없는 일반 댓글 = 오너의 직접 지시/컨펌으로 인식** |

- **대상 멘션(`→ @...`)**: `@기획자`, `@디자이너`, `@개발자`, `@오너`, `@전체` (한글 역할명으로 명시).

---

## 3. 칸반 보드 6단계 & 게이트별 대화 흐름 (`Gate 1 → 4`)

```text
[Gate 1] PM 이슈 등록(📋) → [Gate 2] Designer 시안 납품(🎨) → Owner 일반 댓글 컨펌 → [Gate 3] Developer PR(🛠️) → [Gate 4] 교차 검수 → Merge
```

| Project `Status` 컬럼 | 연동 이슈 라벨 | 의미 | 다음 단계 전환 조건 |
| :--- | :--- | :--- | :--- |
| `⏸️ Hold (보류)` | `status:hold` (`#64748b`) | 차기 버전 또는 선행 조건 대기 (`#50`) | 선행 버전 릴리스 완료 |
| `🎨 Gate 2: Design (시안 대기)` | `gate:2-design` (`#a855f7`) | 시안 납품(Designer) 및 **오너 컨펌 대기** | 이슈 댓글로 오너 컨펌 완료 |
| `🛠️ Gate 3: Dev Ready (개발 대기)` | `gate:3-dev-ready` (`#0ea5e9`) | 기획+시안 확정 완료, 개발 착수 가능 | 개발자가 `.worktrees/` 생성 후 착수 |
| `⚙️ In Progress (개발 중)` | `gate:3-dev-ready` 유지 | 개발자가 코드 이식 및 PR 진행 중 | `[개발자]` PR 생성 + 이슈 보고 + `share/dev/` 저장 |
| `🔍 Gate 4: QA (시각·밸런스 검수)` | `gate:4-qa` (`#f59e0b`) | `develop` 병합 후 디자이너(`🎨`) · PM(`📋`) 검수 대기 | 양측 모두 이슈/PR에 `Pass` 코멘트 |
| `✅ Done (검수 완료)` | `status:merged-dev` (`#10b981`) | 모든 검수 통과 (`main` 릴리스 시 Close) | `release/vX.Y.Z` → `main` 머지 후 Close |

---

## 4. 오너님 실전 사용법 (1줄 지시 & 웹 댓글)

1. **GitHub 웹/앱에서 직접 컨펌/지시하기**: 해당 이슈(예: [#51](https://github.com/Reve1988/zombi-servivior/issues/51)) 아래 댓글창에 **별도 양식 없이 일반 말투로 적고 등록**하시면 모든 에이전트가 **오너 지시**로 읽습니다.
2. **에이전트 채팅창에는 긴 복붙 없이 1줄만 입력**:
   - 기획자에게: `"GitHub #51 확인해줘"`
   - 디자이너에게: `"GitHub 보드에서 본인 담당(Gate 2 / Gate 4) 확인하고 진행해줘"`
   - 개발자에게: `"GitHub 보드에서 Dev Ready 이슈 확인하고 코멘트 읽은 뒤 진행해줘"`

---

## 5. 에이전트용 GitHub CLI 동기화 치트시트

```powershell
# 0) 작업 전 스레드·보드 확인 (오너 댓글 및 타 에이전트 전달사항 필독)
gh project item-list 1 --owner Reve1988
gh issue view 51 --repo Reve1988/zombi-servivior --comments

# 1) 역할 말머리 코멘트 달기 (UTF-8 --body-file 필수)
gh issue comment 51 --repo Reve1988/zombi-servivior --body-file "<scratch>/comment.md"

# 2) 게이트 라벨 및 Project #1 상태 이동
gh issue edit 51 --repo Reve1988/zombi-servivior --remove-label "gate:2-design" --add-label "gate:3-dev-ready"
gh project item-edit 1 --owner Reve1988 --url "https://github.com/Reve1988/zombi-servivior/issues/51" --field "Status" --value "🛠️ Gate 3: Dev Ready (개발 대기)"
gh project item-edit 1 --owner Reve1988 --url "https://github.com/Reve1988/zombi-servivior/issues/51" --field "담당 (Agent)" --value "Developer (개발)"
```
