# 1. 환경 설정 및 기초 (Setup & Basics)

Git의 공식 가이드 [1. 시작하기](https://git-scm.com/book/ko/v2/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-Git-%EC%84%A4%EC%B9%98) 및 [2. Git의 기초](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EA%B8%B0%EC%B4%88-Git-%EC%A0%80%EC%9E%A5%EC%86%8C-%EB%A7%8C%EB%93%A4%EA%B8%B0)를 기반으로 합니다.

---

## 1.1 Git 최초 설정 (First-Time Setup)
Git을 설치한 후 가장 먼저 해야 할 일은 사용자 이름과 이메일 주소를 설정하는 것입니다. 이 정보는 모든 커밋에 포함됩니다.

```bash
# 사용자 이름 설정
git config --global user.name "Your Name"

# 이메일 설정 (GitHub 계정과 동일하게 설정 권장)
git config --global user.email "your_email@example.com"

# 설정 확인
git config --list
```

## 1.2 저장소 만들기 (Initializing a Repository)
프로젝트를 시작할 디렉토리를 만들고 Git 저장소로 초기화합니다.

```bash
# 실습 디렉토리 생성 및 이동
mkdir git_practice
cd git_practice

# Git 초기화 (현재 디렉토리를 Git이 관리하도록 설정)
git init
```
명령어를 실행하면 `.git`이라는 숨겨진 하위 디렉토리가 생성됩니다.

## 1.3 파일의 상태 (File Lifecycle)
Git은 파일을 크게 ** Tracked(관리 대상) **와 ** Untracked(관리 대상 아님) **로 나눕니다.
Tracked 파일은 다시 3가지 상태로 나뉩니다.
1. ** Committed **: 데이터가 로컬 데이터베이스에 안전하게 저장됨.
2. ** Modified **: 수정한 파일을 아직 로컬 데이터베이스에 커밋하지 않음.
3. ** Staged **: 현재 수정한 파일을 곧 커밋할 것이라고 표시함.

## 1.4 실습: 첫 번째 커밋 만들기

### 1) 파일 생성 (Modified/Untracked)
```bash
echo "Hello Git" > README.md
git status
# 결과: Untracked files: README.md
```

### 2) 파일을 Staging Area에 담기 (Staged)
```bash
git add README.md
git status
# 결과: Changes to be committed: new file: README.md
```

### 3) 커밋하기 (Committed)
```bash
git commit -m "First commit: Add README"
# 결과: [master (root-commit)] First commit: Add README
```
> ** 옵션 설명: **
> *   `-m "메시지"`: "message"의 약자입니다. 편집기를 열지 않고 커맨드라인에서 바로 커밋 메시지를 작성할 때 사용합니다.
> *   이 옵션 없이 `git commit`만 입력하면 vim이나 nano 같은 텍스트 편집기가 열립니다.

### 4) 변경 사항 확인 (`git log`)
```bash
git log
```
작성자, 날짜, 커밋 메시지를 확인할 수 있습니다.

---
[다음 챕터: 2. 브랜치와 병합](./02_branch_merge.md)
