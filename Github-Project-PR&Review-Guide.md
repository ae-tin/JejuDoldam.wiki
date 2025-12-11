# Git PR Review 가이드

## ✅ 전체 Flow 요약

```
# 0. requirements.txt 설치 (이미 한번 진행했었다면 하지 않아도 괜찮음)
pip install -r requirements.txt

# 1. 최신 상태 업데이트
git pull origin develop

# 2. 브랜치 업데이트
git fetch origin

# 2.1 브랜치 확인 (해도 되고 안해도 됨)
git branch -a

# 3. 테스트용 브랜치 생성 및 이동
git switch -c {테스트용 브랜치 이름} {테스트할 브랜치 이름}

# 예시:  git switch -c pr-100 origin/feature/100-check

# 4. 요청사항 확인 

# 5. 확인 후 테스트용 브랜치 삭제
git switch develop
git branch -D pr-100

# 6. 요청사항 정상 확인 후 merge commit 작성 형식
merge: {해당 브랜치 이름(이슈번호 앞에 # 붙여야 함)} -> develop

# 예시: merge: feature/#99-example -> develop

---

```

## 다른 방법 (종민님 Discussion)

# 🧩 팀원이 올린 Pull Request를 로컬에서 실행하는 방법 (develop 기준)

---

## 1️⃣ 프로젝트 폴더로 이동

## 2️⃣ 원격 저장소(remote) 확인
```bash
git remote -v
```
✅ `origin` 항목이 보여야 합니다.  
예시:
```
origin  https://github.com/Finbot-Team/finbot-backend.git (fetch)
```

---

## 3️⃣ 원격 저장소 최신화
```bash
git fetch origin
```
> 브랜치 및 PR 정보를 최신 상태로 갱신합니다.

---

## 4️⃣ 팀원의 Pull Request 가져오기
```bash
git fetch origin pull/23/head:pr-23
```
- PR 번호가 `23`인 코드를 `pr-23` 이라는 로컬 브랜치로 가져옵니다.  
- 번호는 실제 Pull Request 번호로 변경하세요.

---

## 5️⃣ 해당 PR 브랜치로 전환
```bash
git checkout pr-23
```
> 이제 팀원이 올린 PR의 코드 상태로 전환되었습니다.

---

## 6️⃣ 가상환경 활성화
```bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

---

## 7️⃣ 의존성 설치
```bash
pip install -r requirements.txt
```
> 팀원이 새로운 패키지를 추가했을 수 있으므로 항상 재설치해 주세요.

---

## 8️⃣ 환경 변수 설정 (.env)
```bash
cp .env.sample .env
```
> `.env` 파일이 없다면 샘플 파일을 복사하고,  
> `DEBUG`, `DATABASE_URL`, `SECRET_KEY` 등을 필요에 맞게 수정합니다.

---

## 9️⃣ DB 마이그레이션 적용
```bash
python manage.py migrate
```

---

## 🔟 서버 실행 (테스트)
```bash
python manage.py runserver
```
> 브라우저에서 [http://127.0.0.1:8000/](http://127.0.0.1:8000/) 로 접속하여 정상 작동을 확인하세요.

---

## 🧹 테스트 종료 후 정리
테스트가 끝나면 `develop` 브랜치로 돌아가고, 임시 브랜치를 삭제합니다.

```bash
git checkout develop
git branch -D pr-23
```

---

## ✅ 요약 표

| 단계 | 내용 |
|------|------|
| 1 | 프로젝트 폴더로 이동 |
| 2 | 원격 저장소 확인 |
| 3 | fetch로 최신화 |
| 4 | PR 코드 가져오기 |
| 5 | 해당 PR로 전환 |
| 6~9 | 실행 환경 세팅 |
| 🔟 | 서버 실행 |
| 🧹 | 테스트 후 정리 |

---

💡 **TIP**
> GitHub CLI(`gh`)를 설치했다면 아래 한 줄로도 동일한 결과를 얻을 수 있습니다 👇  
> ```bash
> gh pr checkout 23
> ```
> 자동으로 `pr-23` 브랜치를 생성하고, PR 코드를 적용합니다.

