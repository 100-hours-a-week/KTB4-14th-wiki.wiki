<html><head></head><body><h1>AI Wiki</h1><h2>목차</h2><ul><li><p><a href="https://chatgpt.com/g/g-p-6a8e3dfd65a88191a8be6288ae13b587-paineol-tim-peurojegteu/c/6a961987-444c-83ee-b1c9-308d3537b96c#%EB%8B%A8%EA%B3%84-1-%EB%AA%A8%EB%8D%B8-api-%EC%84%A4%EA%B3%84">단계 1: 모델 API 설계</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-6a8e3dfd65a88191a8be6288ae13b587-paineol-tim-peurojegteu/c/6a961987-444c-83ee-b1c9-308d3537b96c#%EB%8B%A8%EA%B3%84-2-%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94">단계 2: 모델 추론 성능 최적화</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-6a8e3dfd65a88191a8be6288ae13b587-paineol-tim-peurojegteu/c/6a961987-444c-83ee-b1c9-308d3537b96c#%EB%8B%A8%EA%B3%84-3-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94">단계 3: 서비스 아키텍처 모듈화</a></p></li></ul><hr><h1>단계 1: 모델 API 설계</h1><h2>1. 왜 필요한가</h2><p>어디고(Audigo)의 AI 기능은 여행 일정 추천, 음악 추천, 동행자 추천, 체크리스트 생성, 여행 영상 생성처럼 일반 서비스 기능과 처리 방식이 다르다.</p><p>AI 기능을 Spring Boot 내부에 직접 구현하면 모델이나 추천 로직을 변경할 때 백엔드 서비스 코드까지 함께 수정해야 한다.</p><p>따라서 어디고에서는 <strong>일반 서비스 영역과 AI 영역을 분리</strong>한다.</p><ul><li><p>React는 사용자 화면과 입력을 담당한다.</p></li><li><p>Spring Boot는 사용자 인증, 여행 데이터 저장, 매칭·채팅 등 서비스 로직을 담당한다.</p></li><li><p>FastAPI는 AI 추천 및 생성 기능을 담당한다.</p></li></ul><p>이를 통해 AI 모델이나 외부 데이터 제공자가 변경되더라도 풀스택 영역에 미치는 영향을 줄인다.</p><hr><h2>2. 서비스 연동 구조</h2><pre><code class="language-mermaid">flowchart LR
    FE[React]
    BE[Spring Boot]
    AI[FastAPI AI Server]
    MODEL[AI / Recommendation Logic]
    EXT[Place · Transit · Music Provider]
    DB[(Service DB)]

    FE --&gt;|사용자 요청| BE
    BE --&gt;|AI API 요청| AI
    AI --&gt; MODEL
    MODEL --&gt; EXT
    AI --&gt;|추천·생성 결과| BE
    BE --&gt; DB
    BE --&gt;|결과 반환| FE
</code></pre><p>React가 FastAPI를 직접 호출하지 않고 모든 AI 요청은 Spring Boot를 통해 처리한다.</p><p>Spring Boot는 AI 결과를 받은 뒤 필요한 데이터를 서비스 DB에 저장한다.</p><p>FastAPI는 서비스 DB를 직접 수정하지 않는다.</p><hr><h2>3. 풀스택 연동 방식</h2><p>Spring Boot와 FastAPI 연동에 필요한 기본 설정값은 다음 두 가지로 관리한다.</p><pre><code class="language-text">AUDIGO_AI_BASE_URL=&lt;AI 서버 주소&gt;
AUDIGO_AI_API_KEY=&lt;AI API 인증 Key&gt;
</code></pre><h3><code inline="">AUDIGO_AI_BASE_URL</code></h3><p>Spring Boot에서 FastAPI 서버를 호출할 때 사용하는 기본 주소이다.</p><h3><code inline="">AUDIGO_AI_API_KEY</code></h3><p>Spring Boot와 FastAPI 사이의 요청을 인증하기 위한 값이다.</p><p>API Key를 HTTP 요청에서 어떤 헤더 형식으로 전달할지는 <strong>풀스택 연동 명세에서 확정한 규격을 사용한다.</strong></p><p>Wiki에서 <code inline="">X-AI-API-Key</code> 등의 별도 헤더명을 임의로 정의하지 않는다.</p><hr><h2>4. API 명세 관리 기준</h2><p>AI Wiki와 풀스택 연동 명세의 역할을 다음과 같이 구분한다.</p><pre><code class="language-mermaid">flowchart TD
    A[기능정의서&lt;br/&gt;사용자가 어떤 기능을 사용하는가]
    B[AI Wiki&lt;br/&gt;왜 AI가 필요하고 어떻게 구성하는가]
    C[풀스택 연동 명세&lt;br/&gt;어떤 API와 데이터를 주고받는가]
    D[FastAPI / Spring Boot 구현]

    A --&gt; B
    B --&gt; C
    C --&gt; D
</code></pre><p>실제 개발에서 다음 항목은 <strong>「어디고(Audigo) 모델 API - 풀스택 연동 명세」 스프레드시트를 단일 기준으로 사용한다.</strong></p><ul><li><p>Base URL</p></li><li><p>API Key</p></li><li><p>HTTP Method</p></li><li><p>Endpoint</p></li><li><p>Request 필드</p></li><li><p>필수/선택 여부</p></li><li><p>데이터 타입</p></li><li><p>Response 필드</p></li><li><p>작업 상태값</p></li><li><p>오류 응답 규격</p></li></ul><p>Wiki와 연동 명세에 차이가 발생할 경우 <strong>풀스택 연동 명세를 기준으로 맞춘다.</strong></p><hr><h2>5. AI 기능 적용 범위</h2>
버전 | AI 기능 | 담당
-- | -- | --
V1 | 여행 일정 추천 | FastAPI
V1 | 여행 음악 추천 | FastAPI
V2 | 동행자 후보 추천 | FastAPI
V3 | 여행 체크리스트 생성 | FastAPI
V3 | 여행 영상 생성 | FastAPI

<p>장시간 작업에서는 공통적인 작업 상태 관리 방식을 재사용한다.</p><hr><h2>7. V1 전체 처리 구조</h2><pre><code class="language-mermaid">sequenceDiagram
    actor U as 사용자
    participant FE as React
    participant BE as Spring Boot
    participant AI as FastAPI
    participant W as Recommendation Worker
    participant DB as Service DB

    U-&gt;&gt;FE: 여행 조건 입력
    FE-&gt;&gt;BE: 일정 생성 요청
    BE-&gt;&gt;AI: AI 일정 생성 요청

    AI-&gt;&gt;W: 생성 작업 전달
    AI--&gt;&gt;BE: 작업 ID 반환
    BE--&gt;&gt;FE: 생성 중 상태

    W-&gt;&gt;W: 여행 일정 생성

    BE-&gt;&gt;AI: 작업 상태 조회
    AI--&gt;&gt;BE: 완료 결과

    BE-&gt;&gt;DB: 여행 일정 저장
    BE--&gt;&gt;FE: 일정 생성 완료
</code></pre><hr><h2>8. Worker 분리</h2><p>초기에는 하나의 FastAPI 서비스를 운영하되 작업 특성에 따라 Worker를 분리한다.</p><pre><code class="language-mermaid">flowchart TD
    AI[FastAPI]
    Q[Job Queue]

    ROUTE[Route Worker]
    MATCH[Matching Worker]
    VIDEO[Video Worker]

    AI --&gt; Q
    Q --&gt; ROUTE
    Q --&gt; MATCH
    Q --&gt; VIDEO
</code></pre><p>특히 영상 렌더링은 추천 작업보다 처리시간과 자원 사용량이 크기 때문에 별도 Worker로 분리할 수 있도록 설계한다.</p><hr><h2>9. 사진 및 영상 데이터</h2><p>영상 생성을 위해 대용량 사진을 일반 JSON Request에 직접 포함하는 방식은 사용하지 않는다.</p><pre><code class="language-mermaid">flowchart LR
    PHOTO[사용자 사진]
    STORAGE[Object Storage]
    ASSET[사진 Asset 정보]
    AI[Video Worker]
    RESULT[생성 영상]

    PHOTO --&gt; STORAGE
    STORAGE --&gt; ASSET
    ASSET --&gt; AI
    AI --&gt; RESULT
</code></pre><p>사진 저장과 AI 영상 작업을 분리함으로써 일반 API 요청에 대용량 데이터를 직접 포함하는 문제를 줄인다.</p><hr><h2>10. 모델 및 파이프라인 버전 관리</h2><p>AI 결과가 어떤 모델과 추천 로직에서 만들어졌는지 확인할 수 있도록 모델 및 파이프라인 버전을 관리한다.</p><p>예를 들어 다음과 같은 정보를 결과 또는 작업 기록에 남길 수 있다.</p><pre><code class="language-json">{
  "model_version": "audigo-route-1.0.0",
  "pipeline_version": "route-pipeline-1.0.0"
}
</code></pre><p>이를 통해 AI 추천 결과에 문제가 발생했을 때 어느 버전에서 생성된 결과인지 추적할 수 있다.</p><hr><h2>11. 이 구조의 장점</h2><h3>AI 모델 변경</h3><pre><code class="language-mermaid">flowchart LR
    BE[Spring Boot]
    AI[FastAPI]
    OLD[기존 모델]
    NEW[새 모델]

    BE --&gt; AI
    AI --&gt; OLD
    OLD -. 교체 .-&gt; NEW
</code></pre><p>FastAPI 내부 모델을 변경해도 Spring Boot와의 API 계약을 유지하면 풀스택 영역의 수정 범위를 줄일 수 있다.</p><hr><h3>장소 데이터 제공자 변경</h3><pre><code class="language-mermaid">flowchart LR
    BE[Spring Boot]
    AI[FastAPI]
    OLD[Kakao Provider]
    NEW[Other Provider]

    BE --&gt; AI
    AI --&gt; OLD
    OLD -. 교체 .-&gt; NEW
</code></pre><p>외부 장소 제공자가 변경되더라도 Spring Boot가 사용하는 AI API 형식은 최대한 유지한다.</p><hr><h3>영상 요청 증가</h3><pre><code class="language-mermaid">flowchart TD
    Q[Job Queue]
    ROUTE[Recommendation Worker]
    VIDEO1[Video Worker]
    VIDEO2[Video Worker]

    Q --&gt; ROUTE
    Q --&gt; VIDEO1
    Q --&gt; VIDEO2
</code></pre><p>영상 생성량이 증가하면 Video Worker를 별도로 확장할 수 있도록 한다.</p><hr><h2>12. 최종 구조</h2><p>어디고의 초기 AI 구조는 완전한 마이크로서비스 분리를 목표로 하지 않는다.</p><p>현재 프로젝트 규모에서는 다음과 같은 구조를 우선 적용한다.</p><pre><code class="language-mermaid">flowchart LR
    FE[React]
    BE[Spring Boot]
    AI[FastAPI AI API]
    Q[Job Queue]
    REC[Recommendation Worker]
    VIDEO[Video Worker]

    FE --&gt; BE
    BE --&gt; AI
    AI --&gt; Q
    Q --&gt; REC
    Q --&gt; VIDEO
</code></pre><p>먼저 <strong>Spring Boot와 FastAPI 사이의 API 계약을 명확히 분리</strong>한다.</p><p>실제 사용량이 늘거나 특정 AI 작업이 병목이 되는 시점에 필요한 Worker부터 독립적으로 확장한다.</p><hr><h2>13. 버전별 확장 방향</h2><pre><code class="language-mermaid">flowchart LR
    V1[V1&lt;br/&gt;여행 일정 추천&lt;br/&gt;음악 추천]
    V2[V2&lt;br/&gt;동행자 추천]
    V3[V3&lt;br/&gt;체크리스트&lt;br/&gt;여행 영상]

    V1 --&gt; V2 --&gt; V3
</code></pre><p>V1에서 구축한 Spring Boot ↔ FastAPI 연동 구조와 작업 상태 관리 방식을 V2와 V3에서도 재사용한다.</p><p>기능을 추가할 때마다 새로운 연동 방식을 만드는 것이 아니라 동일한 구조에서 필요한 AI 모듈을 추가하는 방향으로 확장한다.</p><hr><h2>14. 서비스 아키텍처 모듈화 검토 요청</h2><p>어디고는 일반 서비스 기능과 AI 기능을 분리하여</p><pre><code class="language-mermaid">flowchart LR
    FE[React]
    BE[Spring Boot]
    AI[FastAPI]
    WORKER[AI Worker]

    FE --&gt; BE
    BE --&gt; AI
    AI --&gt; WORKER
</code></pre><p>구조로 운영하고자 한다.</p><p>Spring Boot는 서비스 데이터와 사용자 상태를 관리하고 FastAPI는 추천 및 생성 작업을 담당한다.</p><p>초기에는 FastAPI를 하나의 배포 단위로 유지해 구조를 지나치게 복잡하게 만들지 않고, 여행 영상처럼 자원 사용량이 큰 기능부터 Worker를 분리할 수 있도록 설계한다.</p><p>이를 통해 V1부터 V3까지 AI 기능을 단계적으로 추가하면서도 풀스택과 AI 간의 연동 규격을 일관되게 유지하고자 한다.</p></body></html># AI Wiki

## 목차

* [[단계 1: 모델 API 설계](https://chatgpt.com/g/g-p-6a8e3dfd65a88191a8be6288ae13b587-paineol-tim-peurojegteu/c/6a961987-444c-83ee-b1c9-308d3537b96c#%EB%8B%A8%EA%B3%84-1-%EB%AA%A8%EB%8D%B8-api-%EC%84%A4%EA%B3%84)](#단계-1-모델-api-설계)
* [[단계 2: 모델 추론 성능 최적화](https://chatgpt.com/g/g-p-6a8e3dfd65a88191a8be6288ae13b587-paineol-tim-peurojegteu/c/6a961987-444c-83ee-b1c9-308d3537b96c#%EB%8B%A8%EA%B3%84-2-%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)](#단계-2-모델-추론-성능-최적화)
* [[단계 3: 서비스 아키텍처 모듈화](https://chatgpt.com/g/g-p-6a8e3dfd65a88191a8be6288ae13b587-paineol-tim-peurojegteu/c/6a961987-444c-83ee-b1c9-308d3537b96c#%EB%8B%A8%EA%B3%84-3-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)](#단계-3-서비스-아키텍처-모듈화)

---

# 단계 1: 모델 API 설계

## 1. 왜 필요한가

어디고(Audigo)의 AI 기능은 여행 일정 추천, 음악 추천, 동행자 추천, 체크리스트 생성, 여행 영상 생성처럼 일반 서비스 기능과 처리 방식이 다르다.

AI 기능을 Spring Boot 내부에 직접 구현하면 모델이나 추천 로직을 변경할 때 백엔드 서비스 코드까지 함께 수정해야 한다.

따라서 어디고에서는 **일반 서비스 영역과 AI 영역을 분리**한다.

* React는 사용자 화면과 입력을 담당한다.
* Spring Boot는 사용자 인증, 여행 데이터 저장, 매칭·채팅 등 서비스 로직을 담당한다.
* FastAPI는 AI 추천 및 생성 기능을 담당한다.

이를 통해 AI 모델이나 외부 데이터 제공자가 변경되더라도 풀스택 영역에 미치는 영향을 줄인다.

---

## 2. 서비스 연동 구조

```mermaid
flowchart LR
    FE[React]
    BE[Spring Boot]
    AI[FastAPI AI Server]
    MODEL[AI / Recommendation Logic]
    EXT[Place · Transit · Music Provider]
    DB[(Service DB)]

    FE -->|사용자 요청| BE
    BE -->|AI API 요청| AI
    AI --> MODEL
    MODEL --> EXT
    AI -->|추천·생성 결과| BE
    BE --> DB
    BE -->|결과 반환| FE
```

React가 FastAPI를 직접 호출하지 않고 모든 AI 요청은 Spring Boot를 통해 처리한다.

Spring Boot는 AI 결과를 받은 뒤 필요한 데이터를 서비스 DB에 저장한다.

FastAPI는 서비스 DB를 직접 수정하지 않는다.

---

## 3. 풀스택 연동 방식

Spring Boot와 FastAPI 연동에 필요한 기본 설정값은 다음 두 가지로 관리한다.

```text
AUDIGO_AI_BASE_URL=<AI 서버 주소>
AUDIGO_AI_API_KEY=<AI API 인증 Key>
```

### `AUDIGO_AI_BASE_URL`

Spring Boot에서 FastAPI 서버를 호출할 때 사용하는 기본 주소이다.

### `AUDIGO_AI_API_KEY`

Spring Boot와 FastAPI 사이의 요청을 인증하기 위한 값이다.

API Key를 HTTP 요청에서 어떤 헤더 형식으로 전달할지는 **풀스택 연동 명세에서 확정한 규격을 사용한다.**

Wiki에서 `X-AI-API-Key` 등의 별도 헤더명을 임의로 정의하지 않는다.

---

## 4. API 명세 관리 기준

AI Wiki와 풀스택 연동 명세의 역할을 다음과 같이 구분한다.

```mermaid
flowchart TD
    A[기능정의서<br/>사용자가 어떤 기능을 사용하는가]
    B[AI Wiki<br/>왜 AI가 필요하고 어떻게 구성하는가]
    C[풀스택 연동 명세<br/>어떤 API와 데이터를 주고받는가]
    D[FastAPI / Spring Boot 구현]

    A --> B
    B --> C
    C --> D
```

실제 개발에서 다음 항목은 **「어디고(Audigo) 모델 API - 풀스택 연동 명세」 스프레드시트를 단일 기준으로 사용한다.**

* Base URL
* API Key
* HTTP Method
* Endpoint
* Request 필드
* 필수/선택 여부
* 데이터 타입
* Response 필드
* 작업 상태값
* 오류 응답 규격

Wiki와 연동 명세에 차이가 발생할 경우 **풀스택 연동 명세를 기준으로 맞춘다.**

---

## 5. AI 기능 적용 범위

| 버전 | AI 기능       | 담당      |
| -- | ----------- | ------- |
| V1 | 여행 일정 추천    | FastAPI |
| V1 | 여행 음악 추천    | FastAPI |
| V2 | 동행자 후보 추천   | FastAPI |
| V3 | 여행 체크리스트 생성 | FastAPI |
| V3 | 여행 영상 생성    | FastAPI |

다음 기능은 AI 기능이 아니므로 Spring Boot에서 처리한다.

* 회원가입 / 로그인
* 여행 정보 저장
* 사용자 정보 관리
* 매칭 동의 / 거절
* 차단
* 채팅방 생성
* 메시지 송수신
* 알림
* 체크리스트 항목 수정·삭제·완료 처리

---

## 6. 공통 API 구조

현재 AI 기능은 버전에 따라 다음과 같이 확장한다.

| Method | Endpoint                 | 기능               | 적용 버전 |
| ------ | ------------------------ | ---------------- | ----- |
| `POST` | `/itinerary-jobs`        | 여행 일정 추천 작업 생성   | V1    |
| `GET`  | `/jobs/{job_id}`         | AI 작업 상태 및 결과 조회 | 공통    |
| `POST` | `/music-recommendations` | 여행 음악 추천         | V1    |
| `POST` | `/traveler-match-jobs`   | 동행자 후보 추천        | V2    |
| `POST` | `/checklists`            | 여행 체크리스트 생성      | V3    |
| `POST` | `/video-jobs`            | 여행 영상 생성 작업      | V3    |

실제 Prefix 및 최종 Endpoint는 풀스택 연동 명세에서 정의한 값을 사용한다.

---

# 7. V1 여행 일정 추천

## 필요한 입력 정보

여행 일정 추천에는 사용자가 여행 생성 과정에서 입력한 정보를 사용한다.

| 구분       | 내용                  |
| -------- | ------------------- |
| 여행 기본 정보 | 여행 제목, 여행 지역, 여행 기간 |
| 인원 정보    | 여행 인원, 동행 유형        |
| 여행 취향    | 여행 테마, 일정 밀도        |
| 이동 조건    | 선호 이동수단, 거리 선호      |
| 예산       | 여행 예산 범위            |
| 음식 취향    | 선호 음식 종류            |
| 필수 장소    | 사용자가 지도에서 직접 선택한 장소 |
| 제외 장소    | 추천에서 제외할 장소         |
| 추가 요청    | 사용자가 입력한 자유 요청      |

정확한 Request 필드명과 데이터 타입은 풀스택 연동 명세의 Request 규격을 사용한다.

---

## 여행 일정 생성 흐름

```mermaid
sequenceDiagram
    actor U as 사용자
    participant FE as React
    participant BE as Spring Boot
    participant AI as FastAPI
    participant W as AI Worker

    U->>FE: 여행 조건 입력
    FE->>BE: 여행 일정 생성 요청
    BE->>AI: AI 일정 생성 요청

    AI->>W: 일정 생성 작업 등록
    AI-->>BE: 작업 ID 반환
    BE-->>FE: 일정 생성 중 상태

    W->>W: 장소 후보 검색
    W->>W: 이동 정보 확인
    W->>W: 경로 계산
    W->>W: 추천 일정 생성

    BE->>AI: 작업 상태 조회

    alt 생성 완료
        AI-->>BE: 일정 결과 반환
        BE->>BE: 여행 일정 저장
        BE-->>FE: 생성 완료
    else 생성 중
        AI-->>BE: 처리 중 상태
    else 생성 실패
        AI-->>BE: 실패 상태
        BE-->>FE: 일정 생성 실패 안내
    end
```

---

## 비동기로 처리하는 이유

여행 일정 생성에는 단순 모델 호출만 포함되는 것이 아니다.

```mermaid
flowchart LR
    A[장소 후보 검색]
    B[장소 정보 확인]
    C[이동시간 조회]
    D[경로 계산]
    E[추천 결과 생성]
    F[결과 검증]

    A --> B --> C --> D --> E --> F
```

외부 API 응답속도나 여행 일정의 길이에 따라 처리시간이 달라질 수 있다.

따라서 Spring Boot가 요청 연결을 계속 유지하기보다 **작업 ID를 기준으로 생성 상태를 관리하는 비동기 방식**을 사용한다.

---

## 작업 처리 구조

```mermaid
sequenceDiagram
    participant BE as Spring Boot
    participant AI as FastAPI
    participant W as AI Worker

    BE->>AI: AI 생성 요청
    AI->>W: 작업 생성
    AI-->>BE: 작업 ID 반환

    W->>W: AI 작업 처리

    BE->>AI: 작업 상태 조회

    alt 처리 중
        AI-->>BE: 처리 중
    else 처리 완료
        AI-->>BE: 완료 결과
    else 처리 실패
        AI-->>BE: 실패 결과
    end
```

Spring Boot는 반환받은 작업 ID와 사용자의 여행 생성 요청을 연결해 관리한다.

실제 작업 ID 필드명과 상태값은 풀스택 연동 명세를 따른다.

---

## 여행 일정 결과

AI가 생성한 결과에는 프론트에서 실제 여행 일정을 표시할 수 있는 정보가 포함되어야 한다.

| 구분       | 내용               |
| -------- | ---------------- |
| 날짜       | 여행 날짜            |
| 장소       | 추천된 장소           |
| 장소 식별 정보 | 지도 서비스의 장소 식별값   |
| 위치       | 위도·경도 등 지도 표시 정보 |
| 시간       | 도착·출발·체류 관련 정보   |
| 이동       | 다음 장소까지의 이동 정보   |
| 추천 정보    | 장소를 선택한 이유       |

AI가 장소 이름만 임의로 만들어 반환하지 않고, 가능한 경우 **외부 장소 데이터에서 확인된 장소를 기준으로 추천**한다.

---

# 8. V1 음악 추천

여행 지역과 여행 분위기, 일정 등을 이용해 여행 중 들을 음악을 추천한다.

```mermaid
sequenceDiagram
    participant FE as React
    participant BE as Spring Boot
    participant AI as FastAPI
    participant MUSIC as Music Provider

    FE->>BE: 음악 추천 요청
    BE->>AI: 여행 정보 전달
    AI->>AI: 여행 분위기 분석
    AI->>MUSIC: 음악 후보 조회
    MUSIC-->>AI: 음악 정보
    AI-->>BE: 추천 음악
    BE-->>FE: 음악 정보 반환
```

음악 추천은 여행 일정 생성보다 처리 과정이 짧기 때문에 동기 처리하는 방향을 기본으로 한다.

실제 재생 기능은 사용할 음악 플랫폼의 API 및 재생 정책에 맞춰 연결한다.

---

# 9. V2 동행자 추천

동행자 추천에서 AI가 모든 사용자를 직접 조회하거나 개인정보를 관리하지 않는다.

매칭 가능 여부와 안전 관련 조건은 먼저 Spring Boot에서 처리한다.

```mermaid
flowchart TD
    A[전체 사용자]
    B[매칭 동의 사용자]
    C[차단 사용자 제외]
    D[여행 기간 조건]
    E[여행 목적지 조건]
    F[AI 추천 대상 후보]
    G[취향 기반 AI 랭킹]
    H[동행자 추천 결과]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

FastAPI는 이미 필터링된 후보를 대상으로 여행 취향과 스타일을 비교해 추천 순위를 계산한다.

다음 기능은 Spring Boot에서 처리한다.

* 매칭 동의
* 매칭 거절
* 사용자 차단
* 매칭 수락
* 채팅방 생성
* 채팅 메시지

---

# 10. V3 체크리스트

여행 목적지, 일정, 여행 기간 등의 정보를 이용해 여행 준비 체크리스트를 생성한다.

```mermaid
sequenceDiagram
    participant FE as React
    participant BE as Spring Boot
    participant AI as FastAPI

    FE->>BE: 체크리스트 생성 요청
    BE->>AI: 여행 정보 전달
    AI->>AI: 준비물 체크리스트 생성
    AI-->>BE: 체크리스트 결과
    BE->>BE: 체크리스트 저장
    BE-->>FE: 체크리스트 표시
```

AI는 최초 체크리스트를 생성하는 역할을 담당한다.

생성 이후 사용자가 수행하는 다음 기능은 Spring Boot에서 관리한다.

* 항목 추가
* 항목 수정
* 항목 삭제
* 체크 / 체크 해제

---

# 11. V3 여행 영상

영상 생성은 사진 분석과 영상 렌더링이 필요하기 때문에 다른 AI 기능보다 처리시간과 자원 사용량이 크다.

따라서 여행 영상은 비동기 작업으로 처리한다.

```mermaid
sequenceDiagram
    actor U as 사용자
    participant FE as React
    participant BE as Spring Boot
    participant AI as FastAPI
    participant VW as Video Worker

    U->>FE: 여행 사진 선택
    FE->>BE: 영상 생성 요청
    BE->>AI: 영상 생성 작업 요청

    AI->>VW: 영상 생성 작업 등록
    AI-->>BE: 작업 ID 반환
    BE-->>FE: 영상 생성 중 표시

    VW->>VW: 사진 분석 및 선별
    VW->>VW: 영상 구성
    VW->>VW: 영상 렌더링

    BE->>AI: 작업 상태 조회
    AI-->>BE: 영상 생성 결과
    BE-->>FE: 생성 완료 알림
```

영상 작업은 다른 추천 기능과 자원 사용 특성이 다르기 때문에 별도 Worker로 분리할 수 있도록 설계한다.

---

# 12. 오류 처리

AI API에서는 다음과 같은 실패 상황을 고려한다.

| 상황            | 처리 방향                      |
| ------------- | -------------------------- |
| 잘못된 요청값       | 입력 오류 반환                   |
| AI API 인증 실패  | 서버 설정 및 API Key 확인         |
| 지원하지 않는 여행지   | 지원하지 않는 지역 안내              |
| 외부 장소 API 실패  | 제한적으로 재시도 후 실패 처리          |
| 외부 교통 API 실패  | 제한적으로 재시도 후 실패 처리          |
| FastAPI 연결 실패 | Spring Boot에서 재시도 또는 실패 처리 |
| AI 작업 처리 실패   | 실패 상태 반환                   |
| 처리시간 초과       | 작업 실패 또는 재시도 정책 적용         |

구체적인 HTTP Status Code와 Error Code는 풀스택 연동 명세에서 정의한 규격을 사용한다.

---

# 13. AI에 전달하는 데이터 기준

AI API에는 추천 및 생성에 필요한 정보만 전달한다.

### 전달하는 정보

* 여행 목적지
* 여행 기간
* 여행 취향
* 여행 인원
* 이동수단
* 예산
* 선택한 장소
* 추천에 필요한 조건

### AI 처리에 불필요한 정보

* 비밀번호
* 전화번호
* 이메일
* 불필요한 회원 개인정보
* 전체 채팅 내용

사용자 및 여행 데이터의 원본은 Spring Boot와 Service DB에서 관리한다.

---

# 14. 모델 API 설계 검토 요청

어디고의 AI 기능은 다음 구조로 연결한다.

```mermaid
flowchart LR
    FE[React]
    BE[Spring Boot]
    AI[FastAPI]

    FE --> BE
    BE --> AI
    AI --> BE
    BE --> FE
```

풀스택 팀에는 AI 서버 연동에 필요한 **Base URL과 API Key**를 전달한다.

세부 Endpoint, Request, Response, 상태값 및 오류 규격은 별도의 풀스택 연동 명세에서 관리한다.

V1의 여행 일정 추천과 음악 추천부터 적용하고 V2 동행자 추천, V3 체크리스트 및 여행 영상 기능으로 같은 구조를 확장하고자 한다.

---

# 단계 2: 모델 추론 성능 최적화

## 1. 우리가 먼저 볼 문제

어디고에서 AI 기능이 느려지는 원인은 모델 호출 하나만이 아니다.

특히 여행 일정 추천은 다음 과정이 함께 수행된다.

```mermaid
flowchart LR
    A[여행 조건 입력]
    B[장소 후보 검색]
    C[장소 정보 확인]
    D[이동시간 조회]
    E[경로 계산]
    F[추천 결과 생성]
    G[결과 검증]

    A --> B --> C --> D --> E --> F --> G
```

따라서 더 큰 모델이나 더 빠른 모델을 먼저 찾기보다 **불필요한 장소 후보와 외부 API 요청을 줄이는 것**을 우선한다.

현재 실제 장소·교통 데이터 제공자가 연결되기 전에는 실측할 수 없는 값을 성능 결과처럼 사용하지 않는다.

---

## 2. 초기 성능 목표

다음 값은 실측 결과가 아니라 개발 과정에서 검증할 **초기 목표값**이다.

| 기능          | 사용자 경험       |             초기 목표 |
| ----------- | ------------ | ----------------: |
| V1 여행 일정 추천 | 생성 중 화면 → 완료 |  작업 완료 p95 15초 이하 |
| V1 음악 추천    | 즉시 결과        |     API p95 2초 이하 |
| V2 동행자 추천   | 매칭 중 화면      |   작업 완료 p95 5초 이하 |
| V3 체크리스트    | 즉시 결과        |     API p95 3초 이하 |
| V3 여행 영상    | 비동기 완료 알림    | 30초 영상 p95 90초 이하 |

성능은 속도만으로 평가하지 않는다.

다음과 같은 결과는 빠르게 생성되더라도 실패한 결과로 판단한다.

* 필수 방문 장소가 누락됨
* 실제 존재하지 않는 장소가 포함됨
* 방문할 수 없는 일정이 생성됨
* 이동시간상 실행하기 어려운 일정이 생성됨

---

## 3. 측정 방법

서울, 부산 등 여러 지역을 대상으로 서로 다른 여행 조건을 준비한다.

예를 들어 다음 조건을 반복 테스트한다.

* 당일치기
* 1박 2일
* 2박 3일
* 여행 속도 변경
* 이동수단 변경
* 필수 방문 장소 포함
* 필수 방문 장소 없음

각 요청에서 전체 시간뿐 아니라 구간별 처리시간을 기록한다.

```mermaid
flowchart LR
    A[큐 대기]
    B[장소 검색]
    C[이동시간 조회]
    D[경로 계산]
    E[설명 생성]
    F[결과 검증]

    A --> B --> C --> D --> E --> F
```

### 기록할 지표

* p50 처리시간
* p95 처리시간
* 외부 API 호출 수
* AI 작업 실패율
* 외부 API 실패율
* 결과 검증 실패율
* 실행 가능한 일정 비율

최적화 전후에는 동일한 입력과 동일한 모델 버전을 사용해 비교한다.

---

## 4. 예상 병목

| 우선순위 | 예상 원인            | 해결 방향               |
| ---: | ---------------- | ------------------- |
|    1 | 장소 후보가 너무 많음     | 지역·취향·운영조건으로 후보 축소  |
|    2 | 외부 API를 순서대로 조회  | 독립 요청 병렬 처리         |
|    3 | 같은 장소 정보를 반복 조회  | 장소 정보 캐시            |
|    4 | 동일 이동 경로 반복 조회   | 이동시간 캐시             |
|    5 | AI 응답이 지나치게 김    | 구조화된 결과와 설명 길이 제한   |
|    6 | 동행자 후보 전체 비교     | Spring Boot에서 사전 필터 |
|    7 | 영상 작업이 추천 자원을 사용 | 영상 Worker 분리        |

---

## 5. 여행 장소 후보 축소

전체 장소를 AI에 전달하지 않는다.

먼저 사용자의 조건으로 장소 후보를 줄인 뒤 경로 계산을 수행한다.

```mermaid
flowchart TD
    A[전체 장소 후보]
    B[여행 지역 필터]
    C[여행 취향 필터]
    D[영업·방문 가능 여부]
    E[제외 장소 제거]
    F[추천 후보]
    G[경로 계산]

    A --> B --> C --> D --> E --> F --> G
```

장소 후보가 줄어들면 장소 간 이동시간을 비교해야 하는 조합도 함께 줄어든다.

---

## 6. 외부 API 병렬 처리

서로 의존하지 않는 장소 정보나 이동 정보 조회를 모두 순차 처리하면 각 API의 응답시간이 누적된다.

따라서 독립적인 요청은 제한된 동시성으로 병렬 처리한다.

단, 외부 API의 Rate Limit을 초과하지 않도록 요청량을 제한한다.

---

## 7. 캐시 적용

동일한 데이터가 반복적으로 필요한 경우 캐시를 적용한다.

### 캐시 후보

* 장소 기본 정보
* 위치 정보
* 카테고리
* 반복적으로 조회되는 이동정보

다만 완성된 여행 일정 전체를 장기간 캐시하는 방식은 우선 적용하지 않는다.

여행 조건이나 장소 정보가 변경됐을 때 오래된 일정이 그대로 반환될 가능성이 있기 때문이다.

---

## 8. 생성형 AI의 역할 제한

생성형 AI가 실제 존재하지 않는 장소를 자유롭게 생성하는 방식은 사용하지 않는다.

```mermaid
flowchart LR
    DATA[외부 장소 데이터]
    FILTER[검증된 장소 후보]
    ROUTE[경로 계산]
    LLM[생성형 AI]
    RESULT[추천 설명 및 최종 결과]

    DATA --> FILTER
    FILTER --> ROUTE
    ROUTE --> LLM
    LLM --> RESULT
```

생성형 AI는 **검증된 장소 후보를 기반으로 추천 이유와 설명을 생성하는 역할**에 집중한다.

---

## 9. V2 동행자 추천 최적화

AI에서 모든 사용자를 비교하지 않는다.

```mermaid
flowchart TD
    A[전체 사용자]
    B[매칭 동의]
    C[차단 사용자 제거]
    D[여행 기간]
    E[목적지]
    F[후보 집합]
    G[AI 랭킹]
    H[상위 후보]

    A --> B --> C --> D --> E --> F --> G --> H
```

동의 여부, 차단 여부 등 서비스 정책은 Spring Boot에서 먼저 적용하고 AI는 실제 추천이 필요한 후보만 비교한다.

---

## 10. 영상 작업 분리

영상 생성은 여행 일정 추천보다 더 많은 연산 자원을 사용할 가능성이 높다.

영상 생성량이 많아졌을 때 여행 추천 기능까지 느려지지 않도록 Worker를 분리한다.

```mermaid
flowchart TD
    API[FastAPI]
    Q[Job Queue]
    RW[Recommendation Worker]
    VW[Video Worker]

    API --> Q
    Q --> RW
    Q --> VW
```

---

## 11. 최적화 검증 기준

다음 수치는 실제 결과가 아니라 최적화 실험 시 사용할 초기 목표다.

| 실험           | 목표                  | 함께 확인할 내용       |
| ------------ | ------------------- | --------------- |
| 장소 후보 축소     | 경로 생성 p95 20% 이상 감소 | 필수 장소 누락 여부     |
| 이동정보 캐시      | 외부 호출 수 40% 이상 감소   | 오래된 정보 사용 여부    |
| 구조화 출력       | 모델 처리시간 감소          | 응답 형식 오류 여부     |
| 매칭 사전 필터     | 전체 비교 대비 처리시간 감소    | 비동의·차단 후보 노출 여부 |
| 영상 Worker 분리 | 영상 작업 중 경로 추천 성능 유지 | 영상 작업 실패율       |

실제 기준선을 측정한 이후 목표값은 조정한다.

---

## 12. 최적화 적용 순서

```mermaid
flowchart TD
    A[Trace 추가]
    B[실제 병목 측정]
    C[장소 후보 축소]
    D[외부 API 요청 최적화]
    E[캐시 적용]
    F[모델 출력 최적화]
    G[부하 테스트]

    A --> B --> C --> D --> E --> F --> G
```

측정하지 않은 상태에서 복잡한 최적화를 먼저 적용하지 않는다.

---

## 13. 모델 추론 성능 최적화 검토 요청

실제 장소·교통 제공자를 연결한 후 먼저 기준선을 측정한다.

이후

**장소 후보 축소 → 외부 API 호출 최적화 → 캐시 → 모델 출력 최적화**

순으로 개선하고자 한다.

모델 자체를 무조건 변경하기보다 서비스 전체 과정에서 불필요한 작업을 줄여 사용자가 체감하는 생성시간을 먼저 개선한다.

---

# 단계 3: 서비스 아키텍처 모듈화

## 1. 왜 나누는가

어디고에는 일반 서비스 기능과 AI 기능이 함께 존재한다.

### 일반 서비스 기능

* 회원가입 / 로그인
* 여행 저장
* 여행 수정
* 사용자 관리
* 매칭 수락 / 거절
* 채팅
* 알림

### AI 기능

* 여행 일정 추천
* 음악 추천
* 동행자 후보 추천
* 체크리스트 생성
* 여행 영상 생성

모든 기능을 하나의 서버에 구현하면 AI 모델이나 외부 데이터 제공자를 변경할 때 일반 서비스 코드까지 영향을 받을 수 있다.

따라서 Spring Boot와 FastAPI의 역할을 분리한다.

다만 프로젝트 초기부터 여러 개의 AI 마이크로서비스로 과도하게 나누지 않고 **FastAPI 하나를 기본 배포 단위로 사용하면서 내부 모듈과 Worker를 분리**한다.

---

## 2. 전체 아키텍처

```mermaid
flowchart LR
    FE[React]
    BE[Spring Boot]
    DB[(Service DB)]

    AI[FastAPI AI API]
    Q[Job Queue]

    RW[Recommendation Worker]
    MW[Matching Worker]
    VW[Video Worker]

    PLACE[Place Provider]
    TRANSIT[Transit Provider]
    MUSIC[Music Provider]

    FE --> BE
    BE --> DB

    BE -->|AI API| AI

    AI --> Q

    Q --> RW
    Q --> MW
    Q --> VW

    RW --> PLACE
    RW --> TRANSIT
    RW --> MUSIC

    AI -->|작업 상태·결과| BE
```

---

## 3. 역할 분리

| 영역                   | 담당                     | 이유            |
| -------------------- | ---------------------- | ------------- |
| 회원가입 / 로그인           | Spring Boot            | 사용자 계정 관리     |
| 여행 생성 및 저장           | Spring Boot            | 서비스 데이터 원본 관리 |
| 매칭 동의 / 차단 / 수락      | Spring Boot            | 서비스 안전 정책     |
| 채팅방 / 메시지            | Spring Boot            | 일반 서비스 기능     |
| 여행 일정 추천             | FastAPI                | 추천 로직 분리      |
| 음악 추천                | FastAPI                | AI 추천 기능      |
| 동행자 후보 랭킹            | FastAPI                | 취향 기반 추천      |
| 체크리스트 생성             | FastAPI                | AI 생성 기능      |
| 여행 영상 생성             | FastAPI / Video Worker | 장시간 AI 작업     |
| 장소·교통·음악 Provider 연결 | AI 영역                  | 제공자 변경 영향 최소화 |

---

## 4. 데이터 소유권

서비스 데이터의 원본은 Spring Boot에서 관리한다.

```mermaid
flowchart LR
    AI[FastAPI]
    BE[Spring Boot]
    DB[(Service DB)]

    AI -->|AI 결과| BE
    BE -->|검증 후 저장| DB
```

FastAPI가 여행 테이블이나 사용자 테이블을 직접 수정하지 않는다.

AI 결과가 반환되면 Spring Boot가 결과를 확인하고 서비스 DB에 저장한다.

이를 통해 AI 서버의 장애나 변경이 서비스 데이터 원본에 직접 영향을 주지 않도록 한다.

---

## 5. 외부 데이터 Provider 분리

여행 추천에는 장소, 교통, 음악 등 외부 데이터가 필요하다.

Spring Boot가 각각의 외부 API 구조를 직접 알도록 만들지 않고 AI 서버 내부에서 Provider 영역을 분리한다.

```mermaid
flowchart TD
    ROUTE[Route Recommendation]
    INTERFACE[Place Provider]
    KAKAO[Kakao Adapter]
    OTHER[Other Provider Adapter]

    ROUTE --> INTERFACE
    INTERFACE --> KAKAO
    INTERFACE -. 제공자 변경 .-> OTHER
```

예를 들어 장소 데이터 제공자가 변경되더라도 Spring Boot가 호출하는 AI API의 Request/Response 계약은 최대한 유지한다.

---

## 6. 동기 / 비동기 처리 기준

모든 AI 기능을 동일하게 처리하지 않는다.

| 기능       | 처리 방식 | 이유                   |
| -------- | ----- | -------------------- |
| 여행 일정 추천 | 비동기   | 장소·교통·경로 계산 필요       |
| 음악 추천    | 동기    | 상대적으로 처리시간이 짧음       |
| 동행자 추천   | 비동기   | 후보 검색 및 랭킹 필요        |
| 체크리스트    | 동기    | 짧은 구조화 결과            |
| 여행 영상    | 비동기   | 렌더링 시간이 길고 자원 사용량이 큼 |

장시간 작업에서는 공통적인 작업 상태 관리 방식을 재사용한다.

---

## 7. V1 전체 처리 구조

```mermaid
sequenceDiagram
    actor U as 사용자
    participant FE as React
    participant BE as Spring Boot
    participant AI as FastAPI
    participant W as Recommendation Worker
    participant DB as Service DB

    U->>FE: 여행 조건 입력
    FE->>BE: 일정 생성 요청
    BE->>AI: AI 일정 생성 요청

    AI->>W: 생성 작업 전달
    AI-->>BE: 작업 ID 반환
    BE-->>FE: 생성 중 상태

    W->>W: 여행 일정 생성

    BE->>AI: 작업 상태 조회
    AI-->>BE: 완료 결과

    BE->>DB: 여행 일정 저장
    BE-->>FE: 일정 생성 완료
```

---

## 8. Worker 분리

초기에는 하나의 FastAPI 서비스를 운영하되 작업 특성에 따라 Worker를 분리한다.

```mermaid
flowchart TD
    AI[FastAPI]
    Q[Job Queue]

    ROUTE[Route Worker]
    MATCH[Matching Worker]
    VIDEO[Video Worker]

    AI --> Q
    Q --> ROUTE
    Q --> MATCH
    Q --> VIDEO
```

특히 영상 렌더링은 추천 작업보다 처리시간과 자원 사용량이 크기 때문에 별도 Worker로 분리할 수 있도록 설계한다.

---

## 9. 사진 및 영상 데이터

영상 생성을 위해 대용량 사진을 일반 JSON Request에 직접 포함하는 방식은 사용하지 않는다.

```mermaid
flowchart LR
    PHOTO[사용자 사진]
    STORAGE[Object Storage]
    ASSET[사진 Asset 정보]
    AI[Video Worker]
    RESULT[생성 영상]

    PHOTO --> STORAGE
    STORAGE --> ASSET
    ASSET --> AI
    AI --> RESULT
```

사진 저장과 AI 영상 작업을 분리함으로써 일반 API 요청에 대용량 데이터를 직접 포함하는 문제를 줄인다.

---

## 10. 모델 및 파이프라인 버전 관리

AI 결과가 어떤 모델과 추천 로직에서 만들어졌는지 확인할 수 있도록 모델 및 파이프라인 버전을 관리한다.

예를 들어 다음과 같은 정보를 결과 또는 작업 기록에 남길 수 있다.

```json
{
  "model_version": "audigo-route-1.0.0",
  "pipeline_version": "route-pipeline-1.0.0"
}
```

이를 통해 AI 추천 결과에 문제가 발생했을 때 어느 버전에서 생성된 결과인지 추적할 수 있다.

---

## 11. 이 구조의 장점

### AI 모델 변경

```mermaid
flowchart LR
    BE[Spring Boot]
    AI[FastAPI]
    OLD[기존 모델]
    NEW[새 모델]

    BE --> AI
    AI --> OLD
    OLD -. 교체 .-> NEW
```

FastAPI 내부 모델을 변경해도 Spring Boot와의 API 계약을 유지하면 풀스택 영역의 수정 범위를 줄일 수 있다.

---

### 장소 데이터 제공자 변경

```mermaid
flowchart LR
    BE[Spring Boot]
    AI[FastAPI]
    OLD[Kakao Provider]
    NEW[Other Provider]

    BE --> AI
    AI --> OLD
    OLD -. 교체 .-> NEW
```

외부 장소 제공자가 변경되더라도 Spring Boot가 사용하는 AI API 형식은 최대한 유지한다.

---

### 영상 요청 증가

```mermaid
flowchart TD
    Q[Job Queue]
    ROUTE[Recommendation Worker]
    VIDEO1[Video Worker]
    VIDEO2[Video Worker]

    Q --> ROUTE
    Q --> VIDEO1
    Q --> VIDEO2
```

영상 생성량이 증가하면 Video Worker를 별도로 확장할 수 있도록 한다.

---

## 12. 최종 구조

어디고의 초기 AI 구조는 완전한 마이크로서비스 분리를 목표로 하지 않는다.

현재 프로젝트 규모에서는 다음과 같은 구조를 우선 적용한다.

```mermaid
flowchart LR
    FE[React]
    BE[Spring Boot]
    AI[FastAPI AI API]
    Q[Job Queue]
    REC[Recommendation Worker]
    VIDEO[Video Worker]

    FE --> BE
    BE --> AI
    AI --> Q
    Q --> REC
    Q --> VIDEO
```

먼저 **Spring Boot와 FastAPI 사이의 API 계약을 명확히 분리**한다.

실제 사용량이 늘거나 특정 AI 작업이 병목이 되는 시점에 필요한 Worker부터 독립적으로 확장한다.

---

## 13. 버전별 확장 방향

```mermaid
flowchart LR
    V1[V1<br/>여행 일정 추천<br/>음악 추천]
    V2[V2<br/>동행자 추천]
    V3[V3<br/>체크리스트<br/>여행 영상]

    V1 --> V2 --> V3
```

V1에서 구축한 Spring Boot ↔ FastAPI 연동 구조와 작업 상태 관리 방식을 V2와 V3에서도 재사용한다.

기능을 추가할 때마다 새로운 연동 방식을 만드는 것이 아니라 동일한 구조에서 필요한 AI 모듈을 추가하는 방향으로 확장한다.

---

## 14. 서비스 아키텍처 모듈화 검토 요청

어디고는 일반 서비스 기능과 AI 기능을 분리하여

```mermaid
flowchart LR
    FE[React]
    BE[Spring Boot]
    AI[FastAPI]
    WORKER[AI Worker]

    FE --> BE
    BE --> AI
    AI --> WORKER
```

구조로 운영하고자 한다.

Spring Boot는 서비스 데이터와 사용자 상태를 관리하고 FastAPI는 추천 및 생성 작업을 담당한다.

초기에는 FastAPI를 하나의 배포 단위로 유지해 구조를 지나치게 복잡하게 만들지 않고, 여행 영상처럼 자원 사용량이 큰 기능부터 Worker를 분리할 수 있도록 설계한다.

이를 통해 V1부터 V3까지 AI 기능을 단계적으로 추가하면서도 풀스택과 AI 간의 연동 규격을 일관되게 유지하고자 한다.