## 0️⃣. 자바, 스프링 버전

### Java 17
```
1. record, Stream.toList() 혹은 text block 과 같은 새로운 기능의 편의성을 누리기 위해서
2. Spring Boot3 과의 호환성
3. 팀원 모두에게 익숙한 버전
4. 긴 자바의 support 기간
```

### Spring Boot 3 (3.3.1)
```
1. Spring Boot 2의 지원 종료
2. RestClient 지원
```

## 1️⃣. Dependencies

### Spring Web
```
1. 내장 톰캣을 사용하여 간편하게 서버 실행 지원
2. Jackson의 직렬화 역직렬화 기능 지원
3. Spring MVC 지원
```

### Lombok
```
- 반복적인 작업과 중복 코드를 줄여줌으로써 가독성을 높여준다.
- 개발자 생산성 향상
```

### Spring Data MongoDB
```
- MongoDB를 사용하면서 Spring Data의 인터페이스를 사용할 수 있음
```

### Validation
```
- 데이터 유효성 검증 처리의 편리함
```

### RestClient
```
1. 외부 포켓몬 API와의 연결
2. fluent API 지원
3. 러닝커브가 비교적 낮음
```

### S3 SDK
```
1. 포켓몬 이미지 저장 기능을 위해 필요.
2. SDK로 사용하기 편하다.
3. 비용이 저렴하다.
4. 이미지를 저장하기에 안전하다.
```


## 2️⃣. 데이터베이스

### MongoDB
```
1. 조회 모델을 저장하기 적합
2. 스키마리스해서 서비스에 새로운 도메인이 생길 때 스키마 변경 부담을 겪지 않아도 됨
```
