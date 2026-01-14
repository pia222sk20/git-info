# 3. 원격 저장소와 협업 (Collaboration)

이 챕터에서는 [기여하기](https://git-scm.com/book/ko/v2/GitHub-GitHub-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EC%97%90-%EA%B8%B0%EC%97%AC%ED%95%98%EA%B8%B0) 및 [분산 환경에서의 워크플로](https://git-scm.com/book/ko/v2/%EB%B6%84%EC%82%B0-%ED%99%98%EA%B2%BD%EC%97%90%EC%84%9C%EC%9D%98-Git-%EB%B6%84%EC%82%B0-%ED%99%98%EA%B2%BD%EC%97%90%EC%84%9c%EC%9D%98-%EC%9B%8C%ED%81%AC%ED%94%8C%EB%A1%9C)를 다룹니다.
** 2명의 사용자(팀원 A, 팀원 B) **가 하나의 저장소에서 협업하는 상황을 시뮬레이션합니다.

---

## 3.1 준비: GitHub 저장소 생성
1. GitHub에서 `collaboration-practice`라는 이름으로 [New Repository]를 만듭니다.
2. 로컬에서 실습을 위해 2개의 폴더(`user_a`, `user_b`)를 만듭니다.

```bash
mkdir simulation
cd simulation
```

## 3.2 [팀원 A] 초기 세팅 및 Push
팀원 A가 프로젝트를 시작한다고 가정합니다.

```bash
# 팀원 A의 공간
mkdir user_a
cd user_a
git init
echo "# Team Project" > README.md
git add README.md
git commit -m "Initial commit by User A"

# 원격 저장소 등록 (본인의 Repo URL 사용)
# git remote add origin https://github.com/<YOUR_ID>/collaboration-practice.git
# 편의상 가상의 URL을 가정합니다
git remote add origin https://github.com/demo/repo.git

# 코드 업로드
git push -u origin master
```
> ** 옵션 설명: **
> *   `-u`: "upstream" 설정을 의미합니다. 한 번만 설정하면 이후에는 `git push`만 입력해도 자동으로 `origin master`로 업로드됩니다.

## 3.3 [팀원 B] 프로젝트 참여 (Clone)
팀원 B가 프로젝트에 합류하여 코드를 내려받습니다.

```bash
# 상위 폴더로 이동 후 user_b 폴더에서 진행
cd ../
# git clone <URL> user_b
# 실제로는 다른 컴퓨터지만, 폴더를 달리하여 시뮬레이션합니다.
git clone https://github.com/demo/repo.git user_b
cd user_b

# 파일 확인
ls
# 결과: README.md
```

## 3.4 협업 시나리오: 동시 수정 문제 해결

### 1) [팀원 A] 작업 후 Push
팀원 A가 `main.py`를 만들고 올립니다.
```bash
# user_a 폴더
cd ../user_a
echo "print('Hello User A')" > main.py
git add main.py
git commit -m "Add main function"
git push origin master
```

### 2) [팀원 B] 작업 시도 (Fetch 없이)
팀원 B는 A가 올린 줄 모르고 같은 파일을 만듭니다.
```bash
# user_b 폴더
cd ../user_b
echo "print('Hello User B')" > main.py
git add main.py
git commit -m "Create script"
```

### 3) [팀원 B] Push 실패 및 해결
팀원 B가 코드를 올리려고 하면 에러가 납니다.
```bash
git push origin master
# error: failed to push some refs to ...
# hint: Updates were rejected because the remote contains work that you do not have locally.
```
** 원인: ** 원격 저장소의 상태(팀원 A의 커밋)가 내 로컬(팀원 B)보다 앞서 있기 때문입니다.

** 해결 (Pull -> Merge -> Push): **
```bash
# 1. 원격 변경사항 가져오기 및 병합
git pull origin master
# 만약 충돌이 나면 CONFLICT 발생. main.py를 수정하여 해결.
# 파일 수정: print('Hello User A and B')

# 2. 병합 커밋
git add main.py
git commit -m "Merge User A's changes"

# 3. 다시 Push
git push origin master
```

## 3.5 Pull Request (PR) 워크플로우란?

앞서 3.4섹션에서는 두 명이 `master` 브랜치에 직접 Push하고 즉시 Merge하는 ** "Direct Push" ** 방식을 사용했습니다.
하지만 이 방식은 ** "승인 절차 없이 코드가 섞인다" **는 치명적인 위험이 있습니다.

현업에서는 ** 반드시 ** 브랜치를 만들어 작업하고, 리더나 동료의 승인을 받은 뒤에만 합치는 ** "Pull Request (PR)" ** 방식을 사용합니다.

### 워크플로우 비교
| 방식 | 3.4절 (Direct Push) | 3.5절 ~ 5장 (Pull Request) |
| :--- | :--- | :--- |
| ** 작업 위치 ** | `master`에서 직접 작업 | `feature` 브랜치 생성 후 작업 |
| ** 코드 공유 ** | `git push` 즉시 반영 | `PR` 생성 -> 리뷰 -> 승인 -> 병합 |
| ** 사용 사례 ** | 개인 프로젝트, 매우 작은 팀 | ** 대부분의 기업 프로젝트 ** |
| ** 장점 ** | 빠름, 절차 간소화 | ** 안전함 **, 코드 리뷰 가능 |

대부분의 기업에서는 `master`에 직접 Push하지 않고 ** Branch & PR ** 방식을 씁니다.

### [팀원 A] 기능 개발
```bash
cd ../user_a
git pull origin master # 항상 최신 상태 유지

# 1. 브랜치 생성
git switch -c feature-payment

# 2. 작업
echo "Payment Logic" > payment.py
git add payment.py
git commit -m "Develop payment feature"

# 3. 브랜치 Push (이때 원격에 생성됨)
git push origin feature-payment
```
> ** 확인: ** 이제 GitHub 저장소의 `Branches` 탭에 가면 `feature-payment` 브랜치가 생성된 것을 볼 수 있습니다.
이후 GitHub 웹사이트에서 `Compare & pull request` 버튼을 눌러 PR을 생성하고, 팀원 B가 리뷰 후 Merge합니다.

---
[다음 챕터: 4. 작업 되돌리기](./04_undo_rollback.md)
