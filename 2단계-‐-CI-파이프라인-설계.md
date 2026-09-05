# 2단계. CI(지속적 통합) 파이프라인 설계

## 0. 설계 범위와 전제

Audigo V1의 Backend와 AI 애플리케이션은 GitHub에서 Source Code를 관리하고, Docker Image를 실제 배포에 사용하는 Artifact로 사용한다.

CI를 설계할 때는 다음 조건을 기준으로 한다.

- **Source Repository:** GitHub
- **Container Registry:** Docker Hub Public
- **운영 Image Architecture:** `arm64`
- **V1 자동화 Test:** Unit / Integration Test 미적용

V1에서는 개발 기간이 짧기 때문에 자동화된 Test Code를 별도로 작성하지 않는다.

따라서 이번 CI에서는 비즈니스 로직이 정확한지까지 검증하기보다, **현재 코드가 정상적으로 Build되고 운영 환경에서 실행할 Docker Image를 만들 수 있는 상태인지 확인하는 것**을 우선한다.

CI의 결과물은 서버에 직접 올리는 Build File이 아니라 Git Commit과 연결된 Docker Image이다.

```text
Source Code
    ↓
Application Build
    ↓
Docker Image Build
    ↓
Docker Hub
```

---

# 1. CI 도구 선택

## 1-1. CI 도구 비교

CI 도구는 다음 네 가지를 비교했다.

- GitHub Actions
- Jenkins
- GitLab CI/CD
- AWS CodeBuild

CI 역시 기존 인프라를 선택할 때 사용했던 기준과 동일하게 **빠른 구축, 낮은 비용, 낮은 운영 복잡도​**를 중요하게 봤다.

현재 Source Code가 GitHub에 있고, 운영 환경이 ARM64 기반이기 때문에 GitHub 연동 여부와 Docker Image Build, ARM64 대응 여부도 함께 확인했다.

| 기준 | GitHub Actions | Jenkins | GitLab CI/CD | AWS CodeBuild |
| --- | --- | --- | --- | --- |
| GitHub Repository 연동 | 매우 높음 | 별도 연동 필요 | GitLab 사용 시 유리 | GitHub Source 연동 가능 |
| 초기 구축 난이도 | 낮음 | 높음 | 낮음~중간 | 중간 |
| 별도 CI Server | 필요 없음 | 필요 | Hosted Runner 사용 시 불필요 | 필요 없음 |
| 운영 및 유지보수 | 낮음 | 높음 | 낮음~중간 | 낮음 |
| 추가 비용 부담 | 낮음 | CI Server 비용 발생 | 사용 방식에 따라 발생 | Build 사용량에 따라 발생 |
| Docker Build | 가능 | 가능 | 가능 | 가능 |
| ARM64 대응 | Buildx 사용 | Runner 구성 필요 | Runner 구성 필요 | ARM Build 환경 제공 |
| AWS 연계 | OIDC/IAM 연동 가능 | 별도 Credential 설정 | 별도 설정 필요 | AWS Native |
| Pipeline 자유도 | 높음 | 매우 높음 | 높음 | 높음 |
| 현재 V1 적합성 | 높음 | 낮음 | 낮음 | 중간~높음 |

### Jenkins

Jenkins는 Pipeline을 자유롭게 구성할 수 있고 Plugin이 많아 복잡한 CI 환경을 만들기에는 유리하다.

다만 사용하기 위해서는 Jenkins Server와 Build Agent를 직접 구성해야 하고, 이후에도 Plugin과 Credential, Jenkins Version 등을 계속 관리해야 한다.

Jenkins 자체는 무료이지만 실행할 Server도 필요하기 때문에 추가 인프라 비용도 발생한다.

현재 V1에서 필요한 CI는 Application Build와 Docker Image Build 정도이다.

이 정도의 Pipeline을 위해 Jenkins Server까지 별도로 운영하는 것은 Jenkins의 높은 자유도를 활용하는 것보다 관리해야 할 부분을 더 늘리는 결과가 된다고 판단했다.

따라서 V1에서는 Jenkins를 사용하지 않는다.

---

### GitLab CI/CD

GitLab CI/CD는 GitLab Repository를 함께 사용하면 Source Code와 CI/CD를 한 플랫폼에서 관리할 수 있다는 장점이 있다.

Hosted Runner를 사용하면 Jenkins처럼 별도의 CI Server를 직접 구축할 필요도 없다.

하지만 현재 우리 팀은 이미 GitHub를 Source Repository로 사용하고 있다.

GitLab CI/CD를 사용하려면 기존 Repository를 GitLab으로 이전하거나 GitHub와 GitLab을 함께 관리해야 한다.

현재 GitHub 환경에서 필요한 CI 기능을 모두 구현할 수 있기 때문에 CI를 위해 Source 관리 환경을 추가로 변경할 이유는 크지 않다고 판단했다.

따라서 GitLab CI/CD도 이번 V1에서는 제외한다.

---

### AWS CodeBuild

AWS CodeBuild는 AWS에서 제공하는 관리형 Build 서비스로 별도의 Build Server를 운영할 필요가 없다.

또한 ARM64 Build 환경을 제공하기 때문에 현재 사용하는 `t4g` 기반 EC2와 같은 Architecture 환경에서 Build할 수 있다는 장점이 있다.

ECR이나 ECS 등 AWS 서비스와 연결하기에도 편하기 때문에 전체 CI/CD를 AWS 중심으로 구성한다면 좋은 선택지가 될 수 있다.

하지만 현재는 Source Code를 GitHub에서 관리하고 Docker Hub를 Registry로 사용하고 있다.

CodeBuild까지 추가하면 다음과 같은 설정을 별도로 관리해야 한다.

- CodeBuild Project
- IAM Role
- GitHub Source 연동
- Build 설정
- CodeBuild 사용량 및 비용

현재 필요한 ARM64 Docker Image는 GitHub Actions에서도 Docker Buildx를 이용해 만들 수 있다.

따라서 V1에서는 CodeBuild를 추가해야만 해결할 수 있는 문제가 없고, 기존 GitHub 환경을 그대로 활용하는 쪽이 더 단순하다고 판단했다.

AWS CodeBuild는 현재 구조에서는 차선책으로 둔다.

---

## 1-2. GitHub Actions 선택

### 최종 결정

- **CI Platform:** GitHub Actions
- **실행 환경:** GitHub-hosted Runner
- **Container Build:** Docker Buildx
- **Registry:** Docker Hub

GitHub Actions를 선택한 가장 큰 이유는 현재 사용하고 있는 GitHub Repository를 그대로 활용할 수 있기 때문이다.

별도의 CI Server를 만들지 않고 Repository 내부에 Workflow를 작성하는 것만으로 Pull Request나 Main Branch Push를 기준으로 CI를 실행할 수 있다.

또한 V1에서 필요한 다음 작업을 모두 처리할 수 있다.

- Pull Request Trigger
- Main Branch Trigger
- Application Build
- Docker Image Build
- ARM64 Docker Image Build
- Docker Hub Push
- 이후 AWS CD Pipeline 연계

전체 흐름은 다음과 같다.

```text
GitHub Repository
        ↓
GitHub Actions
        ↓
Application Build
        ↓
ARM64 Docker Image Build
        ↓
Docker Hub
```

GitHub Actions에도 단점은 있다.

GitHub 플랫폼에 의존하게 되고, Private Repository에서는 제공되는 Runner 사용량을 초과하면 추가 비용이 발생할 수 있다.

또한 Jenkins나 직접 운영하는 Runner와 비교하면 Build 환경을 세밀하게 제어하는 데는 한계가 있다.

하지만 현재 V1에서는 GPU Build 환경이나 사내 Network, 대규모 병렬 Build와 같은 특수한 요구사항이 없다.

Application Build와 ARM64 Docker Image Build 정도가 주요 작업이기 때문에 GitHub Actions로 충분하다.

따라서 **현재 GitHub 환경을 그대로 활용하면서 별도의 CI Server를 운영하지 않아도 되고, 빠르게 구축할 수 있다는 점을 기준으로 GitHub Actions를 선택한다.**

---

# 2. CI Trigger 정책

## 2-1. 최종 결정

| Trigger | 실행 작업 | Docker Push | 목적 |
| --- | --- | --- | --- |
| Pull Request → Main | Application Build → Docker Build | X | Build 또는 Image 생성이 불가능한 코드 Merge 방지 |
| Main Branch Push | Application Build → Docker Build | O | 실제 배포에 사용할 Docker Image 생성 |
| Tag | V1에서는 미사용 | - | 추후 Semantic Version 사용 시 검토 |

---

## 2-2. Pull Request

Main Branch로 들어오는 Pull Request가 생성되거나 코드가 변경되면 CI를 실행한다.

```text
Pull Request
     ↓
Application Build
     ↓
Docker Image Build
     ↓
Success
     ↓
Merge 가능
```

Application Build나 Docker Image Build에 실패하면 CI도 실패 처리한다.

PR 단계에서는 Docker Image가 실제로 만들어지는지만 확인하고 Docker Hub에는 Push하지 않는다.

Main에 반영되지 않은 코드까지 계속 Registry에 저장하면 실제로 사용하지 않는 Image가 쌓일 수 있기 때문이다.

따라서 PR 단계의 목적은 **현재 변경사항으로 배포 가능한 Image를 만들 수 있는지 확인하는 것**이다.

---

## 2-3. Main Branch Merge

Pull Request가 승인되어 Main Branch에 반영되면 다시 CI를 실행한다.

```text
Main Merge
    ↓
Application Build
    ↓
Docker Image Build
    ↓
Docker Hub Push
```

PR에서는 Image Build 가능 여부까지만 확인했지만, Main Branch에서는 Build한 Image를 Docker Hub까지 Push한다.

이 Image가 이후 CD에서 실제 배포 대상으로 사용된다.

Docker Image Tag에는 해당 Source Code의 Git Commit SHA를 사용한다.

```text
Git Commit
    ↕
Docker Image Tag
```

이를 통해 현재 운영 중인 Docker Image가 어떤 코드에서 생성되었는지 확인할 수 있도록 한다.

---

# 3. CI Pipeline

전체 CI 흐름은 다음과 같다.

```mermaid
flowchart TD

A[Pull Request / Main Push]
B[Source Checkout]
C[Application Build]
D[Docker Image Build<br/>linux/arm64]
E{Trigger}
F[CI Success]
G[Docker Hub Login]
H[Docker Hub Push<br/>Commit SHA Tag]
I[CI Failure]

A --> B
B --> C

C -->|Success| D
C -->|Failure| I

D -->|Success| E
D -->|Failure| I

E -->|Pull Request| F
E -->|Main Push| G

G --> H
H --> F
```

Pull Request와 Main Branch 모두 동일하게 Application Build와 Docker Image Build를 수행한다.

차이는 Main Branch에서만 Docker Hub Push를 수행한다는 점이다.

---

# 4. CI 단계별 구성

## 4-1. Application Build

Docker Image를 만들기 전에 Application 자체를 정상적으로 Build할 수 있는지 확인한다.

### Backend

Backend에서는 다음 부분을 확인한다.

- Application Build 성공 여부
- Dependency 설치 및 Resolve 가능 여부
- Build Artifact 생성 여부
- Build에 필요한 파일 존재 여부

실제 Build 명령은 Backend에서 사용하는 Build Tool에 맞춰 Workflow에 작성한다.

V1에서는 별도의 Unit Test와 Integration Test는 실행하지 않는다.

---

### AI

AI에서는 다음 부분을 확인한다.

- Python Dependency 설치 가능 여부
- Application 실행에 필요한 파일 존재 여부
- Docker Image를 만드는 데 필요한 Dependency 구성 여부

AI에서는 FastAPI와 AI Worker를 하나의 AI Application Image로 관리한다.

V1에서는 AI Unit Test나 실제 LLM API를 호출하는 Integration Test는 CI에 포함하지 않는다.

---

## 4-2. Docker Image Build

Application Build가 정상적으로 끝나면 실제 운영에 사용할 Docker Image를 Build한다.

현재 ECS on EC2에서 사용하는 Instance는 `t4g` 기반의 ARM64 Architecture이다.

따라서 CI에서 생성하는 Docker Image 역시 ARM64에서 실행할 수 있어야 한다.

GitHub Actions에서는 Docker Buildx를 사용해 다음 Platform을 대상으로 Image를 Build한다.

```text
linux/arm64
```

이를 통해 개발자의 Local 환경 Architecture와 운영 EC2의 Architecture 차이로 인해 Image가 실행되지 않는 문제를 줄인다.

PR에서는 Image가 정상적으로 Build되는지만 확인하고, Main Branch에서는 Build한 Image를 Docker Hub로 Push한다.

---

# 5. Docker Image 관리

## 5-1. Registry

### 최종 결정

- **Registry:** Docker Hub Public
- **운영 Secret 포함:** 하지 않음
- **Docker Hub Push 인증:** GitHub Actions Secret에 Docker Hub Access Token 저장

Application Secret은 Docker Image 내부에 포함하지 않는다.

운영 환경에서 사용하는 Secret은 ECS Task가 시작될 때 AWS Secrets Manager에서 가져와 환경변수로 주입한다.

Docker Image에는 다음과 같은 실행에 필요한 내용만 포함한다.

- Application Code
- Runtime
- Dependency
- 일반 설정

---

## 5-2. Repository 구성

Docker Hub에는 Backend와 AI Image를 각각 관리한다.

```text
Docker Hub

audigo-backend
audigo-ai
```

Backend는 `audigo-backend` Image를 사용한다.

AI는 V1에서 FastAPI와 AI Worker를 별도 Image로 나누지 않고 하나의 `audigo-ai` Image를 사용한다.

```text
audigo-ai:<commit-sha>
        ↓
AI ECS Task
├─ FastAPI Container
│   └─ FastAPI 실행 Command
│
└─ AI Worker Container
    └─ SQS Worker 실행 Command
```

FastAPI와 AI Worker는 같은 Image를 사용하지만 ECS Task Definition에서 실행 Command를 각각 다르게 지정한다.

V1에서는 Image와 Task를 추가로 분리하기보다 하나의 AI Image와 Task로 관리하여 구조를 단순하게 유지한다.

---

## 5-3. Tag 정책

Docker Image Tag는 Git Commit SHA를 기준으로 생성한다.

예를 들어 다음과 같이 사용할 수 있다.

```text
audigo-backend:sha-a12bc34
audigo-ai:sha-a12bc34
```

이를 통해 다음 관계를 유지한다.

```text
운영 Docker Image
       ↓
Commit SHA
       ↓
GitHub Commit
```

운영 중 문제가 발생했을 때 어떤 코드가 배포되어 있는지 바로 확인할 수 있고, 이전 Version으로 Rollback할 때도 사용할 Image를 명확하게 찾을 수 있다.

---

## 5-4. `latest` 사용 여부

운영 배포에서는 `latest` Tag를 사용하지 않는다.

```text
audigo-backend:latest
```

와 같이 운영하면 Image 내용이 변경되어도 Tag 이름은 계속 같기 때문에 실제 어떤 Version이 배포되어 있는지 확인하기 어렵다.

Rollback할 때도 이전 Image를 특정하기 어렵다.

따라서 운영 ECS Task Definition에는 Commit SHA가 포함된 Image를 사용한다.

---

## 5-5. Semantic Version

V1에서는 Semantic Version을 별도로 관리하지 않는다.

초기 단계에서는 정식 Release Version을 관리하는 것보다 빠르게 변경하고 배포하는 것이 더 중요하기 때문이다.

향후 정식 Version 관리가 필요해지면 다음과 같은 Tag를 추가하는 방식을 검토한다.

```text
v1.0.0
v1.1.0
v2.0.0
```

다만 실제 ECS 배포에서는 Commit SHA 또는 Image Digest처럼 변경되지 않는 값을 기준으로 Image를 지정한다.

---

## 5-6. 오래된 Image 관리

Rollback을 위해 현재 운영 Version과 이전 정상 Version은 반드시 보관한다.

```text
현재 운영 Version
이전 정상 Version
```

그 외 Docker Image는 최근 10개 정도를 기준으로 관리하고, 오래되어 사용하지 않는 Image는 주기적으로 정리한다.

V1에서는 Image가 대량으로 생성되는 상황은 아니므로 처음부터 복잡한 Image Lifecycle 관리까지 추가하지 않는다.

---

# 6. CI 실패 처리

Application Build부터 Docker Hub Push까지 어느 한 단계라도 실패하면 해당 Workflow는 실패 처리한다.

| 실패 단계 | 처리 |
| --- | --- |
| Application Build 실패 | CI 중단, Docker Build 진행하지 않음 |
| Docker Image Build 실패 | Docker Hub Push 진행하지 않음 |
| Docker Push 실패 | 배포 가능한 Image가 없으므로 CI 실패 처리 |

Pull Request에서 CI가 실패하면 개발자가 실패한 단계와 Log를 확인한 뒤 코드를 수정하고 다시 Push한다.

```text
CI Failure
    ↓
Merge 또는 Image 생성 차단
    ↓
개발자 수정
    ↓
CI 재실행
```

V1에서는 자동화 Test를 사용하지 않기 때문에 CI가 성공했다고 해서 기능 전체가 정상이라는 의미는 아니다.

현재 CI에서 보장하는 범위는 다음과 같다.

```text
Application Build 가능
+
Docker Image Build 가능
+
ARM64 환경용 Image 생성 가능
```

기능 자체의 정상 여부는 개발 과정에서 별도로 확인하고, 운영 배포 이후에는 Health Check와 Smoke Check를 통해 최소한의 정상 동작을 확인한다.

---

# 7. Frontend CI/CD

Frontend는 Backend와 AI의 Docker 기반 CI와 별도로 Vercel의 GitHub 연동 기능을 사용한다.

```text
Pull Request / Branch
       ↓
Vercel Preview
       ↓
화면 및 API 연결 확인
       ↓
Production Branch Merge
       ↓
Vercel Production
```

Pull Request와 개발 Branch에서는 Preview 환경을 통해 화면을 먼저 확인한다.

Production Branch에 반영된 이후에는 Vercel Production 환경으로 배포한다.

따라서 Backend와 AI는 GitHub Actions와 Docker Image를 중심으로 관리하고, Frontend는 Vercel의 Git Integration을 이용한다.

---

# 8. 현재 CI 구조의 한계

V1에서는 빠른 개발과 배포를 우선하기 때문에 Unit Test와 Integration Test를 자동화하지 않는다.

따라서 현재 CI에는 다음과 같은 한계가 있다.

- Build에 성공해도 비즈니스 로직의 오류는 발견하지 못할 수 있다.
- Backend와 AI 사이의 실제 연동 오류를 CI에서 확인하지 못한다.
- SQS Message 처리 Logic의 오류를 Build만으로 확인하기 어렵다.
- LLM 응답 Parsing이나 예외 처리 오류를 자동으로 확인하지 않는다.

즉 현재 CI는 **기능의 정상 동작을 검증하는 Pipeline이 아니라 배포 가능한 상태인지 확인하고 Docker Image를 일정한 방식으로 생성하기 위한 Pipeline**이다.

V1에서는 이 한계를 감수하고 빠르게 서비스를 배포한다.

운영 이후 기능 오류나 배포 장애가 반복되는 부분이 확인되면 해당 기능부터 Unit Test나 Integration Test를 추가하고 CI의 검증 범위를 넓혀간다.