> 이 페이지에서는 안정성을 위한 잦은 배포 운영 환경에서 CD를 어떻게 구성할 지 정의한다.

# 0. CD 구성 이유
우리 서비스는 경쟁사가 많기 때문에 빠른 배포로 사용자 유입을 시작해야 한다.

하지만 빠른 배포는 서비스의 완성도가 미흡할 수 있다. E2E 서비스 특성 상 개발자가 배포 과정에서 미처 찾지 못한 버그가 많을 수 있다.<br>
이를 해결하기 위해서 모니터링을 통해 잦은 버그 수정 및 잦은 배포가 이루어질 것이라 예상된다.

때문에 우리는 여러 번 반복될 배포 과정을 통일해 사람이 함으로써 발생되는 실수를 줄이고, 배포 과정을 자동화 해 개발자가 다른 부분에 더 신경쓸 수 있도록 CD를 구성한다.

# 1. 요약하기

V1에서는 **Continuous Delivery 방식**으로 운영한다.
- 현재 서비스 인프라가 컨테이너로 관리되고 있고, 비용 절감을 위해 단 하나의 서비스만 돌아갈 수 있는 자원을 가진 VM으로 구성되어있다.
  - 때문에 두 개 이상의 컨테이너를 동시에 띄워야 하는 무중단 배포가 어려운 상황이다.
  - 배포 실행 자체는 ECS가 담당하므로 개발자가 배포 과정을 직접 수행하지는 않는다. 다만 배포마다 다운타임이 발생하므로, 머지될 때마다 프로덕션에 반영하는 Continuous Deployment를 적용하면 커밋 빈도가 곧 다운타임 빈도가 된다.
  - 따라서 변경사항을 모아 사용자가 적은 시간대에 반영해야 하며, "어디까지의 변경을 언제 내보낼지"를 사람이 결정하는 승인 게이트가 필요하다.
  - 즉 빌드·테스트·이미지 푸시까지는 자동화하되 프로덕션 반영은 수동 트리거로 두는 Continuous Delivery 방식을 채택한다.

# 2. CD 구성하기

```text
Main Merge
    ↓
CI
    ↓
Docker Image 생성
    ↓
배포 대기
    ↓
Cloud 담당자 확인
    ↓
Production Deploy
```

- Main Branch에 코드가 Merge되면 CI를 통해 배포 가능한 Docker Image까지 자동으로 생성한다.

- 다만 Image가 생성되었다고 바로 Production에 배포하지는 않는다. 운영 배포 시점은 Cloud 담당자가 배포할 Version을 확인한 뒤 결정한다.

- 현재 Backend와 AI는 각각 하나의 ECS Task로 운영하기 때문에 잘못된 Version이 배포되면 서비스 중단으로 바로 이어질 수 있다. 또한 V1에서는 Unit Test나 Integration Test를 자동화하지 않기 때문에 CI 성공만으로 기능 전체가 정상이라고 판단하기 어렵다.

- 그렇다고 배포할 때마다 EC2에 직접 접속해서 명령어를 실행하면 사람마다 배포 방법이 달라질 수 있다.

- 따라서 V1에서는 **배포 여부는 사람이 결정하고, 배포가 시작된 이후의 과정은 GitHub Actions를 통해 자동화한다.**

# 2. CD Trigger 및 승인

## 구성

- **CI 실행:** Main Merge 시 자동
- **Production 배포:** 수동 실행
- **실행 방식:** GitHub Actions `workflow_dispatch`
- **배포 Version:** Commit SHA
- **배포 담당:** Cloud 담당자

배포할 때는 `latest`가 아니라 CI에서 생성된 특정 Commit SHA의 Image를 사용한다.

예시는 다음과 같다.

```text
audigo-backend:sha-a12bc34
```

Cloud 담당자는 배포할 Commit을 확인한 뒤 GitHub Actions의 Production Deploy Workflow를 실행한다.

이렇게 하면 어떤 코드가 운영 환경에 배포되는지 배포 전에 확인할 수 있고, 문제가 발생했을 때 이전 Version도 쉽게 찾을 수 있다.

# 3. AWS 배포 인증

GitHub Actions에서 AWS에 접근할 때 장기간 사용하는 Access Key를 GitHub에 저장하지 않는다.

GitHub OIDC를 통해 필요한 시점에 AWS IAM Role을 사용하도록 구성한다.

```text
GitHub Actions
      ↓
GitHub OIDC
      ↓
AWS IAM Deploy Role
      ↓
ECS
```

Deploy Role에는 배포에 필요한 권한만 부여한다.

예를 들어 다음과 같은 권한이 필요하다.

```text
ecs:DescribeServices
ecs:DescribeTaskDefinition
ecs:RegisterTaskDefinition
ecs:UpdateService
ecs:DescribeTasks
iam:PassRole
```

DB Password, JWT Secret, OAuth Secret, LLM API Key와 같은 Application Secret은 GitHub Actions에서 관리하지 않는다.

이 값들은 기존 설계대로 AWS Secrets Manager에 저장하고 ECS Task 실행 시 Container에 전달한다.

# 4. CD 배포 대상

Application 배포 대상은 Backend와 AI ECS Service로 한정한다.

```text
Backend ECS Service
AI ECS Service
```

AI ECS Service에서는 하나의 Task 안에 FastAPI와 AI Worker Container를 함께 실행한다.

```text
AI ECS Task
├─ FastAPI Container
└─ AI Worker Container
```

FastAPI와 AI Worker는 같은 `audigo-ai` Image를 사용하기 때문에 AI Image가 변경되면 두 Container가 같은 Version으로 함께 배포된다.

MySQL과 Redis는 일반적인 Application 배포 대상에 포함하지 않는다.

DB나 Redis 설정 변경이 필요한 경우에는 Application CD와 분리해서 진행한다.

DB Schema 변경이 필요한 경우도 동일하게 별도의 Migration 작업으로 관리한다.

# 5. 배포 전략

## 최종 결정

V1에서는 Blue-Green이나 Canary 배포를 사용하지 않는다.

현재 배포 환경은 다음과 같다.

- Backend / AI 역할별 단일 EC2
- ECS Service `desiredCount: 1`
- ALB 미사용
- Multi-AZ 미구성
- 기존 Task와 신규 Task를 동시에 실행할 여유 자원을 보장하지 않음
- `bridge` Network Mode와 고정 Host Port 사용

특히 `bridge` Mode에서 고정 Host Port를 사용하고 있기 때문에 기존 Task가 Port를 사용하고 있는 상태에서는 같은 Port를 사용하는 신규 Task를 동시에 실행하기 어렵다.

따라서 V1에서는 기존 Task를 먼저 종료한 뒤 신규 Task를 실행하는 방식으로 배포한다.

```text
Old Task
   ↓
Stop
   ↓
New Task
   ↓
Health Check
   ↓
Service
```

ECS Service의 Deployment Configuration은 다음과 같이 구성한다.

```text
desiredCount: 1
minimumHealthyPercent: 0
maximumPercent: 100
```

기존 Task를 먼저 종료한 뒤 신규 Task가 실행되기 때문에 배포 중에는 짧은 Downtime이 발생할 수 있다.

V1에서는 무중단 배포를 위해 추가 EC2나 ALB를 구성하기보다 이 정도의 중단을 허용하고 비용과 운영 복잡도를 줄인다.

# 6. 전체 CD Pipeline

```mermaid
flowchart TD

A[Main Merge]
B[CI Build]
C[Docker Image<br/>Commit SHA]
D[Docker Hub]
E[Production Deploy 실행]
F[GitHub OIDC]
G[현재 Task Definition 확인]
H[신규 Task Definition 등록]
I[ECS Service Update]
J[신규 ECS Task 실행]
K[Health Check / Smoke Check]
L[Deployment Success]
M[Rollback]
N[Previous Task Definition]

A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
G --> H
H --> I
I --> J
J --> K

K -->|Success| L
K -->|Failure| M
M --> N
N --> I
```

---

# 7. Backend 배포 절차

Backend 배포는 다음 순서로 진행한다.

```text
배포 실행
    ↓
현재 Task Definition Revision 확인
    ↓
이전 정상 Revision 기록
    ↓
새 Commit SHA Image로 Task Definition 등록
    ↓
ECS Service Update
    ↓
기존 Backend Task 종료
    ↓
신규 Backend Task 시작
    ↓
Container Health Check
    ↓
HTTP Health Check
    ↓
Smoke Check
```

배포 전에 현재 사용 중인 Task Definition Revision을 기록해 두는 이유는 신규 Version에 문제가 생겼을 때 바로 이전 Version으로 되돌리기 위해서다.

---

# 8. 배포 검증

신규 Task가 실행됐다고 해서 바로 배포 성공으로 보지는 않는다.

Task와 Container가 정상적으로 실행되고 실제 요청까지 처리할 수 있는지 확인한 뒤 배포를 완료한다.

## 8-1. Backend

Backend는 다음 항목을 확인한다.

### ECS Task 상태

```text
RUNNING
```

신규 Task가 정상적으로 실행 중인지 확인한다.

### Container Health Check

```text
HEALTHY
```

ECS Task Definition에 설정한 Container Health Check를 통과했는지 확인한다.

### HTTP Health Check

```text
GET /health

HTTP 200
```

`/health` Endpoint를 통해 Spring Boot Application이 HTTP 요청을 정상적으로 처리할 수 있는지 확인한다.

Health Check에는 외부 API의 상태를 포함하지 않는다.

외부 API가 일시적으로 장애가 발생했을 때 Backend 자체 장애로 판단하면 정상적인 Container까지 반복해서 재시작될 수 있기 때문이다.

### Smoke Check

V1에서는 별도의 E2E Test Code를 작성하지 않는다.

대신 배포가 끝난 직후 GitHub Actions에서 최소한의 HTTP 요청을 보내 실제 Application에 접근할 수 있는지 확인한다.

기본적으로 `/health`를 확인하고, 운영 데이터에 영향을 주지 않는 조회 API가 있다면 추가로 확인할 수 있다.

Smoke Check는 기능 전체를 검증하기 위한 Test라기보다 **배포 직후 Application이 최소한의 요청을 처리할 수 있는지 확인하기 위한 절차**로 사용한다.

---

## 8-2. AI

AI Task에는 FastAPI와 AI Worker가 같이 실행된다.

두 Container는 동작 방식이 다르기 때문에 Health Check도 각각 다르게 구성한다.

### FastAPI

FastAPI는 HTTP Server이므로 `/health` Endpoint를 사용한다.

```text
GET /health
       ↓
HTTP 200
       ↓
FastAPI HEALTHY
```

Backend와 마찬가지로 LLM API 등의 외부 서비스 상태는 Health Check에 포함하지 않는다.

외부 서비스 장애 때문에 정상적으로 동작 중인 FastAPI Container까지 재시작되는 것을 막기 위해서다.

### AI Worker

AI Worker는 HTTP Server가 아니라 SQS Message를 Long Polling하는 Process이다.

따라서 별도의 HTTP Endpoint를 만들기보다 Worker가 정상적으로 실행 중인지 Heartbeat 파일을 이용해 확인한다.

```text
Worker Polling 정상
       ↓
Heartbeat 갱신
       ↓
HEALTHY
```

Worker가 정상적으로 Polling Loop를 돌고 있다면 Heartbeat 파일을 주기적으로 갱신한다.

일정 시간 동안 Heartbeat가 갱신되지 않으면 Worker가 멈춘 것으로 판단한다.

```text
Worker Polling 중단
       ↓
Heartbeat 갱신 중단
       ↓
UNHEALTHY
       ↓
ECS Task 교체
```

Heartbeat는 Worker Process가 살아 있는지를 확인하는 용도다.

실제 AI 작업이 밀리고 있는지는 별도로 SQS 지표를 확인한다.

- 대기 중인 Message 수
- 가장 오래 대기한 Message 시간

AI 배포는 다음 상태를 모두 확인한 뒤 성공으로 판단한다.

```text
AI Task RUNNING
       +
FastAPI /health 정상
       +
AI Worker Heartbeat 정상
       ↓
배포 성공
```

---

# 9. Rollback

배포 실패 시 이전에 정상적으로 실행했던 Task Definition과 Docker Image를 다시 사용한다.

## 9-1. Task 실행 실패

ECS Service에는 Deployment Circuit Breaker와 Rollback을 활성화한다.

```text
Deployment Circuit Breaker
Enable: true
Rollback: true
```

신규 Task가 정상적으로 실행되지 않거나 Health Check를 통과하지 못하면 해당 Deployment를 실패로 판단하고 이전 정상 Deployment로 복구한다.

---

## 9-2. Smoke Check 실패

Container가 `HEALTHY` 상태라고 하더라도 외부에서 실제 요청을 보냈을 때 문제가 발생할 수 있다.

```text
Container HEALTHY
       ↓
HTTP 요청 실패
```

이 경우에는 배포 전에 저장해 둔 이전 Task Definition Revision으로 되돌린다.

```text
New Version Deploy
       ↓
Smoke Check Failure
       ↓
Previous Task Definition
       ↓
ECS Service Update
       ↓
Previous Version 실행
```

---

## 9-3. Rollback Image

Rollback할 때 Docker Image를 다시 Build하지 않는다.

이미 정상적으로 운영했던 Image를 그대로 사용한다.

예를 들어 현재 배포가 다음과 같다고 가정한다.

```text
audigo-backend:sha-bbbb222
```

신규 Version에 문제가 생기면 이전 정상 Version으로 되돌린다.

```text
audigo-backend:sha-aaaa111
```

따라서 Docker Hub에서 최소한 다음 두 Version은 삭제하지 않는다.

- 현재 운영 중인 Image
- 이전에 정상적으로 운영했던 Image

---

# 10. 배포 실패 확인 및 알림

## 10-1. GitHub Actions

배포 과정에서 다음 단계가 실패하면 GitHub Actions Workflow도 실패 처리한다.

- AWS 인증
- Task Definition 등록
- ECS Service Update
- 신규 Task 실행
- Service Stable 확인
- Health Check
- Smoke Check
- Rollback

배포에 실패하면 GitHub Actions Log를 통해 어느 단계에서 문제가 발생했는지 확인한다.

---

## 10-2. AWS Monitoring

배포 이후 발생하는 운영 장애는 기존에 구성한 CloudWatch, EventBridge, SNS를 사용한다.

다음과 같은 상황이 발생하면 Cloud 담당자에게 Email로 알림을 보낸다.

- ECS Task 비정상 종료
- Backend 5xx 증가
- AI Job 실패 증가
- SQS Message 적체
- EC2 장애
- Container Health Check 실패에 따른 Task 교체

GitHub Actions는 **배포 과정의 실패**를 확인하고, AWS Monitoring은 **배포 이후 운영 중 발생하는 장애**를 확인하는 용도로 나눈다.

---

# 11. Secret 관리

CI/CD에서 사용하는 인증 정보와 Application에서 사용하는 Secret을 분리해서 관리한다.

| 종류 | 저장 위치 |
| --- | --- |
| Application Secret | AWS Secrets Manager |
| AWS 배포 인증 | GitHub OIDC + IAM Role |
| Docker Hub Push Token | GitHub Actions Secret |

Application Secret에는 다음과 같은 값이 포함된다.

- DB Password
- Redis Password
- JWT Secret
- OAuth Client Secret
- LLM API Key

이 값들은 Docker Image에 포함하지 않는다.

다음과 같이 Dockerfile에 Secret을 직접 넣거나 `.env` 파일을 Image에 복사하지 않는다.

```text
ENV DB_PASSWORD=...
COPY .env ...
```

Application에서 사용하는 Secret은 ECS Task가 실행될 때 AWS Secrets Manager에서 가져와 Container에 전달한다.

---

# 12. 전체 CI/CD 흐름

전체 CI/CD 흐름은 다음과 같다.

```mermaid
flowchart LR

DEV[Developer]
PR[Pull Request]
CI[GitHub Actions CI]
BUILD[Application Build]
IMG[ARM64 Docker Build]
HUB[Docker Hub]
APPROVAL[Production Deploy 실행]
CD[GitHub Actions CD]
OIDC[GitHub OIDC]
ECS[ECS on EC2]
CHECK[Health / Smoke Check]
ROLLBACK[Previous Task Definition]

DEV --> PR
PR --> CI
CI --> BUILD
BUILD --> IMG

IMG -->|PR 성공| PR
IMG -->|Main Merge| HUB

HUB --> APPROVAL
APPROVAL --> CD
CD --> OIDC
OIDC --> ECS
ECS --> CHECK

CHECK -->|Success| ECS
CHECK -->|Failure| ROLLBACK
ROLLBACK --> ECS
```

---

# 13. 현재 CI/CD 구조의 한계

현재 구조는 V1에서 빠르게 배포 환경을 만들고 운영 부담을 줄이는 것을 우선해서 설계했다.

그만큼 다음과 같은 한계가 있다.

| 한계 | 현재 영향 |
| --- | --- |
| 자동화 Test 미사용 | Build에는 성공하지만 기능 오류를 CI에서 발견하지 못할 수 있음 |
| 단일 Backend Task | 배포 중 짧은 Downtime 발생 |
| 단일 AI Task | FastAPI나 Worker 중 하나에 문제가 생겨도 Task 전체가 재시작됨 |
| 단일 EC2 | EC2 자체 장애가 발생하면 Application Rollback만으로 복구할 수 없음 |
| ALB 미사용 | Traffic Switching을 이용한 Blue-Green 배포가 어려움 |
| 신규/기존 Task 동시 실행 어려움 | 무중단 Rolling 배포가 어려움 |
| Worker Heartbeat | Process 생존은 확인하지만 실제 AI Job 성공까지 보장하지 않음 |
| Docker Hub Public | Application Image가 공개됨 |
| 수동 Production 배포 | 배포할 때 Cloud 담당자가 직접 실행해야 함 |
| DB Migration | Application Rollback과 DB Schema Rollback을 함께 처리하기 어려울 수 있음 |
| Smoke Check 범위 제한 | 전체 기능의 정상 여부까지 확인하지 못함 |
