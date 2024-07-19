# 🔥Branch 전략🔥

G**it-Flow 브랜치 전략 참고**

- `main` : 제품으로 출시될 수 있는 배포 브랜치
- `be/*` : backend 전용 작업 branch
- `an/*` : android 전용 작업 branch
- `an/develop`, `be/develop`: 다음 출시 버전을 개발하는 브랜치
- `an/feat/*`, `be/feat/*` : 기능 개발하는 브랜치  (e. `an/feat/pokedex`)
- `release` : 이번 출시 버전을 준비하는 브랜치 (QA, BugFix)
- `hotfix`: 출시 버전에서 발생한 버그를 수정 하는 브랜치
    
<img width ="400" src= "https://github.com/woowacourse-teams/2024-pokerogue-helper/assets/87055456/97c4b93d-aad1-459d-9f48-6a09533d2bb6"/>
    
- `*/develop`, `*/feat/작업명`, `hotfix`, `release`  (브랜치 삭제, 생성 매번 해줘야함)
- `hotfix`, `release`, `main` 은 Android, Backend 가 함께 사용하는 공용 브랜치이다.
