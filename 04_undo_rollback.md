# 4. 작업 되돌리기 (Undo & Rollback)

실수했을 때 되돌리는 방법입니다. [2. Git의 기초 - 되돌리기](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EA%B8%B0%EC%B4%88-%EB%90%98%EB%8F%8C%EB%A6%AC%EA%B8%B0) 및 [7. Git 도구 - Reset 명확히 알고 가기](https://git-scm.com/book/ko/v2/Git-%EB%8F%84%EA%B5%AC-Reset-%EB%AA%85%ED%99%95%ED%9E%88-%EC%95%8C%EA%B3%A0-%EA%B0%80%EA%B8%B0)를 참고합니다.

---

## 4.1 수정한 파일 되돌리기 (Unmodify)
파일을 수정했는데, 커밋하기 싫고 그냥 지워버리고 싶을 때 사용합니다.

```bash
# 파일 망치기
echo "Bug code" >> main.py

# 되돌리기 (Git 2.23+ 권장)
git restore main.py
# (구버전: git checkout -- main.py)

cat main.py
# 결과: 원래 내용으로 복구됨
```

## 4.2 Staging Area 되돌리기 (Unstage)
`git add`를 실수로 했을 때, 다시 unstaged 상태로 내립니다.

```bash
git add main.py
# 아차, 아직 add하면 안되는데...

git restore --staged main.py
# (구버전: git reset HEAD main.py)
```

## 4.3 커밋 되돌리기: Reset vs Revert 

이미 커밋을 해버린 경우 두 가지 방법이 있습니다. ** 협업 시에는 반드시 구별해서 사용해야 합니다. **

### 1) Reset (과거로 강제 이동)
시간을 거꾸로 돌립니다. 이동한 시점 이후의 모든 역사는 ** 지워집니다 **.
*   ** 용도: ** 혼자 작업하는 `feature` 브랜치나, 아직 `push` 하지 않은 커밋을 수정할 때.
*   ** 위험: ** 이미 `push`한 커밋을 `reset` 하면 팀원들의 코드와 충돌이 발생합니다.

```bash
# 가장 최근 커밋 1개를 취소하고, 수정사항은 유지 (Mixed Reset)
git reset HEAD~1

# 가장 최근 커밋 1개를 취소하고, 모든 수정사항도 삭제 (Hard Reset)
git reset --hard HEAD~1
```

### 2) Revert (취소 커밋 생성)
실수를 만회하는 ** 새로운 커밋 **을 만듭니다. 기존 역사는 그대로 남습니다.
*   ** 용도: ** ** 이미 원격(GitHub)에 Push된 코드 **를 되돌릴 때.
*   ** 협업 규칙: ** 공동 작업 브랜치(`master` 등)에서는 반드시 `Revert`를 사용해야 합니다.

```bash
# 특정 커밋의 변경사항을 정반대로 뒤집는 커밋 생성
git revert <Commit-ID>
```

| 비교 | Reset | Revert |
| :--- | :--- | :--- |
| ** 방식 ** | 역사 삭제 (Delete History) | 역사 추가 (Append History) |
| ** 이후 상태 ** | 커밋이 아예 없던 시절로 이동 | "취소했습니다" 커밋이 생김 |
| ** 사용처 ** | 로컬 작업 (Push 전) | 협업 브랜치 (Push 후) |

---

## 4.4 시간 여행 (Checkout/Switch)
과거의 특정 시점으로 코드를 되돌려보고 싶지만, 현재 작업을 날리고 싶지는 않을 때 사용합니다.

### 1) Commit History 확인
```bash
git log --oneline
# 결과 예시:
# a1b2c3d (HEAD -> master) Add login feature
# 9876543 Update README
# 1234567 Initial commit
```

### 2) 특정 시점으로 이동
```bash
# 'Initial commit' 시점으로 이동
git checkout 1234567
# (Git 2.23+: git switch --detach 1234567)
```
이제 파일들을 열어보면 그 당시의 코드로 돌아가 있습니다.

### 3) 현재로 복귀
자유롭게 구경한 뒤 다시 현재로 돌아옵니다.
```bash
git switch master
```

---

## 4.5 원하는 커밋 검색 및 복구
커밋 ID를 모르고 "로그인 기능을 추가했던 때"로 돌아가고 싶다면?

### 1) 메시지로 커밋 검색 (`--grep`)
```bash
# "login"이라는 단어가 들어간 커밋 찾기
git log --grep="login"
# 결과:
# commit a1b2c3d...
#     Add login feature
```

### 2) 해당 내용으로 복구
위에서 찾은 커밋 ID(`a1b2c3d`)를 이용해 Reset하거나 Revert합니다.
```bash
# 그 시점으로 아예 돌아가기 (주의: 이후 작업 삭제됨)
git reset --hard a1b2c3d
```

---

## 4.6 삭제된 커밋 복구 (Reflog)
`reset --hard`로 지운 커밋도 일정 기간 동안은 복구할 수 있습니다.

```bash
git reflog
# 결과:
# 1a2b3c HEAD@{0}: reset: moving to HEAD~1
# 4d5e6f HEAD@{1}: commit: Wrong commit

git reset --hard 4d5e6f
# 지워진 'Wrong commit' 시점으로 복구
```
---
** 축하합니다! **
이제 기본적인 Git 형상관리부터 협업 워크플로우, 문제 해결까지 모두 학습하셨습니다.
