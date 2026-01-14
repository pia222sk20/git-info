# GIT과 GitHub를 이용한 형상관리 실습 가이드

본 가이드는 [Git 공식 매뉴얼(Pro Git)](https://git-scm.com/book/ko/v2)을 기반으로 작성되었습니다.
실습은 Windows 환경(PowerShell/Git Bash)을 기준으로 하며, 2명의 사용자(팀원 A, 팀원 B)가 협업하는 시나리오를 포함합니다.

## 목차 (Curriculum)

### 1. [환경 설정 및 기초 (Setup & Basics)](./01_git_setup_basics.md)
   - Git 설치 및 초기 설정 (`git config`)
   - 로컬 저장소 만들기 (`git init`)
   - 파일 상태의 이해 (Lifecycle: Untracked -> Staged -> Committed)
   - 첫 번째 커밋 만들기 (`git add`, `git commit`)

### 2. [브랜치와 병합 (Branching & Merging)](./02_branch_merge.md)
   - 브랜치란? (`git branch`)
   - 브랜치 이동 및 생성 (`git switch`, `git checkout`)
   - 브랜치 병합 (`git merge`)
   - 충돌 해결 (Merge Conflict Resolution)

### 3. [원격 저장소와 협업 (Collaboration)](./03_collaboration.md) - 기초 협업
   - GitHub 저장소 생성 및 연동 (`git remote`)
   - ** [시나리오] ** 팀원 A와 팀원 B의 협업 시뮬레이션
   - 데이터 가져오기 및 보내기 (`git fetch`, `git pull`, `git push`)
   - 충돌 해결 시뮬레이션

### 4. [이슈 및 풀 리퀘스트 (Issues & Pull Requests)](./05_github_issues_pr.md) - 워크플로우
   - ** Issue **: 버그 리포트 및 작업 할당하기
   - ** Branch Strategy **: 이슈 번호 기반 브랜치 생성 (`issue-1-fix`)
   - ** Pull Request **: 코드 리뷰 요청 및 승인 절차
   - ** Merge **: PR 병합 및 이슈 자동 닫기 (`Resolve #1`)

### 5. [작업 되돌리기 (Undo & Rollback)](./04_undo_rollback.md)
   - 수정사항 되돌리기 (`git checkout`, `git restore`)
   - 스테이징 취소 (`git reset HEAD`)
   - 커밋 되돌리기 (`git reset`, `git revert`)
   - 실수로 지운 커밋 복구 (`git reflog`)

---
** Tip: ** 각 챕터의 실습을 순서대로 진행하며 직접 명령어를 입력해보시기 바랍니다.
