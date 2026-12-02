# OSS GitHub 최종제출본

---

## 01 - Repository

**개념:** 프로젝트의 소스 코드와 문서를 저장하고 관리하는 공간.

* 오픈소스 프로젝트에서는 개발자들이 하나의 저장소를 중심으로 **'코드를 공유'** 하고 **'변경 사항을 관리'** 한다.

### [화면 캡처 내용: 새 저장소를 생성하세요]
* 저장소에는 프로젝트 파일과 버전 기록이 포함되어 있습니다. 다른 곳에 프로젝트가 있나요? 저장소를 가져오세요.
* 필수 입력 항목에는 별표(*)가 표시되어 있습니다.
* **1 일반**
  * **소유자 *:** `빌로우류`
  * **저장소 이름 *:** `test0` (`test0`을 사용할 수 있습니다.)
  * *훌륭한 저장소 이름은 짧고 기억하기 쉽습니다. 예를 들어, 다음과 같은 이름은 어떨까요? 터보포트나이트?*
  * **설명:** (0/350자)
* **2 구성**
  * **표시 여부를 선택하세요 *** (이 저장소를 보고 커밋할 수 있는 사용자를 선택하세요.)
    * **공개:** 인터넷상의 누구든지 이 저장소를 볼 수 있습니다. 커밋 권한은 사용자가 직접 설정할 수 있습니다.
    * **비공개:** 이 저장소를 누가 보고 커밋할 수 있는지는 직접 선택할 수 있습니다.
  * **README 추가:** README 파일은 자세한 설명으로 사용할 수 있습니다.
  * **.gitignore를 추가하세요:** .gitignore 파일은 Git에게 추적하지 않을 파일을 알려줍니다. 무시할 파일을 참조하세요.
  * **라이선스 추가:** 라이선스는 다른 사람들이 여러분의 코드를 어떻게 사용할 수 있는지 설명합니다. 라이선스에 대하여 (`라이선스 없음`)
  * `[저장소 생성]`

---

## 02 - README 작성 및 Commit

* **README:** 프로젝트의 목적, 사용 방법을 안내하는 문서.
* **Commit:** 파일의 변경 사항을 하나의 기록으로 저장하는 기능. 이를 통해 개발자는 프로젝트의 수정 이력을 추적할 수 있다.

### [화면 캡처 내용: `test / README.md` in `main`]
```markdown
# test
# OSS GitHub Practice

GitHub의 주요 기능을 실습하기 위한 저장소입니다.

## Practice
- Repository 생성
- README 작성
- Commit 및 Branch
- Issue 등록
- Pull Request
```

---

## 03 - Issue 등록

* **Issue:** 프로젝트에서 발견된 버그, 개선 사항 및 작업 요청을 등록하는 기능.
* 개발자들은 Issue를 통해 문제를 공유하고 해결할 작업을 관리할 수 있다.

### [화면 캡처 내용: `README에 프로젝트 사용 안내 추가 #10`]
* **상태:** `Backlog` / `BillowRyu opened 1m ago` (`Owner`)
* **본문:**
  > 현재 README에는 프로젝트의 기본적인 목적만 설명되어 있습니다.
  >
  > 처음 참여하는 개발자가 쉽게 이해할 수 있도록 사용 방법과 참여 절차를 추가할 필요가 있습니다.
* **하단 메뉴:** `Create sub-issue`, `Add artifact`, `Add a comment` (`Write` / `Preview`), `Close issue`, `Comment`

---

## 04 - Branch 생성 및 파일 수정

* **Branch:** 기존 프로젝트의 기본 코드와 분리되어 독립적으로 작업할 수 있는 공간.
* 개발자는 새로운 기능을 추가, 문서 수정할 때 Branch를 활용하여 안정적인 기본 코드를 보호한다.

### [화면 캡처 내용: Diff 코드 변경 내역]
```diff
@@ -6,3 +6,4 @@
4. Commit으로 변경 사항을 저장.
5. Pull Request를 제출.
6. 검토 의견을 반영.
```

---

## 05 - Pull Request 생성

* **Pull Request:** 작업 브랜치에서 수정한 내용을 원본 브랜치에 반영하기 위해 요청하는 기능.
* 다른 개발자는 변경 사항을 검토하고 의견을 남길 수 있다.

### [화면 캡처 내용: 생성 후 화면 `Add contributing guide #2`]
* **상태:** `Open` — `BillowRyu wants to merge 2 commits into main from New-branch`
* **탭:** `Conversation 0` | `Commits 2` | `Checks 0` | `Files changed 1`
* **코멘트 (`BillowRyu commented now`):**
  > TEST.md 파일을 추가했습니다.
  >
  > 신규 참여자가 프로젝트의 작업 절차를 쉽게 이해할 수 있도록 작성했습니다.
  >
  > Closes #1
* **커밋 내역 (`BillowRyu added 2 commits 4 minutes ago`):**
  * `Create New branch` (Verified `8f32768`)
  * `Update New branch` (Verified `0730bc4`)
* **병합 상태:** `No conflicts with base branch` / `Merging can be performed automatically.` / `[Merge pull request]`

---

## 06 - Code Review 및 Merge

* **Code Review:** 다른 개발자가 변경된 코드를 검토하는 과정.
* **Merge:** 검토를 마친 변경 사항을 대상 브랜치에 통합하는 기능.
* 이를 통해 여러 개발자가 함께 작업하면서 코드 품질을 관리할 수 있다.

### [화면 캡처 내용 1: `Files changed` 화면]
* **변경 사항 (`+9`):**
```diff
@@ -0,0 +1,9 @@
+ # Contributing Guide
+
+ 1. 기존 Issue를 확인.
+ 2. 새로운 Branch를 생성.
+ 3. 필요한 내용을 수정.
+ 4. Commit으로 변경 사항을 저장.
+ 5. Pull Request를 제출.
+ 6. 검토 의견을 반영.
```
* **리뷰 코멘트 (`Comment on line R9`):**
  * `BillowRyu 6m ago (Owner)`: `Give me some ideas`
* **Finish your review 옵션:**
  * `Comment`: Submit general feedback without explicit approval.
  * `Approve`: Pull request authors can't approve their own pull requests.
  * `Request changes`: Pull request authors can't request changes on their own pull requests.

### [화면 캡처 내용 2: 리뷰 의견 또는 Merge 완료 화면]
* **제목:** `Add contributing guide #2`
* **상태:** `Merged` — `BillowRyu merged 2 commits into main from New-branch`
* **탭:** `Conversation 2` | `Commits 2` | `Checks 0` | `Files changed 1` (`+9`)
* **타임라인:**
  * `BillowRyu commented 17 minutes ago`: TEST.md 파일을 추가했습니다. 신규 참여자가 프로젝트의 작업 절차를 쉽게 이해할 수 있도록 작성했습니다. (`Closes #1`)
  * `BillowRyu added 2 commits 22 minutes ago`: `Create New branch` (`8f32768`), `Update New branch` (`0730bc4`)
  * `BillowRyu commented 9 minutes ago` / `BillowRyu left a comment` (`Owner` `Author` - **리뷰의견**): `Give me some ideas`
* **우측 사이드바:**
  * `Reviewers`: No reviews
  * `Assignees`: No one assign yourself
  * `Labels`: None yet
  * `Projects`: None yet
  * `Milestone`: No milestone
  * `Development`: Successfully merging this pull request may close these issues. (`README에 프로젝트 사용 안내 추가`)
  * `Notifications`: Unsubscribe (1 participant)

---

## 07. 실제 OSS 프로젝트에서 GitHub 활용

실제 오픈소스 프로젝트에서는 GitHub를 통해 소스 코드를 공개하고 개발자들의 참여를 관리한다.

* **README:** 프로젝트 목적과 사용 방법 안내
* **CONTRIBUTING.md:** 개발자의 참여 방법과 작업 규칙 안내
* **Issues:** 버그 및 개선 사항 공유
* **Pull Requests:** 개발자가 제안한 변경 사항 검토 및 반영

---

### ① 이슈(Issues)와 레이블(Labels)

* **이슈 (Issues):** 버그, 개선 요청, 새 기능 작업을 등록하고 담당자와 댓글로 해결 과정을 공유한다.
* **레이블 (Labels):** `Bug`, `Enhancement`, `Documentation` 등으로 이슈와 PR의 성격을 구분한다.
* **활용 평가:** 문제 내용과 작업 종류를 함께 볼 수 있어 업무 파악이 쉽다. 다만 팀에서 레이블 기준을 통일해야 한다.

#### [화면 캡처 내용: `BillowRyu / test` — `OSS 과제: GitHub 기능 활용 평가 정리 #4`]
* **상태:** `Backlog` / `BillowRyu opened 3h ago - with ChatGPT Codex Connector` (`Owner`)
* **본문:**
  > **목적**
  > OSS 프로젝트에서 GitHub 기능을 활용하는 방법과 장단점을 정리합니다.
  >
  > **확인 항목**
  > - [x] Issues: 개선 요청을 등록하고 해결 상태 확인
  > - [ ] Milestones: 여러 작업을 목표와 일정으로 묶기
  > - [x] Labels: Issue/PR의 종류 구분
  > - [x] Pull Requests: 변경 사항 제안과 검토 흐름 확인
  > - [ ] Wiki: 프로젝트 문서 공유
  > - [ ] Projects: 작업 상태와 진행 현황 관리
  >
  > ※ 체크 여부는 이 저장소에서 실제로 수행하거나 확인한 항목을 구분하기 위한 기록입니다. 아직 수행하지 않은 기능은 완료로 표시하지 않습니다.
* **우측 사이드바:**
  * `Assignees`: No one - Assign yourself
  * `Labels`: `documentation`, `enhancement` (BillowRyu added documentation enhancement 3h ago)
  * `Type`: No type
  * `Projects`: No projects
  * `Milestone`: No milestone

---

### ② 마일스톤(Milestones)

* **주요 기능:** 여러 Issue를 하나의 목표와 기한으로 묶어 프로젝트의 진행 상황을 관리한다.
* **실습 예시:** "OSS 기능 활용 실습" 마일스톤을 만들고 Issue `#4`를 연결한다.
* **활용 평가:** 작업을 개별 항목이 아닌 단계별 목표로 관리할 수 있다. 마감일과 연결된 Issue 상태를 계속 갱신해야 정확하다.

#### [화면 캡처 내용: Milestones 화면]
* **마일스톤 제목:** `OSS 기능 활용 실습`
* **상태:** `Open` | `Due by December 2, 2026` | `Last updated 1 minute ago`
* **설명:** GitHub 주요 기능 실습 및 활용 평가
* **진행률:** `0% complete` (`Open 1` `Closed 0`)
* **연결된 이슈:** `OSS 과제: GitHub 기능 활용 평가 정리` (`documentation`, `enhancement`) — `BillowRyu/test#4` `BillowRyu opened 3h ago` `OSS 기능 활용 실습`

---

### ③ 풀 리퀘스트(Pull Request)

* **주요 기능:** 작업 Branch에서 수정한 내용을 원본 Branch에 반영해 달라고 요청한다. `Files changed`에서 수정 내용을 비교하고 댓글로 의견을 주고받을 수 있다.
* **활용 평가:** 변경 이력과 검토 의견이 남아 협업에 유용하다. 실제 다른 개발자의 검토가 이루어져야 코드 품질을 높이는 효과를 얻을 수 있다.
* **캡처 분석:** PR `#2`는 `main`에 병합됐지만, `Reviewers`에는 `"No reviews"` 로 표시됨

*(※ 화면 캡처는 06장의 `Add contributing guide #2` Merged 화면 및 리뷰의견 `"Give me some ideas"` 강조 이미지와 동일)*

---

### ④ 위키(Wiki)

* **주요 기능:** 설치 방법, 개발 환경, 사용 설명서, 회의 규칙 등 프로젝트와 관련된 정보를 문서로 작성하고 공유한다.
* **활용 평가:** 프로젝트 정보를 한곳에 모아 새 팀원이 내용을 파악하기 쉽다. 다만 기능이나 절차가 바뀌면 문서도 함께 수정해야 한다.

#### [화면 캡처 내용: `BillowRyu / test` Wiki — `OSS GitHub 기능 실습`]
* `BillowRyu edited this page now. 1 revision`
* **프로젝트 소개**
  > GitHub의 협업 기능을 실습하기 위한 저장소입니다.
* **협업 규칙**
  > 1. 작업과 개선 사항은 Issue에 등록합니다.
  > 2. Label을 사용하여 작업 종류를 구분합니다.
  > 3. 새로운 작업은 Branch에서 진행합니다.
  > 4. 수정 사항은 Pull Request로 제출합니다.
  > 5. 변경 내용은 다른 팀원과 검토합니다.
* **Pages (2):** `Home` (`OSS GitHub 기능 실습` - 프로젝트 소개, 협업 규칙)
* **Clone this wiki locally:** `https://github.com/BillowRyu/test.wiki.git`

---

### ⑤ 프로젝트(Projects)

* **주요 기능:** Issue와 Pull Request를 표 또는 보드에 모아 `Todo`, `In Progress`, `Done` 등의 상태로 관리한다.
* **실습 예시:** Issue `#4`, PR `#3`, PR `#2`를 각각 진행 상태에 맞는 칸에 배치한다.
* **활용 평가:** 담당 업무와 전체 진행 상황을 한눈에 확인할 수 있다. 작업 상태를 제때 갱신해야 실제 상황과 일치한다.

#### [화면 캡처 내용: `BillowRyu / Projects / @BillowRyu's untitled project` — `OSS 기능 실습 관리`]
* **Todo (2)** *(This item hasn't been started)*
  * `test #4`: OSS 과제: GitHub 기능 활용 평가 정리
  * `test #5`: Issue #4
* **In Progress (1)** *(This is actively being worked on)*
  * `test #6`: PR#3
* **Done (1)** *(This has been completed)*
  * `test #7`: PR#2

---

### 실습을 통해 확인한 GitHub 협업 과정

* **01. 작업 등록 — Issue #4 (`OPEN`)**
  * 레이블: `documentation`, `enhancement`
  * `documentation`, `enhancement` 레이블을 적용해 작업의 성격을 구분했다.

* **02. 변경 내용 반영 — PR #2 (`MERGED`)**
  * 브랜치 흐름: `main` ← `New-branch`
  * 기여 안내 파일 변경 내용을 기본 브랜치에 병합

* **03. 추가 자료 제안 — PR #3 (`OPEN`)**
  * 문서 3개 추가
  * OSS 활용 자료와 기능 평가를 별도 Branch에서 제안

* **직접 사용한 기능:** `Repository` · `README` · `Commit` · `Issue` · `Label` · `Branch` · `Pull Request`
* **최종 정리:**
  > Issue는 해야 할 일을 기록하고, Label은 작업을 구분하며, Pull Request는 변경 내용을 비교하고 반영을 요청하는 데 사용된다.
  >
  > 실제 팀 협업에서는 여기에 다른 개발자의 검토까지 이어져야 한다.