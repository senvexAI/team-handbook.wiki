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
