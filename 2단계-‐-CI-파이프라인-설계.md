# 2단계 ‐ CI 파이프라인 설계

> 이 페이지에서는 개발 중 변경된 코드가 실제 배포에 사용할 Docker Image로 정상적으로 Build될 수 있는지 확인하는 CI 방식을 정의한다.

# 0. CI 구성 이유

V1에서는 기능 개발과 수정이 자주 이루어질 예정이며, 이 과정에서 Application Dependency나 Dockerfile도 함께 변경될 수 있다.

실제 운영에서는 Docker Image를 기준으로 배포하기 때문에, Source Code 자체의 Build 여부보다 **운영에 사용할 형태의 Docker Image가 정상적으로 생성되는지를 Merge 전에 확인하는 것**이 중요하다.

따라서 V1의 CI에서는 별도의 Application Build 단계를 두지 않고 Docker Build를 기준으로 검증한다.

Dockerfile 내부에서 Dependency 설치와 Application Build까지 수행하도록 구성하며, Docker Build가 성공하면 운영 환경에서 사용할 Image를 만들 수 있는 상태로 판단한다.

```text
feat/*
   ↓
Pull Request
   ↓
develop
   ↓
Docker Image Build
   ↓
Success / Failure
```

CI에서는 Docker Hub에 Image를 Push하지 않는다.

실제 운영 Image 생성, Tag 지정, Docker Hub Push는 CD 단계에서 다시 수행한다.

---

# 1. CI 도구 선택

## CI 결론
#️⃣ 우리는 현재 Source Code를 GitHub에서 관리하고 있고, 별도의 CI Server 없이 Docker Build와 ARM64 Build를 바로 구성할 수 있기 때문에 GitHub Actions를 선택했다.


## 1-1. CI 도구 비교

CI 도구는 다음 네 가지를 비교했다.

- GitHub Actions
- Jenkins
- GitLab CI/CD
- AWS CodeBuild

기존 인프라 설계와 마찬가지로 **빠른 구축, 낮은 비용, 낮은 운영 복잡도​**를 우선했다.

현재 Source Code가 GitHub에 있고 운영 환경이 ARM64이기 때문에 GitHub 연동과 Docker ARM64 Build 지원 여부도 함께 확인했다.

| 기준 | GitHub Actions | Jenkins | GitLab CI/CD | AWS CodeBuild |
| --- | --- | --- | --- | --- |
| GitHub 연동 | 매우 높음 | 별도 설정 필요 | GitLab 사용 시 유리 | 연동 가능 |
| 초기 구축 | 낮음 | 높음 | 낮음~중간 | 중간 |
| 별도 CI Server | 없음 | 필요 | Hosted 사용 시 없음 | 없음 |
| 운영 부담 | 낮음 | 높음 | 낮음~중간 | 낮음 |
| 추가 비용 | 낮음 | Server 비용 필요 | 사용 방식에 따라 발생 | Build 사용량에 따라 발생 |
| Docker Build | 가능 | 가능 | 가능 | 가능 |
| ARM64 Build | Buildx 사용 | Runner 구성 필요 | Runner 구성 필요 | ARM 환경 제공 |
| V1 적합성 | 높음 | 낮음 | 낮음 | 중간~높음 |

### Jenkins

Jenkins는 Pipeline을 자유롭게 구성할 수 있고 다양한 Build 환경을 만들 수 있다는 장점이 있다.

다만 Jenkins Server와 Build Agent를 직접 구성해야 하며 Plugin, Credential, Version 등을 지속적으로 관리해야 한다.

현재 V1 CI에서 필요한 작업은 Docker Image Build 가능 여부를 확인하는 정도이기 때문에 Jenkins가 제공하는 높은 자유도에 비해 구축과 운영 부담이 크다고 판단했다.

따라서 V1에서는 Jenkins를 사용하지 않는다.

### GitLab CI/CD

GitLab CI/CD는 GitLab Repository와 함께 사용할 경우 Source Code와 CI/CD를 한 플랫폼에서 관리할 수 있다.

Hosted Runner를 사용하면 별도의 CI Server를 직접 구축할 필요도 없다.

하지만 현재 Source Repository는 이미 GitHub를 사용하고 있다.

CI를 위해 Repository를 GitLab으로 이전하거나 GitHub와 GitLab을 함께 관리할 필요는 없다고 판단했다.

### AWS CodeBuild

AWS CodeBuild는 별도의 Build Server를 운영하지 않아도 되는 관리형 Build 서비스이며 ARM64 Build 환경도 제공한다.

현재 운영 EC2가 `t4g` 기반 ARM64이기 때문에 운영 환경과 같은 Architecture에서 Build할 수 있다는 장점이 있다.

다만 현재 필요한 ARM64 Docker Build는 GitHub Actions의 Docker Buildx에서도 수행할 수 있다.

CodeBuild를 사용하면 CodeBuild Project와 IAM Role, GitHub Source 연결 등의 설정이 추가되기 때문에 현재 V1에서는 GitHub Actions보다 구성할 요소가 많다고 판단했다.

AWS 중심으로 CI/CD를 구성할 필요가 생기면 다시 검토한다.

---

## 1-2. GitHub Actions 선택

### 최종 결정

- **CI:** GitHub Actions
- **Runner:** GitHub-hosted Runner
- **Docker Build:** Docker Buildx
- **Build Architecture:** `linux/arm64`

GitHub Actions는 현재 사용하는 GitHub Repository와 바로 연동할 수 있고 별도의 CI Server를 운영하지 않아도 된다.

Repository 내부에 Workflow를 작성하면 `develop` Branch로 들어오는 Pull Request를 기준으로 CI를 실행할 수 있다.

현재 V1에서 필요한 Docker Build와 ARM64 Image Build도 모두 처리할 수 있다.

```text
GitHub
   ↓
GitHub Actions
   ↓
Docker Buildx
   ↓
ARM64 Docker Image Build
   ↓
Success / Failure
```

GitHub Actions는 GitHub 플랫폼에 의존하고, GitHub-hosted Runner 사용량이 많아지면 추가 비용이 발생할 수 있다.

또한 직접 구성한 Runner와 비교하면 Build 환경을 세밀하게 제어하는 데는 한계가 있다.

하지만 V1에서는 특수한 Build 환경이나 대규모 병렬 Build가 필요하지 않기 때문에 현재 요구사항을 처리하기에는 충분하다고 판단했다.

---

# 2. Branch 및 Trigger 정책

개발 Branch는 다음과 같이 운영한다.

```text
feat/*
   ↓ PR
develop
   ↓ PR
main
```

CI는 **`feat/* → develop` Pull Request**에서 실행한다.

| Branch 단계 | CI | 목적 |
| --- | --- | --- |
| `feat/*` | 실행하지 않음 | 기능 개발 |
| `feat/* → develop` PR | 실행 | Docker Build 검증 |
| `develop` | 통합 Branch | 개발된 기능 통합 |
| `develop → main` | CI 미실행 | 운영 배포 대상 결정 및 CD 준비 |
| `main` | CI 미실행 | CD에서 운영 Image Build 및 배포 |

`develop` Branch에는 직접 Push하지 않고 Pull Request를 통해 Merge하도록 한다.

`main`으로 Merge된 이후의 Docker Image Build, Docker Hub Push, ECS 배포는 CD에서 처리한다.

---

# 3. CI Pipeline

전체 CI 흐름은 다음과 같다.

```mermaid
flowchart TD

A[feat Branch]
B[Pull Request → develop]
C[Source Checkout]
D[Docker Buildx<br/>linux/arm64]
E[CI Success]
F[CI Failure]
G[develop Merge]

A --> B
B --> C
C --> D

D -->|Success| E
D -->|Failure| F

E --> G
```

CI에서는 다음 작업을 수행한다.

1. Source Checkout
2. Docker Buildx 설정
3. ARM64 Docker Image Build
4. 성공 또는 실패 확인

Docker Hub Login, Image Tag 지정, Docker Hub Push는 CI에서 수행하지 않는다.

---

# 4. Docker Build 검증

## 4-1. Dockerfile 구성

Dockerfile은 Source Code만 있으면 최종 실행 Image까지 만들 수 있도록 구성한다.

따라서 CI에서는 Application Build와 Docker Build를 별도로 실행하지 않는다.

### Backend

Backend Dockerfile 내부에서는 다음 과정까지 처리한다.

```text
Source Code
    ↓
Dependency 설치
    ↓
Application Build
    ↓
Runtime Image 생성
```

Docker Build가 성공하면 다음 항목을 함께 확인한 것으로 본다.

- Backend Dependency 설치 가능 여부
- Application Build 가능 여부
- Dockerfile 구성 정상 여부
- 최종 Runtime Image 생성 가능 여부

### AI

AI도 Dockerfile 내부에서 필요한 Python Dependency를 설치한 뒤 실행 가능한 Image를 생성한다.

```text
Source Code
    ↓
Python Dependency 설치
    ↓
AI Application 포함
    ↓
Runtime Image 생성
```

따라서 AI 역시 별도의 Application Build 단계를 두지 않고 Docker Image가 정상적으로 생성되는지를 확인한다.

---

## 4-2. ARM64 Build

운영 ECS EC2는 `t4g` 기반 ARM64 Architecture를 사용한다.

따라서 CI에서도 실제 운영 환경에서 실행할 수 있는 Image가 만들어지는지 확인하기 위해 다음 Platform을 대상으로 Build한다.

```text
linux/arm64
```

이를 통해 Merge 전에 다음 문제를 확인할 수 있다.

- Dockerfile 오류
- Dependency 설치 실패
- Application Build 실패
- ARM64에서 사용할 수 없는 Dependency
- Docker Image 생성 실패

Docker Image Build가 성공하면 CI를 성공 처리한다.

CI에서 생성한 Image는 GitHub Actions Runner에서만 사용하고 Docker Hub에는 Push하지 않는다.

---

# 5. CI 실패 처리

Docker Build가 실패하면 해당 Pull Request의 CI도 실패 처리한다.

```text
Docker Build 실패
        ↓
CI Failure
        ↓
GitHub Actions Log 확인
        ↓
코드 또는 Dockerfile 수정
        ↓
다시 Push
        ↓
CI 재실행
```

CI가 성공했다고 해서 Application의 모든 기능이 정상이라는 의미는 아니다.

V1에서는 Unit Test와 Integration Test를 자동화하지 않기 때문에 CI에서 확인하는 범위는 다음과 같다.

```text
Dependency 설치 가능
+
Application Build 가능
+
Dockerfile 정상
+
ARM64 Docker Image 생성 가능
```

위 항목들은 각각 별도의 Workflow 단계로 실행하는 것이 아니라 **Docker Build 과정 안에서 함께 확인한다.**

---

# 6. Frontend CI/CD

Frontend는 Backend와 AI의 Docker 기반 CI에 포함하지 않는다.

Frontend는 기존에 선정한 Vercel Git Integration을 사용한다.

```text
feat / develop
       ↓
Vercel Preview
       ↓
화면 및 API 연결 확인

main
       ↓
Vercel Production
```

따라서 서비스별 CI/CD 방식은 다음과 같이 나눈다.

```text
Backend
→ GitHub Actions
→ Docker Build 검증

AI
→ GitHub Actions
→ Docker Build 검증

Frontend
→ Vercel Git Integration
→ Preview / Production 배포
```

GitHub Actions를 이용한 CI는 Backend와 AI Application을 대상으로 하고, Frontend는 Vercel의 기존 배포 흐름을 유지한다.

---

# 7. 현재 CI의 한계

현재 CI는 Docker Image가 정상적으로 Build되는지만 확인한다.

따라서 다음 문제는 CI 단계에서 확인하지 못한다.

- 비즈니스 로직 오류
- Backend와 AI 실제 연동 오류
- SQS Message 처리 오류
- LLM 응답 처리 오류
- 실제 ECS 환경에서의 실행 오류

또한 CI에서 생성한 Docker Image는 Docker Hub에 Push하지 않고 Build 검증이 끝나면 사용하지 않는다.

실제 Production 배포에서는 CD에서 `main`의 Source Code를 다시 Checkout하여 Docker Image를 새로 Build한다.

```text
CI

feat → develop
     ↓
Docker Build 검증
     ↓
Image Push X


CD

main
 ↓
Docker Build
 ↓
Image Tag
 ↓
Docker Hub Push
 ↓
ECS 배포
```

따라서 CI와 CD에서 다른 Source Code를 기준으로 Build하지 않도록 CD에서는 `main`에 반영된 배포 대상 Commit을 기준으로 Checkout한다.

현재 CI는 **배포 Artifact를 저장하는 단계가 아니라, develop에 변경사항을 반영하기 전에 해당 코드가 운영용 ARM64 Docker Image로 정상적으로 Build될 수 있는지 확인하는 단계​**로 사용한다.