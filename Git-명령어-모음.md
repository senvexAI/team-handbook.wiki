## 초기화 & 원격 연결
```bash
git init                                    # 리포지토리 초기화
git remote add origin <URL>                 # 원격 저장소 연결
git clone <URL>                             # 리포지토리 복제
````

## 상태 확인 & 파일 관리

```bash
git status                                  # 변경 상태 확인
git add <파일명> 또는 .                     # 변경 파일 스테이징
git restore <파일명>                        # 워킹 디렉토리 변경 취소
git restore --staged <파일명>               # 스테이지 변경 취소
```

## 커밋 & 이력 관리

```bash
git commit -m "메시지"                      # 커밋 생성
git log --oneline --graph --all             # 커밋 로그 요약
git show <커밋해시>                         # 커밋 상세 보기
git rebase -i HEAD~n                        # 최근 n개 커밋 재작성
```

## 브랜치

```bash
git branch                                  # 브랜치 목록
git branch -d <브랜치명>                    # 브랜치 삭제
git checkout -b <브랜치명>                  # 새 브랜치 생성 및 전환
git checkout <브랜치명>                     # 브랜치 전환
git merge <브랜치명>                        # 브랜치 병합
```

## 원격 연동

```bash
git push -u origin <브랜치명>                # 최초 푸시
git push origin <브랜치명>                   # 브랜치 푸시
git pull origin <브랜치명>                   # 원격 코드 Pull
```

## 복구 & 리셋

```bash
git reset --hard <커밋해시>                  # 모든 변경 되돌리기
git checkout <커밋해시> -- <파일경로>         # 특정 파일만 복구
```

## 비교

```bash
git diff                                    # 워킹 vs 스테이지 비교
git diff --cached                           # 스테이지 vs 마지막 커밋 비교
```

## 서브모듈

```bash
git submodule add <URL> [경로]               # 서브모듈 추가
git submodule update --init --recursive      # 서브모듈 초기화/업데이트
```
