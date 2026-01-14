# 5. 이슈 및 풀 리퀘스트 (Issues & Pull Requests)

GitHub의 핵심 기능인 ** Issue(이슈) **와 ** Pull Request(PR) **를 활용하여 체계적으로 협업하는 방법을 다룹니다.
이 실습은 앞선 챕터의 '팀원 A'와 '팀원 B'가 계속해서 협업하는 시나리오입니다.

---

## 5.1 이슈 (Issue) 만들기
이슈는 해야 할 일(Task), 버그 신고, 기능 제안 등을 기록하고 추적하는 게시판입니다.

### [시나리오] 버그 발견
** 팀원 A **가 프로젝트를 테스트하던 중 로그인 기능에 문제가 있음을 발견했습니다.

1. GitHub 저장소 상단 메뉴에서 ** [Issues] ** 탭 클릭
2. ** [New issue] ** 버튼 클릭
3. 내용 작성:
   - ** Title **: 로그인 페이지 오타 수정
   - ** Comment **: `login.py` 파일에 오타가 있어 수정이 필요합니다.
   - ** Assignees **: (오른쪽 사이드바) `팀원 B`를 담당자로 지정 (팀원 B가 없다면 본인 지정)
   - ** Labels **: `bug` 라벨 선택
4. ** [Submit new issue] ** 클릭하여 생성

이제 ** 이슈 번호(예: #1) **가 생성되었습니다.

## 5.2 이슈 기반 작업 (Branching)
** 팀원 B **는 할당받은 이슈 #1을 해결하기 위해 작업을 시작합니다.

```bash
# user_b 폴더
cd user_b
git pull origin master  # 최신 상태 동기화

# 이슈 번호를 포함한 브랜치 생성 (Best Practice)
# 형식: issue-#번호-설명
git switch -c issue-1-fix-typo
```

### 코드 수정
`login.py` (또는 임의의 파일)를 수정합니다.
```bash
echo "Login Fixed" > login.py
git add login.py
git commit -m "Fix typo in login.py (Resolve #1)"
```
> ** Tip: ** 커밋 메시지에 `Resolve #1` 또는 `Fix #1`을 적으면, 나중에 PR이 머지될 때 이슈가 자동으로 닫힙니다.

### 원격 저장소로 Push
```bash
git push origin issue-1-fix-typo
git push origin issue-1-fix-typo
```

> ** Tip: ** 명령어 실행 후 "Create a pull request..." 라는 링크가 터미널에 뜰 수 있습니다.
> GitHub 웹페이지에 접속하여 `issue-1-fix-typo` 브랜치가 떴는지 확인하세요.

## 5.3 풀 리퀘스트 (Pull Request) 작성
코드를 수정했으니, 관리자(팀원 A)에게 "내 코드를 검토하고 합쳐주세요"라고 요청합니다.

1. GitHub 저장소로 이동하면 "issue-1-fix-typo had recent pushes"라는 알림과 함께 ** [Compare & pull request] ** 버튼이 보입니다. 클릭합니다.
2. ** PR 작성 화면 **:
   - ** Title **: 로그인 페이지 오타 수정 (#1)
   - ** Description **: 이슈 #1에 대한 수정사항입니다. 오타를 바로잡았습니다.
   - ** Reviewers **: (오른쪽 사이드바) `팀원 A`를 리뷰어로 지정
3. ** [Create pull request] ** 클릭

## 5.4 상세 코드 리뷰 시나리오 (Advanced Scenarios)

현업에서 발생하는 다양한 리뷰 상황을 실습해봅시다.

### 상황 A: 코드 리뷰 및 승인 (Approve)
** [리뷰어: 팀원 A] **
1. ** [Files changed] ** 탭에서 코드를 한 줄씩 확인합니다.
2. 잘 작성된 코드 라인 옆의 `+` 버튼을 눌러 "좋네요!" 같은 칭찬 코멘트를 답니다.
3. 우측 상단 ** [Review changes] ** 버튼 클릭.
4. ** Approve (승인) ** 선택 후 Submit.
5. 승인된 PR은 ** [Merge pull request] ** 버튼이 녹색으로 활성화됩니다. 클릭하여 병합합니다.

### 상황 B: 수정 요청 (Request Changes)
** [리뷰어: 팀원 A] **
1. 코드에 오타나 로직 오류가 보이면 해당 라인 `+` 버튼 클릭.
2. "여기에 오타가 있네요, 수정 부탁드립니다." 적고 ** Start a review **.
3. ** [Review changes] ** -> ** Request changes (수정 요청) ** 선택 후 Submit.
4. 이제 PR은 "Changes requested" 상태가 되며 병합할 수 없습니다.

** [작성자: 팀원 B] **
1. 피드백을 확인하고 로컬에서 코드를 수정합니다.
2. `git add`, `git commit`, `git push`를 합니다. (새로운 PR을 만들 필요 없으며, 기존 PR에 커밋이 추가됩니다)
3. GitHub에서 "I fixed it" 등의 댓글을 남기고 우측 사이드바의 ** Re-request review **를 클릭합니다.

### 상황 C: 충돌 발생 (Conflict)
만약 PR을 올렸는데 `master` 브랜치가 그새 변해서 충돌이 난 경우, ** "This branch has conflicts that must be resolved" ** 메시지가 뜹니다.
1. ** [Resolve conflicts] ** 버튼을 눌러 웹에서 직접 수정하거나,
2. 로컬에서 `git pull origin master` 후 `git merge master`로 충돌을 해결하고 다시 Push합니다.

## 5.5 병합 및 이슈 종료
** [리뷰어: 팀원 A] **
1. 모든 수정이 완료되고 승인(Approve)했다면, ** [Merge pull request] ** -> ** [Confirm merge] ** 클릭.
2. 병합이 완료되면 이슈(#1)도 자동으로 `Closed` 처리된 것을 확인할 수 있습니다.

## 5.5 로컬 동기화 및 브랜치 정리
작업이 끝났으므로 두 팀원 모두 최신 상태인 `master`로 업데이트합니다.

```bash
# 팀원 B
git switch master
git pull origin master
git branch -d issue-1-fix-typo  # 다 쓴 브랜치 삭제
```

---
** 완료! **
이제 여러분은 오픈소스 프로젝트나 기업에서 사용하는 표준 협업 워크플로우(Github Flow)를 마스터했습니다.
