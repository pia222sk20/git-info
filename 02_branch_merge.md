# 2. 브랜치와 병합 (Branching & Merging)

Git의 강력한 기능인 브랜치(Branch)를 다룹니다. [3. Git 브랜치](https://git-scm.com/book/ko/v2/Git-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EB%B8%8C%EB%9E%9C%EC%B9%98%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80) 챕터를 참조합니다.

---

## 2.1 브랜치란?
코드를 통째로 복사하고 독립적으로 개발 작업을 진행할 수 있게 해주는 기능입니다.

Git의 꽃, 브랜치(Branch)입니다! 메인 코드를 건드리지 않고, 새로운 기능을 마음껏 실험해볼 수 있는 '평행우주'를 만드는 방법입니다.

쉽게 말해 ** '세이브 포인트에서 갈라져 나온 또 다른 세계' ** 라고 할 수 있습니다.

Git의 브랜치는 매우 가볍기 때문에 순식간에 만들고 이동할 수 있습니다.

## 2.2 브랜치 관리하기

### 1) 브랜치 생성 (`feature-login`)
```bash
# feature-login 브랜치 생성
git branch feature-login

# 브랜치 목록 확인
git branch
# 결과:
#   feature-login
# * master
```
`*` 표시는 현재 작업 중인 브랜치를 의미합니다.

> ** 주의 (Important): **
> `git branch` 명령어로 만든 브랜치는 ** 내 컴퓨터(로컬)에만 존재 **합니다.
> GitHub(원격 저장소)에는 아직 이 브랜치가 없습니다. 원격에 반영하려면 `git push`를 해야 하며, 이는 ** 3장 **에서 다룹니다.

### 2) 브랜치 이동
```bash
# feature-login 브랜치로 이동
git switch feature-login
# (구버전 Git에서는 git checkout feature-login)
```

### 3) 브랜치에서 작업하기
```bash
echo "Login logic" > login.py
git add login.py
git commit -m "Add login feature"
```
이제 `feature-login` 브랜치는 `master`보다 1개의 커밋만큼 앞서갑니다.

## 2.3 브랜치 병합 (Merge)

작업이 끝났으니 `master` 브랜치에 내용을 합쳐봅시다.

```bash
# 1. master 브랜치로 복귀
git switch master

# 2. feature-login 내용을 master로 병합
git merge feature-login
# 결과: Updating ... Fast-forward
```
** Fast-forward **란 `master`가 갈라진 이후 별다른 변화가 없어, 단순히 `feature-login`의 위치로 포인터만 '빨리 감기' 했다는 뜻입니다.

## 2.4 충돌 해결 (Merge Conflict)
두 브랜치에서 ** 같은 파일의 같은 라인 **을 서로 다르게 수정하고 병합하면 충돌이 발생합니다.
충돌을 만들기 위해 인위적으로 ** "갈라지는 상황" **을 만들어보겠습니다.

### 1) 기초 작업 (Base)
먼저 충돌을 일으킬 파일을 만들고 커밋합니다.
```bash
# master 브랜치에서 진행
git switch master
echo "Base Code" > conflict.txt
git add conflict.txt
git commit -m "Base commit"
```

### 2) feature-conflict 브랜치에서 수정
```bash
# 브랜치 생성 및 이동
git switch -c feature-conflict

# 내용 수정 (Base Code -> Feature Code)
echo "Feature Code" > conflict.txt
git commit -a -m "Feature Work"
```
> ** 옵션 설명: **
> *   `git switch -c <이름>`: "create"의 약자입니다. 브랜치를 새로 ** 생성(create) **하면서 동시에 ** 이동(switch) **합니다.
> *   `git commit -a`: "all"의 약자입니다. `git add` 단계를 생략하고, 변경된 파일(Tracked state)을 자동으로 스테이징 후 커밋합니다. (단, 새로 만든 Untracked 파일은 포함되지 않음)

### 3) master 브랜치에서도 수정 (핵심!)
** 충돌을 만들기 위해 master 브랜치도 수정해야 합니다. **
```bash
# master로 복귀
git switch master

# 내용 수정 (Base Code -> Master Code) (같은 줄을 다르게 수정!)
echo "Master Code" > conflict.txt
git commit -a -m "Master Work"
```
이제 두 브랜치는 서로 다른 내용을 담고 있습니다.

### 4) 병합 및 충돌 확인
```bash
# master에서 feature-conflict를 병합
git merge feature-conflict
# 결과: CONFLICT (content): Merge conflict in conflict.txt
# Automatic merge failed; fix conflicts and then commit the result.
```
** Fast-forward **가 아니라 ** Conflict **가 발생했습니다!

### 5) 충돌 해결하기 (Resolve)
`conflict.txt` 파일을 열어보면 아래와 같이 표시됩니다.
```txt
<<<<<<< HEAD
Master Code
=======
Feature Code
>>>>>>> feature-conflict
```
원하는 내용으로 수정한 뒤 저장합니다. (예: 둘 다 남기기)
```txt
Master Code
Feature Code
```

```bash
# 충돌 해결 후 커밋 (Merge Commit)
git add conflict.txt
git commit
# (자동으로 생성된 커밋 메시지 저장 후 닫기)
```

---
[다음 챕터: 3. 원격 저장소와 협업](./03_collaboration.md)
