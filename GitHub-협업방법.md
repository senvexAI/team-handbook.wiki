## GitHub 개념
- **원격 호스팅 서비스**  
  - Git 저장소를 클라우드에 보관 → 협업, 백업, CI/CD 연동  
- **주요 기능**
  - **푸시 (push) / 풀 (pull)**: 로컬 ↔ 원격 코드 동기화  
  - **풀 리퀘스트 (PR)**: 코드 검토 → 리뷰 → 병합  
  - **이슈 트래킹 (Issues)**: 버그·기능 요청 관리 / **환경설정 약속**
  - **액션 (GitHub Actions)**: 테스트·빌드·배포 자동화  

---

## 협업 구조 (Private + PR 기반)
1. **Repository 설정**  
   - Private repo 생성  
   - Collaborator 초대 (Push·PR 작성 권한)
2. **Branch Protection Rule**
   - `main` 브랜치 직접 Push 금지  
   - Pull request만 허용 + 최소 1명 리뷰 승인  
   - CI 통과(status checks) 후 Merge 가능
3. **Workflow**
   1. Collaborator: `feature/*` 브랜치 생성 → 작업 → `git push`  
   2. GitHub에서 PR 생성 → 리뷰 요청  
   3. Reviewer: 코드 리뷰 → 승인/댓글  
   4. Owner: PR Merge → `main` 업데이트  

---

## 권장 브랜치 전략
- `main` / `develop` / `feature/*` / `hotfix/*`  
- PR 템플릿 · Issue 템플릿 활용 → 일관된 협업  

---

## 브랜치 작업중에 main이 업데이트 되었을때 merge 방법

### 🧩 현재 상황
* `main` 브랜치 : 다른 사람이 업데이트를 해서(Pull Request 등으로 인해서) 최신 상태임
* `my-feature-branch` : 내가 작업 중인데, 아직 `main`의 최신 업데이트는 없음

### 🔄 merge로 업데이트하는 흐름

내 브랜치에서 **최신 main을 합쳐 넣는 과정**이에요.
1. **원격(main)의 최신 상태 가져오기**
   ```bash
   git fetch origin
   ```
   → 원격 저장소(origin)의 `main` 최신 커밋을 가져오지만, 아직 합치지는 않음.

2. **내 브랜치에서 작업 중이라면 브랜치를 확인**

   ```bash
   git checkout my-feature-branch
   ```
   (이미 그 브랜치에 있다면 생략 가능)

3. **main 브랜치를 내 브랜치에 병합**

   ```bash
   git merge origin/main
   ```
   → 이제 내 브랜치에 최신 `main`이 합쳐짐
   → 충돌(conflict)이 있으면 여기서 나타남
   → 충돌 해결 → `git add <파일>` → `git commit`

4. **정상적으로 머지 끝났다면 푸시**
   ```bash
   git push origin my-feature-branch
   ```

### 💡 이후 흐름

* 이제 내 브랜치는 `main`의 최신 코드 + 내가 작업한 코드 둘 다 포함하게 됨
* 깃허브에서 Pull Request(PR) 열면 충돌 없이 바로 리뷰/머지 가능
즉, **내 브랜치 → 최신 main을 내 브랜치에 병합 → 내 브랜치에 푸시 → (수정할거 다 한다음에) PR 생성**
이 순서로 생각하면 됩니다.
