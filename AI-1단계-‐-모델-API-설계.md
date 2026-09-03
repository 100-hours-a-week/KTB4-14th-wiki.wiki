# 1단계 - 모델 API 설계

## 왜 API를 분리하는가

어디고의 AI 기능은 추천 방식이나 데이터 제공자가 바뀔 가능성이 있다.  
따라서 React는 Spring Boot만 호출하고, Spring Boot가 필요한 여행 조건을 FastAPI에 전달한다.

FastAPI는 추천·생성 결과만 반환하고 서비스 DB를 직접 수정하지 않는다.

```mermaid
flowchart LR
    FE[React] -->|사용자 요청| BE[Spring Boot]
    BE -->|여행 조건| AI[FastAPI]
    AI --> LOGIC[추천·생성 로직]
    AI -->|job_id 또는 결과| BE
    BE --> DB[(Service DB)]
    BE --> FE