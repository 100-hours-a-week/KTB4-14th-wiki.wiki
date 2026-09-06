# 3단계. CD 파이프라인 설계

> 이 페이지에서는 `main`에 반영된 Source Code를 운영용 Docker Image로 Build하고 Docker Hub에 Push한 뒤 ECS에 배포하는 과정을 정의한다.

# 0. CD 구성 이유

V1에서는 기능 수정과 배포가 자주 이루어질 것으로 예상한다.

배포할 때마다 개발자가 EC2에 직접 접속해 Image를 교체하면 배포 방법이 사람마다 달라질 수 있고, 반복되는 작업에서 실수가 발생할 수 있다.

따라서 실제 배포 과정은 GitHub Actions를 이용해 자동화한다.

다만 Production 배포 시점까지 자동화하지는 않는다.

`develop → main` Pull Request에서 배포할 변경사항을 정리하고, `main`에 Merge된 이후 Cloud 담당자가 배포 시점을 결정해 CD Workflow를 직접 실행한다.

따라서 V1에서는 **Continuous Delivery 방식**으로 운영한다.

```text
feat/*
   ↓ PR
develop
   ↓ PR
main
   ↓
배포 대기
   ↓
Cloud 담당자 수동 실행
   ↓
Production Deploy
```

---

# 1. CD 적용 방식

## 최종 결정

- **CD:** GitHub Actions
- **실행 방식:** `workflow_dispatch`
- **배포 Source:** `main`에 반영된 Commit
- **배포 담당:** Cloud 담당자
- **Image Build:** Docker Buildx
- **Image Architecture:** `linux/arm64`
- **Registry:** Docker Hub Public
- **Image Tag:** Commit SHA + Semantic Version

CI에서는 `feat/* → develop` Pull Request에서 Docker Build 가능 여부만 확인한다.

실제 운영에 사용할 Docker Image는 CD를 실행할 때 다시 Build한다.

```text
CI

feat/* → develop PR
        ↓
Docker Build
        ↓
Success / Failure
        ↓
Docker Hub Push X
```

```text
CD

main
 ↓
Cloud 담당자 배포 실행
 ↓
Docker Build
 ↓
Tag 지정
 ↓
Docker Hub Push
 ↓
ECS Deploy
```

---

# 2. CD Trigger 및 배포 Version

Production 배포는 `main` Merge만으로 자동 실행하지 않는다.

Cloud 담당자가 GitHub Actions의 CD Workflow를 직접 실행한다.

CD 실행 시 다음 두 값을 기준으로 배포 Version을 정한다.

- 배포할 `main` Commit SHA
- Release Version

예를 들어 다음 Commit을 `v1.0.0`으로 배포한다고 가정한다.

```text
Commit SHA
a12bc34

Release Version
v1.0.0
```

CD는 해당 Commit을 Checkout한 뒤 Docker Image를 Build한다.

이를 통해 CI에서 검증했던 코드와 다른 Branch의 코드가 운영에 배포되지 않도록 한다.

---

# 3. Docker Image Build

Dockerfile은 Source Code만 있으면 최종 Runtime Image까지 만들 수 있도록 구성한다.

따라서 CD에서도 별도의 Application Build 단계를 두지 않고 Docker Build를 수행한다.

```text
Source Checkout
      ↓
Docker Buildx
      ↓
Dependency 설치
      ↓
Application Build
      ↓
ARM64 Runtime Image 생성
```

운영 ECS EC2가 `t4g` 기반 ARM64 Architecture이므로 다음 Platform으로 Build한다.

```text
linux/arm64
```

CI에서도 동일한 Docker Build 과정을 사용하지만, CI에서 Build한 Image를 그대로 가져오지는 않는다.

Production 배포에서는 선택한 `main` Commit을 다시 Checkout하여 운영 Image를 새로 Build한다.

---

# 4. Docker Image 관리

## 4-1. Registry

Docker Image는 Docker Hub Public에서 관리한다.

Repository는 다음과 같이 사용한다.

```text
Docker Hub

audigo-backend
audigo-ai
```

Docker Hub Push에 사용하는 Access Token은 GitHub Actions Secret에 저장한다.

Application Secret은 Docker Image에 포함하지 않는다.

---

## 4-2. Image Tag

CD에서 Docker Image를 한 번 Build한 뒤 **같은 Image에 두 개의 Tag를 지정한다.**

Backend 예시는 다음과 같다.

```text
audigo-backend:sha-a12bc34
audigo-backend:v1.0.0
```

AI도 동일한 방식으로 관리한다.

```text
audigo-ai:sha-a12bc34
audigo-ai:v1.0.0
```

두 Tag는 서로 다른 Image를 만드는 것이 아니라 동일한 Image를 가리킨다.

---

## 4-3. Commit SHA Tag

Commit SHA는 Docker Image와 실제 Source Code를 연결하기 위해 사용한다.

```text
Docker Image
     ↓
sha-a12bc34
     ↓
GitHub Commit
```

운영 장애가 발생했을 때 실제 어떤 코드가 배포되어 있는지 확인할 수 있다.

ECS Task Definition에서는 배포 대상을 명확하게 추적하기 위해 SHA Tag를 기준으로 Image를 지정한다.

---

## 4-4. Semantic Version

Semantic Version은 Release를 사람이 쉽게 구분하기 위해 사용한다.

```text
v1.0.0
v1.0.1
v1.1.0
v2.0.0
```

기본 기준은 다음과 같다.

```text
v1.0.0
│ │ └─ Patch
│ └─── Minor
└───── Major
```

- 버그 수정: `v1.0.0 → v1.0.1`
- 기능 추가: `v1.0.0 → v1.1.0`
- 호환되지 않는 큰 변경: `v1.0.0 → v2.0.0`

이미 사용한 Release Version은 다른 Image에 다시 사용하지 않는다.

---

## 4-5. `latest` 사용 여부

운영 배포에서는 `latest` Tag를 사용하지 않는다.

`latest`는 Image 내용이 변경되어도 Tag 이름이 같기 때문에 실제 어떤 Version이 배포되어 있는지 확인하기 어렵다.

따라서 다음 두 Tag를 사용한다.

```text
Source 추적
→ sha-a12bc34

Release 확인
→ v1.0.0
```

---

## 4-6. Image 보관

Rollback을 위해 최소한 다음 Image는 삭제하지 않는다.

- 현재 운영 중인 Version
- 이전 정상 Version

V1에서는 Image 생성량이 많지 않기 때문에 그 외 오래된 Image는 필요에 따라 정리한다.

---

# 5. Docker Hub Push

Docker Image Build가 성공하면 SHA와 Semantic Version Tag를 지정한 뒤 Docker Hub에 Push한다.

```text
Docker Build
     ↓
동일 Image
├─ sha-a12bc34
└─ v1.0.0
     ↓
Docker Hub Push
```

Docker Build 또는 Push에 실패하면 ECS 배포 단계로 진행하지 않는다.

따라서 Registry에 정상적인 운영 Image가 생성된 경우에만 실제 ECS 배포를 시작한다.

---

# 6. AWS 배포 인증

Docker Hub Push가 끝난 뒤 GitHub Actions에서 AWS에 접근한다.

AWS Access Key를 GitHub에 장기간 저장하지 않고 GitHub OIDC를 통해 IAM Deploy Role을 사용한다.

```text
GitHub Actions
      ↓
GitHub OIDC
      ↓
AWS IAM Deploy Role
      ↓
ECS
```

Deploy Role에는 ECS 배포에 필요한 권한만 부여한다.

DB Password, JWT Secret, OAuth Secret, LLM API Key 등 Application Secret은 GitHub Actions에서 관리하지 않는다.

Application Secret은 AWS Secrets Manager에서 관리하고 ECS Task 실행 시 Container에 전달한다.

---

# 7. CD 배포 대상

Application CD 대상은 Backend와 AI ECS Service이다.

```text
Backend ECS Service
AI ECS Service
```

MySQL과 Redis는 일반적인 Application CD 대상에 포함하지 않는다.

DB 또는 Redis 설정 변경이 필요한 경우에는 별도의 운영 작업으로 진행한다.

DB Schema Migration도 Application 배포와 구분해서 관리한다.

---

# 8. ECS 배포 전략

## 최종 결정

V1에서는 Blue-Green이나 Canary 배포를 사용하지 않는다.

현재 환경은 다음과 같다.

- Backend / AI 역할별 단일 EC2
- ECS Service `desiredCount: 1`
- ALB 미사용
- Multi-AZ 미구성
- 기존 Task와 신규 Task를 동시에 실행할 여유 자원을 보장하지 않음
- `bridge` Network Mode와 고정 Host Port 사용

기존 Task가 고정 Host Port를 사용하고 있기 때문에 동일한 Port를 사용하는 신규 Task를 동시에 실행하지 않는다.

기존 Task를 종료한 뒤 신규 Task를 실행한다.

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

ECS Service는 다음 방향으로 구성한다.

```text
desiredCount: 1
minimumHealthyPercent: 0
maximumPercent: 100
```

따라서 배포 과정에서 짧은 Downtime이 발생할 수 있다.

V1에서는 무중단 배포를 위해 추가 EC2나 ALB를 구성하기보다 짧은 배포 중단을 허용하고 비용과 운영 복잡도를 줄인다.

---

# 9. 전체 CD Pipeline

```mermaid
flowchart TD

A[main]
B[Cloud 담당자 수동 배포]
C[배포 Commit Checkout]
D[Docker Buildx<br/>linux/arm64]
E[SHA + Semantic Version Tag]
F[Docker Hub Push]
G[GitHub OIDC]
H[현재 Task Definition 확인]
I[신규 Task Definition 등록]
J[ECS Service Update]
K[신규 ECS Task 실행]
L[Health / Smoke Check]
M[Deployment Success]
N[Rollback]
O[Previous Task Definition]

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
K --> L

L -->|Success| M
L -->|Failure| N
N --> O
O --> J
```

---

# 10. Backend 배포 검증

Backend는 신규 Task가 실행된 뒤 다음 항목을 확인한다.

## ECS Task

```text
RUNNING
```

## Container Health Check

```text
HEALTHY
```

## HTTP Health Check

```text
GET /health

HTTP 200
```

Application 내부 Health Check에는 외부 API 상태를 포함하지 않는다.

외부 서비스의 일시적인 장애 때문에 정상적인 Backend Container가 재시작되는 것을 막기 위해서다.

## Smoke Check

배포 후 GitHub Actions에서 Backend의 공개 HTTPS Endpoint를 호출한다.

```text
https://<Backend Domain>/health
```

이를 통해 Application Process뿐 아니라 실제 외부 요청이 Backend까지 도달할 수 있는지도 확인한다.

Smoke Check는 기능 전체를 검증하기 위한 Test가 아니라 **배포 직후 Application에 정상적으로 접근할 수 있는지 확인하는 과정**으로 사용한다.

---

# 11. AI 배포 검증

AI Task는 현재 구성한 Container별 Health Check를 기준으로 확인한다.

FastAPI는 HTTP Health Endpoint를 확인한다.

```text
GET /health
      ↓
HTTP 200
```

AI Worker는 SQS Polling Process가 정상적으로 실행되고 있는지 Heartbeat를 통해 확인한다.

```text
Worker Polling
     ↓
Heartbeat 갱신
     ↓
HEALTHY
```

실제 AI 작업 적체 여부는 Health Check와 별도로 다음 SQS 지표를 확인한다.

- 대기 Message 수
- 가장 오래 대기한 Message 시간

> AI의 FastAPI / Worker 최종 실행 구조가 변경되면 이 부분도 함께 수정한다.

---

# 12. Rollback

신규 Version 배포에 실패하면 이전에 정상적으로 사용했던 Task Definition과 Docker Image를 다시 사용한다.

```text
New Version
     ↓
Deployment Failure
     ↓
Previous Task Definition
     ↓
Previous Docker Image
     ↓
ECS Service Update
```

Rollback 과정에서는 Docker Image를 다시 Build하지 않는다.

Docker Hub에 이미 저장되어 있는 이전 정상 Image를 사용한다.

예를 들어:

```text
현재 배포 시도
v1.0.1
sha-bbbb222

        ↓ 실패

이전 정상 Version
v1.0.0
sha-aaaa111
```

ECS에서는 이전 Task Definition이 참조하던 SHA Image로 복구한다.

---

# 13. CD 실패 처리

다음 단계에서 실패하면 CD Workflow를 실패 처리한다.

| 실패 단계 | 처리 |
| --- | --- |
| Source Checkout 실패 | 배포 중단 |
| Docker Build 실패 | Docker Hub Push 및 ECS 배포 중단 |
| Docker Hub Login 실패 | 배포 중단 |
| Docker Hub Push 실패 | ECS 배포 중단 |
| AWS 인증 실패 | ECS 배포 중단 |
| Task Definition 등록 실패 | 기존 Service 유지 |
| ECS Service Update 실패 | 배포 실패 |
| 신규 Task 실행 실패 | Rollback |
| Health Check 실패 | Rollback |
| Smoke Check 실패 | Rollback |

실패한 단계는 GitHub Actions Log에서 확인한다.

배포 이후 발생하는 운영 장애는 기존 CloudWatch, EventBridge, SNS Monitoring을 사용한다.

---

# 14. Frontend 배포

Frontend는 Backend와 AI의 GitHub Actions CD에 포함하지 않는다.

기존 Vercel Git Integration을 사용한다.

```text
develop
   ↓
Vercel Preview

main
   ↓
Vercel Production
```

Backend와 AI는 GitHub Actions를 통해 Docker Image를 Build하고 ECS에 배포하며, Frontend는 Vercel의 배포 흐름을 유지한다.

---

# 15. 전체 CI/CD 흐름

```mermaid
flowchart TD

A[feat Branch]
B[PR → develop]
C[CI Docker Build 검증]
D[develop]
E[PR → main]
F[main]
G[Cloud 담당자 CD 수동 실행]
H[배포 Commit Checkout]
I[ARM64 Docker Build]
J[SHA + Semantic Version]
K[Docker Hub Push]
L[ECS Deploy]
M[Health / Smoke Check]
N[Deployment Success]
O[Rollback]

A --> B
B --> C
C -->|Success| D

D --> E
E --> F

F --> G
G --> H
H --> I
I --> J
J --> K
K --> L
L --> M

M -->|Success| N
M -->|Failure| O
O --> L
```

---

# 16. 현재 CD 구조의 한계

현재 구조는 CI와 CD에서 Docker Build를 각각 수행한다.

CI에서는 `develop`에 Merge하기 전에 Build 가능한지 검증하고, CD에서는 실제 배포할 `main` Commit을 기준으로 운영 Image를 다시 Build한다.

따라서 Docker Build 시간이 중복될 수 있다.

또한 같은 Commit을 사용하더라도 CI와 CD 사이에 Base Image나 외부 Dependency가 변경되면 Build 결과가 달라질 가능성이 있다.

V1에서는 Dockerfile과 Dependency Version을 가능한 한 명확하게 관리하고, CD에서는 반드시 배포 대상으로 지정한 Commit SHA를 Checkout해서 Build한다.

현재는 **CI는 Docker Build 검증, CD는 운영 Image 생성·Version 관리·Docker Hub Push·ECS 배포​**로 역할을 나누어 관리한다.