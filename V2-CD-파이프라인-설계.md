> 이 페이지에서는 Backend·AI·Frontend 저장소에서 검증된 운영 산출물을 생성하고, Cloud 저장소에서 배포할 버전을 승인한 뒤 AWS 운영 환경에 배포하는 과정을 정의한다.

# 0. 요약하기

V1은 GitHub Actions에서 Backend와 AI 이미지를 Docker Hub에 Push한 뒤 단일 ECS Task를 교체했다. 단일 EC2와 고정 Host Port를 사용했기 때문에 기존 Task를 종료한 후 신규 Task를 실행했고, 배포 중 짧은 서비스 중단을 허용했다.

V2는 Backend와 AI를 ECS Fargate로 이전하고, Frontend는 S3와 CloudFront를 사용한다. Backend와 AI는 최소 두 개 이상의 Task를 운영하므로 ECS Rolling Update를 통해 기존 Task를 유지하면서 신규 Task를 배포한다.

CD 실행과 승인 흐름은 GitHub Actions가 담당하고, 실제 Task 교체와 배포 실패 감지·복구는 ECS가 담당한다.

| 구분 | V1 | V2 최종 결정 |
| --- | --- | --- |
| CD 실행 | GitHub Actions | GitHub Actions 유지 |
| 운영 승인 | Cloud 담당자 수동 실행 | Cloud 저장소 Release PR 승인 |
| 이미지 저장소 | Docker Hub Public | ECR Private |
| AWS 인증 | GitHub OIDC | GitHub OIDC 유지 |
| Backend 배포 | ECS Rolling Update(Stop → Start) | ECS Rolling Update |
| AI 배포 | ECS Rolling Update(Stop → Start) | Rolling Update + 작업 드레이닝 |
| Frontend 배포 | S3 + CloudFront 단일 정적 배포 | S3 버전별 정적 자산 유지 + CloudFront |
| 배포 실패 감지 | GitHub Actions 중심 | ECS Circuit Breaker + CloudWatch Alarm |
| Rollback | 이전 Task Definition 재배포 | ECS 자동 Rollback + 수동 Release Rollback |
| 배포 기준 | Commit SHA·Semantic Version | Commit SHA·Image Digest·Release Manifest |
| 운영 상태 기록 | Workflow 및 Task Definition | Cloud 저장소 Release Manifest |

V2의 핵심 원칙은 다음과 같다.

- 운영 산출물은 각 애플리케이션 저장소의 최종 `main` Commit으로 한 번만 생성한다.
- CD 단계에서는 이미 검증된 산출물을 다시 빌드하지 않는다.
- Cloud 저장소의 배포 버전 변경과 승인을 운영 배포 기준으로 사용한다.
- Backend와 AI 이미지는 변경 가능한 Tag가 아니라 ECR Image Digest로 배포한다.
- ECS가 Task 교체, 실패 감지와 배포 중 자동 Rollback을 수행한다.
- DB Migration과 AI 장시간 작업은 일반 HTTP Task와 별도의 배포 절차를 적용한다.
- 배포 전후 버전이 함께 실행되는 시간을 고려해 API·DB·Queue 메시지의 하위 호환성을 유지한다.

# 1. V1 CD 구조의 한계

V1의 문제는 GitHub Actions 자체의 문제와 V1 인프라·파이프라인 구성에서 발생한 문제를 구분해야 한다.

| 한계 | 원인 | 영향 |
| --- | --- | --- |
| CI와 CD에서 Docker Image를 각각 Build | 빌드와 배포가 결합됨 | 같은 Commit이라도 Base Image·Dependency 변경에 따라 결과가 달라질 수 있음 |
| 배포 시 기존 Task를 먼저 종료 | 자원 부족으로 인한 Rolling 배포 시 중단 허용 배포 진행 | 배포 중 서비스 중단 발생 |
| CD를 실행한 뒤 운영 이미지 생성 시작 | 검증된 산출물과 배포 대상이 분리되지 않음 | Build 실패가 운영 배포 시간에 발견됨 |
| Backend·AI·Frontend 버전 조합 기록 부족 | 서비스별 배포 이력을 개별 관리 | 호환 가능한 운영 버전 조합을 확인하기 어려움 |
| Task 실행과 Health Check 중심 검증 | 기능 경로 검증 부족 | Task가 실행돼도 DB·Queue·WebSocket 기능이 실패할 수 있음 |
| AI 작업 중 Task 종료 가능 | Worker 작업 시간과 배포 종료 시간 불일치 | 처리 중 메시지의 중복 실행·재처리 발생 가능 |
| AWS와 Registry 인증이 분리됨 | Docker Hub Token과 AWS OIDC 병행 | 인증 수단과 만료·권한을 두 곳에서 관리 |
| 수동 Rollback 의존 | 배포 실패 감지와 복구가 GitHub Workflow에 집중 | GitHub Runner 중단 시 복구 시작이 지연될 수 있음 |

# 2. V2 CD 의사결정 기준

## 2-1. 운영 비용

CD 전용 예산은 월 최대 3만 원이다. 이 예산으로 별도의 Jenkins Controller와 Runner 서버를 지속해서 운영하기는 어렵다.

CD 도구는 다음 조건을 충족해야 한다.

- Backend·AI·Frontend를 하나의 Release 흐름에서 관리할 수 있어야 한다.
- 기존 GitHub 저장소와 Pull Request 승인 절차를 활용할 수 있어야 한다.

## 2-2. 배포 안정성

- 신규 Task가 정상화되기 전까지 기존 Task를 유지한다.
- 신규 Task 기동 실패와 Health Check 실패를 자동으로 감지한다.
- 배포 실패 시 마지막 정상 Service Revision으로 자동 복구한다.

## 2-3. 버전 추적

다음 관계를 추적할 수 있어야 한다.

```
Release ID
→ Cloud 저장소 Commit
→ Application Git Commit
→ ECR Image Digest
→ ECS Task Definition
→ DB Migration Version
→ Frontend S3 Release
```

## 2-4. 관리 부담

현재 운영 인력(2명)으로 다음 관리 대상을 추가하지 않는 것을 우선한다.

- CD Controller 서버
- Jenkins Plugin과 Runner
- Kubernetes Cluster
- 별도의 GitOps Controller

# 3. 이미지 관리 도구 선택

## 3-1. Docker Hub vs ECR

| 항목 | Docker Hub | Amazon ECR |
| --- | --- | --- |
| 기존 구축 활용 | V1 설정을 그대로 사용 가능 | Registry 이전 필요 |
| GitHub Push 인증 | Docker Hub Access Token 필요 | GitHub OIDC 기반 AWS Role 사용 가능 |
| Fargate Pull 인증 | Private Image는 별도 Credential 필요 | ECS Task Execution Role 사용 |
| 권한 관리 | Docker Hub와 AWS 분리 | IAM으로 통합 |
| Pull 제한 | 무료 계정의 Pull 제한 고려 필요 | 같은 AWS 리전 ECS 연동에 적합 |
| 전송 비용 | 외부 Registry에서 AWS로 Pull | 같은 리전 ECR↔Fargate 전송 무료 |
| 비용 | Private Repository 사용 시 예산(3만원) 이내 | 저장 용량 기준 과금 |

## 3-2. 최종 선택: Amazon ECR Private

### 인증 통합

GitHub Actions가 AWS에 접근할 때 기존 GitHub OIDC를 사용한다. OIDC로 발급받은 임시 IAM Role을 ECR Push와 ECS 배포에 함께 사용하므로 장기 AWS Access Key와 Docker Hub Token을 저장할 필요가 없다.

### 배포 안정성

권한 관리가 쉬워지기 때문에 트러블 슈팅이 적어져 관리 비용이 줄어든다. 또한 같은 리전 내 전송이 무료이고, 외부에서 오는 게 아니다보니 속도 또한 빠르다.

### Digest와 수명 주기 관리

운영 Task Definition에는 ECR Tag가 아니라 Image Digest를 기록한다.

```
123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/audigo-backend
@sha256:abc123...
```

ECR Lifecycle Policy로 오래된 개발 이미지와 Tag가 없는 이미지를 정리하되, 다음 이미지는 삭제하지 않는다.

- 현재 운영 Release
- 이전 정상 Release
- 진행 중인 Release
- 긴급 Rollback 후보
- DB·Queue 계약 변경이 포함된 주요 Release

ECR은 ECS가 참조하는 이미지를 자동으로 보호하지 않으므로, Lifecycle Policy는 최근 개수만을 기준으로 공격적으로 삭제하지 않는다.

# 4. CD 실행 도구 선택

## 4-1. 대안 비교

| 대안 | 장점 | 한계 |
| --- | --- | --- |
| GitHub Actions | GitHub PR·Branch와 직접 연동, OIDC 지원, 기존 Workflow 재사용, 별도 서버 불필요 | 사용량·동시 실행 관리 필요, GitHub 장애 시 신규 배포 지연 |
| AWS CodePipeline | AWS 서비스 연동, 승인·배포 단계와 이력을 AWS에서 관리 | GitHub와 AWS에 파이프라인 관리가 분산되고 기존 Workflow를 다시 구성해야 함 |
| Jenkins | 높은 확장성과 자유도 | Controller·Runner·Plugin·보안 패치·백업을 직접 운영 |

## 4-2. 최종 선택: GitHub Actions

### 기존 자산 재사용

V1에서 다음 구성이 이미 적용되어 있다.

- GitHub Workflow
- AWS OIDC
- Commit SHA 기반 이미지 추적
- 수동 운영 승인
- ECS Task Definition 업데이트
- 이전 버전 Rollback

V2는 기존 Workflow 구조를 확장해 Backend·AI·Frontend 배포를 관리할 수 있다.

### Source와 승인 절차의 일치

Application Source와 Cloud 배포 설정이 모두 GitHub에 있으므로 Pull Request 검증과 Branch Protection을 그대로 사용할 수 있다.

Cloud 담당자가 `chore/* → main` PR을 승인하는 시점을 운영 배포의 최종 승인으로 사용한다.

### 별도 서버 불필요

GitHub-hosted Runner를 사용하므로 CD Controller나 Runner 서버를 상시 운영하지 않는다. 공개 저장소의 표준 GitHub-hosted Runner는 무료이고, 비공개 저장소는 GitHub 요금제별 기본 제공 시간과 초과 사용량을 적용한다. GitHub Actions 요금

## 4-3. CodePipeline을 선택하지 않은 이유

CodePipeline은 AWS 중심 승인과 배포 이력, 여러 AWS 서비스와의 통합이 필요한 경우 적합하다. 하지만 현재는 다음 이유로 도입하지 않는다.

- Source 검토와 운영 승인이 GitHub Pull Request에서 수행되기 때문에 GitHub PR과 연동성이 좋아야 한다.
    - CodePipeline을 추가하면 GitHub와 AWS 두 곳에서 실행 상태를 확인해야 한다.
    - GitHub 연결, Artifact 전달, Pipeline Action, CodeBuild 설정을 추가로 관리해야 한다.
- ECS가 실제 Task 배포와 Rollback을 담당하므로 CodePipeline 도입으로 얻는 핵심 기능이 제한적이다.

## 4-4. Jenkins를 제외한 이유

Jenkins는 높은 자유도를 제공하지만 Jenkins Controller, Build Agnet, Plugin, 보안 패치, 모니터링 등의 운영 대상이 추가된다.

월 3만 원의 CD 예산에서 별도의 안정적인 Controller와 Runner를 운영하기 어렵고, 운영 인력의 관리 부담도 증가한다. 따라서 도입하지 않는다.

# 5. 배포·Rollback 도구 선택

## 5-1. ECS Rolling Update

Backend와 AI의 실제 Task 교체는 ECS Rolling Update가 수행한다.

ECS는 `minimumHealthyPercent`와 `maximumPercent`를 사용해 배포 중 유지할 기존 Task와 추가할 신규 Task 수를 결정한다. `minimumHealthyPercent=100`, `maximumPercent=200`이면 기존 정상 Task를 유지하면서 최대 동일 개수의 신규 Task를 실행할 수 있다. ECS Rolling Update

Fargate를 사용하기 때문에 서버리스로 운영되어 배포 중 잠깐의 과도한 자원 할당은 허용한다.

## 5-2. CodeDeploy를 선택하지 않은 이유

CodeDeploy는 ECS Blue/Green에서 신규 Task Set 생성, Target Group 전환, Bake Time과 Rollback을 관리할 수 있다. V2에서는 다음 이유로 ECS Rolling Update를 선택한다.

- 최소 두 개의 Task가 있어 Rolling Update 중 기존 Task를 유지할 수 있다.
- ECS 자체 Circuit Breaker와 CloudWatch Alarm Rollback을 사용할 수 있다.
- Blue/Green용 추가 Target Group과 Listener Rule이 필요하지 않다.
- Blue와 Green 전체 Task를 동시에 유지하는 비용을 줄일 수 있다.

## 5-3. ECS 자동 Rollback의 범위

ECS는 다음 방식으로 배포 실패를 감지한다.

- Deployment Circuit Breaker: 신규 Task가 실행·정상화되지 못한 경우
- CloudWatch Alarm: 배포 중 5xx·응답시간 등 운영 지표가 기준을 초과한 경우

둘 중 하나가 실패를 감지하면 마지막 정상 Service Revision으로 자동 Rollback할 수 있다. ECS 배포 실패 감지

다만 자동 Rollback은 배포가 진행 중인 동안에만 적용된다. 배포 완료 이후 발견된 논리 오류는 별도 수동 Rollback Workflow로 복구한다.

# 6. 버전 관리 도구 선택

## 6-1. Argo CD를 선택하지 않은 이유

Argo CD는 Kubernetes 리소스의 선언 상태를 Git과 동기화하는 GitOps 도구다. 현재 V2의 실행 환경은 ECS Fargate와 S3·CloudFront이며 Kubernetes를 사용하지 않는다.

Argo CD를 도입하면 Agro CD 실행 환경, GitOps Controller 접근 권한 등의 관리 대상이 추가된다.

현재 ECS가 Service Revision과 Task Definition을 관리하고, Cloud 저장소의 Release Manifest가 배포할 버전을 관리한다. 따라서 Argo CD를 추가하면 현재 구조에서 얻는 효과보다 관리 대상이 늘어난다.

## 6-2. 최종 V2 버전 관리 조합

```
Cloud 저장소 Release Manifest
+ ECR Image Digest
+ ECS Task Definition Revision
+ S3 Frontend Release ID
```

# 7. 저장소와 Branch 전략

## 7-1. Application 저장소

Backend·AI·Frontend는 각 저장소의 기존 Branch 전략을 사용한다.

```
feat/*
   ↓ PR
develop
   ↓ PR
main
   ↓
운영 산출물 생성
```

`main`에 반영된 최종 Commit SHA를 기준으로 운영 산출물을 만든다.

PR Commit으로 만든 산출물을 운영에 바로 사용하지 않는다. PR이 `main`에 Merge될 때 Merge Commit 또는 Squash Commit으로 SHA가 바뀔 수 있기 때문이다.

## 7-2. Cloud 저장소

Cloud 저장소는 `main + chore/*` 구조를 사용한다.

```
main
 └─ chore/release-2026-09-21
       ↓
   Release Manifest 수정
       ↓
   chore → main PR
       ↓
   자동 검증
       ↓
   Cloud 담당자 승인
       ↓
   main Merge
       ↓
   Production CD Trigger
```

Cloud 저장소의 `main`은 현재 운영에 배포할 목표 상태를 나타낸다.

## 7-3. 최종 승인

Cloud 담당자가 `chore/* → main` Release PR을 승인하는 것을 운영 배포의 최종 승인으로 사용한다.

Branch Protection과 CODEOWNERS를 적용한다.

```
/environments/prod/* → Cloud 담당자 Review 필수
```

승인 없이 `main`에 직접 Push할 수 없도록 설정한다.

# 8. 전체 CD 흐름

```mermaid
flowchart TD
    A[Application main Merge]
    B[운영 산출물 Build]
    C[테스트·검증]
    D1[Backend Image ECR Push]
    D2[AI Image ECR Push]
    D3[Frontend Artifact S3 저장]
    E[Release 후보 확정]
    F[Cloud chore Branch]
    G[release.yaml 수정]
    H[chore → main PR]
    I[자동 검증]
    J[Cloud 담당자 승인]
    K[Cloud main Merge]
    L[GitHub Actions CD]
    M[변경 서비스 식별]
    N1[Backend 배포]
    N2[AI 배포]
    N3[Frontend 배포]
    O[통합 Smoke Test]
    P[배포 완료]
    Q[ECS 또는 Release Rollback]

    A --> B
    B --> C
    C --> D1
    C --> D2
    C --> D3
    D1 --> E
    D2 --> E
    D3 --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    L --> M
    M --> N1
    M --> N2
    M --> N3
    N1 --> O
    N2 --> O
    N3 --> O
    O -->|성공| P
    O -->|실패| Q
```

CD Trigger는 운영 Release 파일 변경으로 제한한다.

```yaml
on:
  push:
    branches:
      - main
    paths:
      - environments/prod/release.yaml
```

운영 배포는 동시에 하나만 실행한다.

```yaml
concurrency:
  group: audigo-production-deploy
  cancel-in-progress: false
```

새 배포가 기존 운영 배포를 중간에 취소하지 않도록 한다.

# 9. Backend 배포

Backend는 DB Migration을 먼저 수행한 뒤 REST API와 WebSocket Service를 Rolling Update한다.

```
Release Manifest 검증
→ 신규 Task Definition 등록
→ Flyway Migration 전용 Task 실행
→ Migration 종료 코드 확인
→ REST API Service 업데이트
→ WebSocket Service 업데이트
→ ECS 안정 상태 확인
→ 목표 Digest 확인
→ REST·WebSocket Smoke Test
```

## 9-1. Migration

Migration은 Application Task 기동 시 자동 실행하지 않는다. Migration 전용 Fargate Task를 한 번 실행한다.

- Migration 실패 시 Application 배포를 시작하지 않는다.
- Migration 계정과 Application 계정을 분리한다.
- `Expand → Migrate → Contract` 순서를 사용한다.
- Application Rollback을 위해 이전 버전과 호환되는 Schema를 유지한다.
- 일반 Rollback에서 역방향 DDL을 자동 실행하지 않는다.

## 9-2. 배포 설정

```
minimumHealthyPercent: 100
maximumPercent: 200
Circuit Breaker: enabled
Automatic Rollback: enabled
```

배포 중 Task 수가 최대 두 배까지 증가할 수 있으므로 HikariCP Connection 예산도 배포 중 Task 수를 기준으로 검증한다.

## 9-3. 성공 조건

- 신규 Task가 `RUNNING`이다.
- Container와 ALB Health Check가 성공한다.
- 실행 중인 Task Definition이 목표 Revision이다.
- 실행 중인 Container Image가 목표 Digest다.
- REST 인증·조회 Smoke Test가 성공한다.
- WebSocket 연결·인증·메시지 테스트가 성공한다.
- 배포 중 ALB 5xx·응답시간·RDS Connection Alarm이 발생하지 않는다.

# 10. AI Worker 배포

AI Worker는 Rolling Update에 작업 드레이닝을 추가한다.

SQS 작업은 Container 종료 유예 시간보다 오래 실행될 수 있으므로 단순히 SIGTERM 이후 작업을 마치는 방식만으로는 충분하지 않다.

```
신규 Task Definition 등록
→ 신규 AI Worker 실행
→ 신규 Worker Heartbeat 확인
→ 활성 Worker Version 전환
→ 기존 Worker 신규 메시지 수신 중단
→ 기존 Worker 진행 중 작업 완료
→ 메시지 삭제·결과 저장
→ Task Protection 해제
→ 기존 Worker 종료
```

## 10-1. 드레인 신호

기존 Worker가 새 메시지를 계속 가져가지 않도록 활성 Worker Version을 공유 상태로 관리한다.

Worker는 메시지를 수신하기 전에 자신의 Release가 Active Release인지 확인한다.

- 신규 Release가 활성화되면 구버전 Worker는 Polling을 중단한다.
- 이미 처리 중인 작업은 계속 완료한다.
- 신규 Worker가 정상화되기 전에 Active Release를 변경하지 않는다.
- 설정 조회 실패 시 무조건 새 작업을 가져오지 않도록 안전한 동작을 정의한다.

## 10-2. Task Scale-in Protection

Worker가 메시지 처리를 시작하면 Task Protection을 활성화하고, 작업이 끝나면 해제한다.

AWS는 Queue 기반 장시간 작업에 ECS Task Scale-in Protection 사용을 지원한다. 보호된 Task는 Scale-in과 배포 종료 대상으로 선택되지 않는다. ECS Task Scale-in Protection

```
메시지 수신
→ ProtectionEnabled=true
→ AI 처리
→ 결과 Queue 전송
→ 메시지 Delete
→ ProtectionEnabled=false
```

Task Protection은 작업 완료 보조 수단이며 멱등성을 대체하지 않는다.

## 10-3. 강제 종료

Task가 작업 완료 전에 종료되면 다음 원칙을 적용한다.

- SQS 메시지를 삭제하지 않는다.
- Visibility Timeout 이후 다른 Worker가 재수신한다.
- `requestId`를 기준으로 중복 실행을 확인한다.
- 이미 완료된 요청이면 외부 LLM을 다시 호출하지 않는다.
- 최종 결과 반영은 상태 조건을 사용해 한 번만 수행한다.

## 10-4. 배포 지연

진행 중 작업이 보호되어 있으면 ECS Rolling Update 완료가 지연될 수 있다.

따라서 다음 값을 관리한다.

- 최대 작업 처리 시간
- Task Protection 만료 시간
- 배포 전체 Timeout
- 구버전 Worker의 진행 중 작업 수
- `DEPLOYMENT_BLOCKED` Event
- 보호 Task가 장시간 남았을 때의 운영 절차

# 11. Frontend 배포

Frontend는 버전별 정적 자산을 사용한다.

```
Release Artifact 확인
→ 해시 JS·CSS를 운영 S3에 업로드
→ 파일 존재와 Checksum 검증
→ index.html·manifest를 마지막에 갱신
→ 필요한 CloudFront 경로 무효화
→ 실제 도메인 Smoke Test
```

## 11-1. Cache 정책

| 파일 | 정책 |
| --- | --- |
| 해시가 포함된 JS·CSS·Image | TTL 1일, Immutable |
| `index.html` | TTL 1시간 |
| `manifest.json` | TTL 1시간 |
| Service Worker | TTL 1시간 |

배포 시 이전 JS·CSS를 즉시 삭제하지 않는다. 이전 HTML을 가진 사용자가 기존 자산을 계속 요청할 수 있기 때문이다.

CloudFront는 잦게 변경되는 파일에 버전이 포함된 파일명을 사용하는 방식 이용한다. CloudFront 파일 버전 관리

## 11-2. Frontend Rollback

이전 Release의 `index.html`과 Manifest를 다시 운영 경로에 반영한다. 이전 해시 자산은 이미 S3에 남아 있어야 한다.

```
현재 index.html
→ 이전 Release index.html 복원
→ index.html·manifest Invalidation
→ 실제 도메인 확인
```

# 12. 버전 호환성

Rolling Update 중 Backend와 AI의 구버전·신버전이 함께 실행된다. Frontend도 브라우저와 CDN Cache 때문에 구버전과 신버전이 동시에 API를 호출할 수 있다.

따라서 다음 호환성을 보장한다.

| 계약 | 호환 원칙 |
| --- | --- |
| Frontend → Backend API | 신규 Backend가 이전 Frontend 요청을 처리 |
| Backend → Frontend Response | 필드 추가를 우선하고 기존 필드를 즉시 삭제하지 않음 |
| Backend → AI 요청 메시지 | 신·구 AI Worker가 허용 가능한 계약 유지 |
| AI → Backend 응답 메시지 | 신·구 응답 형식을 Backend가 일정 기간 처리 |
| Backend → DB Schema | 구·신 Application이 동시에 동작 가능한 Expand Schema 유지 |
| Redis Key·Value | Version Prefix와 TTL로 점진 전환 |

호환되지 않는 변경은 다음 순서로 배포한다.

```
DB Expand
→ 읽는 쪽이 구·신 형식을 모두 지원
→ 쓰는 쪽이 신규 형식 사용
→ 이전 버전 사용 종료 확인
→ Contract 단계에서 구형 구조 제거
```

Backend와 AI 이미지는 배포 전후 버전을 ECR에 유지한다. 이 의미는 두 버전을 항상 실행한다는 것이 아니라, Rolling Update와 Rollback 중 두 버전을 사용할 수 있게 보관한다는 뜻이다.

# 13. 권한 관리

GitHub에는 장기 AWS Access Key를 저장하지 않는다.

```
GitHub Actions
→ GitHub OIDC
→ AWS Deploy Role
```

Role은 용도별로 분리한다.

| Role | 주요 권한 |
| --- | --- |
| Build Role | ECR Push·Digest 조회 |
| Backend Deploy Role | Migration Task 실행, Backend Task Definition·Service 업데이트 |
| AI Deploy Role | AI Task Definition·Service 업데이트 |
| Frontend Deploy Role | 지정 S3 Prefix 업로드, CloudFront Invalidation |
| Rollback Role | 승인된 이전 Release로 Service·Frontend 복구 |

Application Secret은 GitHub Actions에 저장하지 않는다. Secrets Manager 또는 SSM Parameter Store에서 ECS Task 시작 시 주입한다.

# 14. 최종 구성

```
CD Orchestrator
└─ GitHub Actions

운영 승인
└─ Cloud 저장소 chore/* → main PR
   └─ Cloud 담당자 최종 승인

Artifact
├─ Backend Image → ECR Private
├─ AI Image → ECR Private
└─ Frontend 정적 파일 → S3 Release Prefix

AWS 인증
└─ GitHub OIDC → IAM Deploy Role

배포 실행
├─ Backend → ECS Rolling Update
│  └─ Flyway Migration 선실행
├─ AI → ECS Rolling Update
│  └─ Drain Signal + Task Scale-in Protection
└─ Frontend → S3 Versioned Assets + CloudFront

복구
├─ 배포 중 실패 → ECS 자동 Rollback
├─ 배포 완료 후 오류 → 이전 Release 수동 Rollback
└─ Frontend → 이전 index.html·manifest 복원

버전 관리
└─ Cloud Release Manifest
   ├─ Application Commit SHA
   ├─ ECR Image Digest
   ├─ Migration Version
   ├─ Message Contract Version
   └─ Frontend Artifact URI
```