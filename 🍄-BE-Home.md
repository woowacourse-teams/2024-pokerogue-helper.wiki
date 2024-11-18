## Backend Development Cycle
<div align = "center">
<img width = 500 src="https://github.com/user-attachments/assets/16f08e98-c46c-456d-ab10-80a17d63d5ff">
</div>

- `Data Extraction`: Pokerogue 오픈소스로부터 데이터를 추출합니다. 이때 오픈소스의 `Vitest`를 사용합니다.
- `Data Validation`: 추출한 데이터를 팀원들끼리 검증합니다.
- `Data Process`: 데이터를 우리 저장소에 맞게 가공합니다.
- `Test & Application Code`: 추출한 데이터들을 우리 어플리케이션의 새 기능에 적용합니다.
- `Review`: 상호리뷰를 거쳐 배포됩니다.

## 모델 설계도
![pkerogue-helper-model drawio](https://github.com/user-attachments/assets/73cdb9f1-cb93-45a4-89cc-83e257b53c3a)


## Architecture V4
- 왼쪽은 운영 환경, 오른쪽은 개발 환경

<div align = "center">
<img src = "https://github.com/user-attachments/assets/f37cd10b-e85c-4751-955e-d90d4cb129b1" width = 800>

</div>

## Image
- CloudFront
- S3

## CI & CD
- GithubActions
- Docker & Docker Compose

## Logging
- LogBack
- OpenSearch
- OpenSearch Dashboard

## Extra
- Docker
- Fail2Ban

