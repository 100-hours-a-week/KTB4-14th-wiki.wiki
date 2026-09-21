# V2 CI 파이프라인 설계

> V1의 Docker Image Build 중심 검증에서 발생하는 한계를 보완하기 위해, V2에서는 Backend와 AI 코드의 Application Build·테스트를 `dev` 병합 전에 검증한다. Frontend는 CI 적용 대상에서 제외한다.

## 0. 요약

| 구분 | V1 | V2 |
| --- | --- | --- |
| CI 대상 | Backend·AI Docker Image Build | Backend·AI Application Build·테스트 |
| CI 도구 | GitHub Actions | GitHub Actions |
| Trigger | `feature/* → develop` PR | `feature/* → dev` PR |
| 검증 기준 | ARM64 Docker Image Build 성공 | 정적 검사, Application Build, 단위·통합 테스트 성공 |
| 테스트 | 별도 실행하지 않음 | 개발 팀의 테스트 설계 완료 후 CI에 연결 |
| Frontend | CI 미적용 | CI 미적용 |
| CI 이후 | CD에서 Image Push·배포 | CD에서 Image 생성·취약점 검사·ECR Push·배포 |

## 1. V1 현재 상황

V1은 빠른 구축과 적은 운영 부담을 우선했다. Source Code가 GitHub에서 관리되고 운영 환경이 ARM64이므로, GitHub Actions와 Docker Build로 Docker Image가 정상적으로 생성되는지만 Pull Request에서 확인했다.

```text
feature/* → Pull Request → develop
                           ↓
                    ARM64 Docker Build
                           ↓
                    Success / Failure
```

V1 CI에서는 Docker Hub Push와 ECS 배포를 수행하지 않는다. 운영 Image 생성과 배포는 CD에서 진행한다.

## 2. V1 CI의 한계

V1의 Docker Build 검증은 Dockerfile·Dependency·Application Build·ARM64 호환 문제를 발견하는 데 유효하다. 그러나 실제 코드 변경이 서비스 동작을 깨뜨리지 않는지까지 확인하기에는 부족하다.

| 한계 | 영향 |
| --- | --- |
| 단위 테스트 미실행 | 도메인·Service 로직 오류가 `develop` 병합 후 발견될 수 있음 |
| 통합 테스트 미실행 | DB·Cache·외부 연동 설정 오류를 사전에 확인하기 어려움 |
| Docker Build만 성공 기준 | 애플리케이션이 Build되더라도 기능 회귀 여부는 확인하지 못함 |
| `develop → main` 검증 부재 | 운영 반영 전 통합된 코드의 검증 기준이 약함 |

V2에서는 사용자 증가와 기능 확장으로 Backend·AI 코드 변경의 영향 범위가 커진다. 따라서 Docker Image를 만들기 전 Source Code 단계에서 Build와 테스트를 통과하도록 CI 품질 관문을 강화한다.

## 3. V2 CI 설계 방향

V2 CI는 Backend와 AI Source Repository에서 `feature/* → dev` Pull Request가 생성·갱신될 때 실행한다. Frontend는 현재 S3·CloudFront 정적 배포 구조이며, 별도 CI 품질 관문을 적용하지 않는다.

| 항목 | V2 결정 |
| --- | --- |
| CI 대상 | Backend Repository, AI Repository |
| CI 미적용 대상 | Frontend Repository |
| CI 도구 | GitHub Actions |
| Runner | GitHub-hosted Runner |
| Trigger | `feature/* → dev` Pull Request 생성·갱신 |
| 검증 항목 | 정적 검사, Application Build, 단위 테스트, 통합 테스트 |
| 병합 조건 | 필수 CI Job 성공 후 `dev` 병합 허용 |
| AWS 권한·운영 Secret | CI에 부여·주입하지 않음 |

```text
feature/* → Pull Request → GitHub Actions CI → dev
                         ├─ 정적 검사·Application Build
                         ├─ 단위 테스트
                         └─ 통합 테스트
```

## 4. GitHub Actions 선택 이유

현재 Backend와 AI Source Code를 GitHub Repository에서 관리하고 있고, 클라우드 팀 두 명 모두 GitHub Actions 사용 경험이 있다. Pull Request 기반 Build·Test를 별도 CI 서버 없이 구성할 수 있어 GitHub Actions를 선택한다.

AWS CodePipeline·CodeBuild는 ECS·ECR과의 통합 측면에서 장점이 있다. 하지만 현재 팀에는 학습·IAM·Project 설정 부담이 추가된다. V2 CI의 목적은 Backend와 AI 코드 검증이므로, 현 단계에서는 익숙한 GitHub Actions가 더 적합하다.

GitHub 플랫폼 종속성은 한계다. 다만 향후 Kubernetes 기반으로 전환하면 배포 방식과 CI/CD 구성이 함께 변경될 수 있으므로, 현재 ECS Fargate 환경을 위해 Kubernetes 중심 CI/CD 도구를 미리 도입하지 않는다.

## 5. V2 CI Pipeline

```mermaid
flowchart TD
    A[Backend 또는 AI Pull Request] --> B[Source Checkout]
    B --> C[Dependency 설치]
    C --> D[정적 검사·Application Build]
    D --> E[단위 테스트]
    E --> F[통합 테스트]
    F --> G{모든 Job 성공}
    G -- 성공 --> H[dev 병합 허용]
    G -- 실패 --> I[실패 로그·Test Report 게시]
```

| 순서 | Job | 역할 |
| --- | --- | --- |
| 1 | 정적 검사·Build | Formatter, Lint, Compile 및 애플리케이션 Build 검증 |
| 2 | 단위 테스트 | 개발 팀이 제공하는 단위 테스트 실행 |
| 3 | 통합 테스트 | 개발 팀이 제공하는 통합 테스트 실행 |
| 4 | 결과 게시 | PR Check와 테스트 결과·실패 로그 게시 |

`dev`에는 직접 Push하지 않는다. Build와 테스트 Job이 모두 성공한 PR만 병합하도록 Required Check를 설정한다.

## 6. 테스트 적용 계획

V2에서는 단위 테스트와 통합 테스트를 CI에서 실행할 예정이다. 다만 테스트 코드, 상세 시나리오, 실행 명령, 테스트 의존성은 Backend·AI 팀의 테스트 설계가 완료된 뒤 확정한다.

| 구분 | 적용 예정 범위 | 확정 시점 |
| --- | --- | --- |
| 단위 테스트 | 개별 로직 검증 | Backend·AI 팀이 테스트 코드·명령을 제공한 뒤 |
| 통합 테스트 | 애플리케이션과 필요한 의존성 간 연동 검증 | 테스트 환경·의존성 설계가 정리된 뒤 |
| 장시간 테스트 | E2E·성능·외부 API Sandbox 검증 | Pull Request CI와 분리해 필요 시 별도 실행 |

테스트의 범위와 성공·실패 기준은 Backend·AI 팀이 책임진다. 클라우드 팀은 확정된 테스트 명령을 GitHub Actions Workflow에 등록하고, 필요한 테스트 환경·환경 변수·결과 보관 방식을 구성한다.

테스트 설계가 완료되면 다음 정보를 전달받아 CI를 구현한다.

| 확인 항목 | 필요한 내용 |
| --- | --- |
| 실행 명령 | Build, 단위 테스트, 통합 테스트 명령 |
| 테스트 환경 | 필요한 DB·Cache·Mock API와 버전 |
| 환경 변수 | 테스트 전용 환경 변수 목록 |
| 결과 파일 | JUnit XML·로그·Coverage 파일 경로 |
| 실행 시간 | Job Timeout과 분리 실행 여부를 판단할 예상 시간 |

## 7. CI 범위와 보안

| CI에서 수행 | CD에서 수행 |
| --- | --- |
| Source Checkout·Dependency 설치 | Docker Image 생성·취약점 검사 |
| 정적 검사·Application Build | ECR Push·ECS 배포 |
| 단위·통합 테스트 실행 | 배포 후 상태 확인·Rollback |
| Test Report·실패 로그 게시 | 운영 AWS 리소스 변경 |

CI에는 운영 AWS 권한과 운영 Secret을 부여하지 않는다. Source Repository 또는 Pull Request 코드에 문제가 생겨도 운영 ECR·ECS 리소스를 직접 변경하지 못하도록 하기 위함이다.

## 8. 검증 기준

- Backend와 AI의 `feature/* → dev` PR에서 CI가 자동 실행된다.
- Frontend Repository에는 CI Workflow를 적용하지 않는다.
- Build와 개발 팀이 제공한 단위·통합 테스트가 성공해야 `dev`에 병합할 수 있다.
- CI는 Application Build까지만 수행하고 Docker Image를 생성하지 않는다.
- 테스트 상세 기준은 Backend·AI 팀의 설계가 완료된 뒤 Workflow에 반영한다.
- CI 실패 시 개발자가 PR에서 Test Report와 실패 로그를 확인할 수 있다.

## 결론

V1은 ARM64 Docker Build 성공 여부만 확인해 빠르게 배포 가능한 Image를 만들 수 있는지 검증했다. V2는 이 한계를 보완해 Backend와 AI 코드가 `dev`에 병합되기 전 Application Build와 예정된 테스트를 통과하도록 CI를 강화한다.

```text
V1: Docker Image Build 검증
V2: Application Build + 단위 테스트 + 통합 테스트 검증
```
