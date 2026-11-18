# 🔄 멀티 에이전트 협업 워크플로 & GitHub 운영 가이드

**OUTPOST ZERO (`zombi-servivior`)** 는 **기획(PM) · 디자인(Designer) · 개발(Developer)** 3개 AI 에이전트와 **사용자(Owner)** 가 정해진 순차 게이트(`Gate 1 → 4`)에 따라 협업하는 프로젝트입니다.

---

## 1. GitHub 기능 3종 한눈에 이해하기

| 도구 | 역할 | 어디서 보나요? |
| :--- | :--- | :--- |
| **📋 Projects (칸반 보드)** | 지금 각 이슈가 어느 단계에 있고 누가 맡았는지 카드로 확인 | 상단 `Projects` 탭 → [`OUTPOST ZERO — Multi-Agent Pipeline`](https://github.com/users/Reve1988/projects/1) |
| **🎯 Milestones (마일스톤)** | 버전(`v0.4.0`, `v0.5.0`)별 이슈 묶음과 **전체 달성률(%)** 확인 | `Issues` → [`Milestones`](https://github.com/Reve1988/zombi-servivior/milestones) |
| **📖 Wiki (위키)** | 기획 명세·로드맵·아트 기준을 웹에서 책장처럼 열람 | 상단 `Wiki` 탭 → 본 공간 |
| **📁 로컬 `share/` 폴더** | 실행형 HTML/Canvas 시안, SVG 원본, 검증 스크린샷 PNG 보관 (`.gitignore` 대상) | 로컬 저장소 `share/` |

> **왜 `share/`를 계속 함께 쓰나요?**
> GitHub Wiki는 마크다운 문서 전용이므로 디자이너가 만드는 **실행형 2.5D 복셀 HTML 시안**(`phase2-fortress-walls.html` 등)이나 개발자의 **전후 비교 캡처 PNG**는 로컬 `share/`에 보관하고, 위키에는 사람이 읽기 좋은 요약 기획서와 로드맵을 올립니다.

---

## 2. 칸반 보드 6단계 & 라벨 규약 (`v0.4.0+` 필수 게이트)

```text
[Gate 1] PM 기획 & 이슈화 → [Gate 2] Designer 시안 납품 → [Gate 3] Developer 구현 & PR → [Gate 4] 교차 검수 → Merge
```

| Project `Status` 컬럼 | 연동 이슈 라벨 | 의미 | 다음으로 넘기는 조건 |
| :--- | :--- | :--- | :--- |
| `⏸️ Hold (보류)` | `status:hold` (`#64748b`) | 차기 버전 또는 선행 조건 대기 (현재 `#50`) | 선행 버전 릴리스 완료 |
| `🎨 Gate 2: Design (시안 대기)` | `gate:2-design` (`#a855f7`) | 디자이너 시안·조형·SVG 제작 및 컨펌 대기 | `share/design/` 시안 납품 & 오너 컨펌 |
| `🛠️ Gate 3: Dev Ready (개발 대기)` | `gate:3-dev-ready` (`#0ea5e9`) | 기획+시안 확정 완료, 개발 착수 가능 | 개발자가 `.worktrees/` 생성 후 착수 |
| `⚙️ In Progress (개발 중)` | `gate:3-dev-ready` 유지 | 개발자가 코드 이식 및 PR 진행 중 | `develop` 타겟 PR 생성 + `share/dev/` 캡처 저장 |
| `🔍 Gate 4: QA (시각·밸런스 검수)` | `gate:4-qa` (`#f59e0b`) | `develop` 병합 후 디자이너 시각 QA · PM 밸런스 QA 대기 | Designer + PM 모두 `Pass` |
| `✅ Done (검수 완료)` | `status:merged-dev` (`#10b981`) | 모든 검수 통과 (`main` 릴리스 시 이슈 Close) | `release/vX.Y.Z` → `main` 머지 후 Close |

---

## 3. 역할별 권한 경계 (`Single Code Writer` 원칙)

| 구분 | PM (기획) | Designer (디자인) | Developer (개발) | Owner (사용자) |
| :--- | :---: | :---: | :---: | :---: |
| **인게임 코드(`index.html`, `css/`, `js/`)** | ❌ 금지 | ❌ 금지 | ✅ **단독 전담** | ✅ 가능 |
| **브랜치 / PR 생성 (`gh pr create`)** | ❌ 금지 | ❌ 금지 | ✅ **단독 전담 (`Closes #N`)** | ✅ 가능 |
| **이슈 생성 / 라벨 / 마일스톤 관리** | ✅ 전담 | ✅ 디자인 이슈 & 코멘트 | ⚪ PR 연동 코멘트 | ✅ 총괄 |
| **Wiki(`Home`/`Roadmap`/`Spec`) 갱신** | ✅ 전담 | ⚪ 아트 기준 보완 | ❌ 비개입 | ✅ 가능 |
| **최종 컨펌 & 머지 (`gh pr merge`)** | 스펙·밸런스 QA | 시각 QA | 구문·세이브 무결성 | ✅ **최종 Merge** |

---

## 4. 에이전트용 GitHub CLI 동기화 치트시트

이슈의 게이트 단계가 바뀔 때 담당 에이전트는 로컬 `share/STATUS.md`와 함께 GitHub 라벨 · Project `Status`도 맞춥니다.

```bash
# 1) 이슈 라벨·마일스톤 변경 (예: Gate 2 → Gate 3 전환)
gh issue edit 51 --repo Reve1988/zombi-servivior --remove-label "gate:2-design" --add-label "gate:3-dev-ready"

# 2) Project #1 카드 상태·담당 이동
gh project item-edit 1 --owner Reve1988 \
  --url "https://github.com/Reve1988/zombi-servivior/issues/51" \
  --field "Status" --value "🛠️ Gate 3: Dev Ready (개발 대기)"

gh project item-edit 1 --owner Reve1988 \
  --url "https://github.com/Reve1988/zombi-servivior/issues/51" \
  --field "담당 (Agent)" --value "Developer (개발)"
```
