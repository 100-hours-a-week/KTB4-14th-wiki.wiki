> 이 페이지에서는 [[CSP 결정하기|CSP-결정하기]]에서 결정된 CSP인 AWS에 대해서 어떤 전략을 통해 어떤 전략으로 인프라를 구성할 지 정의한다.

# 최종 AWS 구성

## 0. 설계 범위와 전제

- 대상 서비스: 국내 여행 일정 생성 및 조회 서비스 Audigo V1
- 운영 기간 및 비용 목표: 초기 2주 운영, 전체 클라우드 비용 100,000원 이내
- 예상 규모: MAU 최대 약 3,730명, 평균 DAU 약 310명
- 예상 피크: 약 1.13 RPS. 실제 측정값이 아니라 초기 사이징을 위한 가정이다.
- 가용성 방향: Multi-AZ·다중 인스턴스 대신 단일 구성요소를 빠르게 감지하고 복구한다.
- 제외 범위: Auto Scaling, ALB, NAT Gateway, Private Subnet, Multi-AZ, 별도 Prometheus/Loki/Grafana 서버

## 최종 구조

| 영역 | 최종 결정 | 핵심 이유 |
| --- | --- | --- |
| Region | `ap-northeast-2` (Seoul) | 주요 사용자가 국내에 있고 운영·지원 대상과 가깝다. |
| VPC | Audigo-VPC, `10.10.0.0/16` | 서비스 전용 네트워크를 처음부터 분리한다. |
| Subnet | Public Subnet 1개, `10.10.1.0/24`, `ap-northeast-2a` | NAT Gateway 없이 EC2와 컨테이너가 외부 API·이미지를 사용할 수 있게 한다. |
| Compute | ECS on EC2, 역할별 EC2 3대 | Backend, AI, DB 장애와 자원 사용을 분리한다. |
| Task 네트워크 | `bridge` + 고정 Host Port | NAT 없는 Public Subnet에서 동작하며, 단일 Host·단일 Task 구성에 맞는다. |
| Backend | Nginx + Spring Boot Task | TLS 종료와 API 처리를 하나의 Backend Host에서 수행한다. |
| AI | SQS Long Polling AI Worker Task 1개 | Backend와 HTTP로 직접 통신하지 않고 비동기 생성 작업을 처리한다. |
| DB | MySQL Service + Redis Service, 동일 DB EC2 | 데이터와 캐시를 분리된 Task로 복구하되 초기 비용을 낮춘다. |
| Queue | SQS Standard Queue 2개 | AI 요청과 결과 저장을 분리하고 재처리 기반을 확보한다. |
| Registry | Docker Hub Public Registry | 초기 배포 속도와 비용을 우선한다. |
| Web | Vercel | Git Push 기반 Preview·Production 배포를 사용한다. |
| Secret | AWS Secrets Manager | 이미지와 저장소에 비밀값을 남기지 않는다. |
| Monitoring | CloudWatch, EventBridge, SNS Email | 별도 모니터링 서버 없이 장애를 감지한다. |

# 1. Region
- [한국 서빙 P50 기준](https://www.cloudping.co/)
  - 가장 저렴한 리전(미국 동부-버지니아 북부) 기준 레이턴시 : 199.59ms
  - 한국 리전 레이턴시 : 1.30ms
- 한국 리전이 가장 저렴한 버지니아 리전보다 약 153.53배 더 빠르다.
- 이 정도 수치의 차이는 실제로 사용자가 느끼기에 실시간 vs 약간의 버퍼링 수준이다.
- 서비스 특성 상 장소 이동 시마다 우리 서비스를 이용하기 때문에 약간의 느림이 체감된다면, 빠름을 중시하는 한국인 성격 상 이탈률이 높아질 가능성이 있다.
- 따라서 우리나라 국민을 대상으로 서비스하기 때문에 한국 리전으로 선정하여 네트워크 지연을 줄인다.

# 2. VPC

## 2-0. 최종 결정

- **VPC 유형:** Custom VPC
- **VPC Name:** `Audigo-VPC`
- **CIDR:** `10.10.0.0/16`
- **구성:** Public Subnet 기반
- **Private Subnet / NAT Gateway / Multi-AZ:** V1에서는 미구성

### 근거 요약

- **Custom VPC 사용:** 서비스 전용 네트워크를 명확하게 관리
- **초기 구축 부담:** 현재 리소스가 적어 구축 작업이 단순함
- **비용:** VPC 자체에는 별도 사용 요금 없음
- **향후 변경 비용:** 서비스 운영 이후 VPC를 변경하면 EC2 및 네트워크 설정 재구성이 필요
- **V1 방향:** 복잡한 네트워크 구조보다 비용과 운영 복잡도를 낮추는 방향 우선


### 상세 내용

- VPC는 EC2, Subnet, Security Group 등이 배치되는 네트워크의 기반 자원이다.
Default VPC에서 서비스를 운영한 이후 Custom VPC로 이전할 경우 기존 EC2와 네트워크 설정을 다시 구성해야 하므로, 리소스가 많아질수록 이전 작업과 장애 위험이 증가할 수 있다.
반면 V1에서는 관리할 리소스가 적고 VPC 자체에 별도 사용 요금이 발생하지 않으므로 **초기부터 Custom VPC를 구성한다.**
단, 미래 확장을 위해 Private Subnet, NAT Gateway, Multi-AZ 등의 복잡한 구조까지 선제적으로 구성하지는 않는다.

---

## 2-1. Subnet

### 최종 결정

- **Subnet 유형:** Public Subnet
- **Subnet 개수:** 1개
- **Availability Zone:** `ap-northeast-2a`
- **Subnet CIDR:** `10.10.1.0/24`
- **배치 대상:** Backend / AI / DB
- **Public IPv4 자동 할당:** 활성화
- **Private Subnet / NAT Gateway:** V1에서는 미구성

### 근거 요약

- **Outbound Internet:** 이미지 Pull, 외부 API 호출 등을 위해 필요
- **Subnet 개수:** V1에서는 단일 AZ, 단일 Subnet 사용
- **서버 배치:** Backend / AI / DB를 동일 Public Subnet에 배치
- **비용:** NAT Gateway 비용 회피
- **운영 복잡도:** 역할별 Subnet 분리보다 단순한 네트워크 구조 우선
- **보안:** 서버별 Security Group으로 접근 범위 제한

### 상세 내용

- Backend와 AI는 카카오맵, LLM API 호출 및 컨테이너 이미지 Pull을 위해 Internet 연결이 필요하며, DB 역시 이미지 Pull 및 운영 작업을 위한 Outbound 통신이 필요하다.
V1에서는 Private Subnet과 NAT Gateway를 구성하는 것보다 **하나의 Public Subnet에서 단순하게 운영하는 방향**을 선택한다.
Backend / AI / DB가 동일 Subnet에 있더라도 Security Group을 역할별로 분리하여 필요한 통신만 허용한다.

---

## 2-2. Internet Gateway

### 최종 결정

- **Internet Gateway:** `Audigo-IG`
- **연결 VPC:** `Audigo-VPC`

### 적용 이유

- Public Subnet에 배치된 EC2의 Internet 통신을 위해 `Audigo-IG`를 생성하여 `Audigo-VPC`에 연결한다.
Internet Gateway 자체에는 별도의 사용 요금이 없으며, Backend / AI / DB의 Outbound Internet 통신을 위해 사용한다.

---

## 2-3. Route Table

### 최종 결정

- **Route Table:** `Audigo-Public-RT`
- **연결 Subnet:** Public Subnet
- **Route:** `0.0.0.0/0 → Audigo-IG`

| Destination | Target |
| --- | --- |
| `10.10.0.0/16` | local |
| `0.0.0.0/0` | `Audigo-IG` |

### 적용 이유

- Main Route Table을 Public 용도로 직접 사용하지 않고 **Public Subnet 전용 Route Table을 별도로 구성한다.**
이를 통해 Public Subnet의 Internet 경로를 명시적으로 관리하고, 향후 Private Subnet 등 다른 Routing 정책이 필요한 Subnet이 추가될 경우 역할을 구분하기 쉽게 한다.
Route Table 자체에는 별도의 사용 요금이 없고 초기 설정 부담도 크지 않으므로 V1부터 분리하여 구성한다.

---

# 3. IAM

AWS Resource 접근 권한은 **역할별 최소 권한 원칙**을 기준으로 설정한다.

## 3-0. 최종 결정

- **팀원 계정**
  - CloudWatch 모니터링 지표 및 로그 조회 권한 부여
  - `CloudWatchReadOnlyAccess` 기반 조회 권한 사용
- **Cloud 담당자**
  - 인프라 구축 및 운영에 필요한 Resource 관리 권한 부여
- **Root Account**
  - 일반적인 구축 및 운영에는 사용하지 않음
  - Root 권한이 반드시 필요한 작업에만 사용
- **인증**
  - 각 계정에 MFA 적용

## 3-1. 적용 이유

- 팀원들이 장애 발생 시 서버 상태와 애플리케이션 로그를 직접 확인할 수 있도록 **CloudWatch 조회 권한을 제공한다.**
다만 불필요한 인프라 변경을 방지하기 위해 담당 역할에 필요한 권한만 부여한다.
Root Account는 EC2 생성, VPC 구성, 배포, 모니터링 등의 일반적인 운영에 사용하지 않고 **Root 권한이 필요한 계정 수준의 작업에만 사용한다.**

# 4. VM

## 4-0. 최종 결정
Backend, AI Worker, DB의 워크로드와 장애 원인이 서로 다르기 때문에 각각 별도의 VM으로 구성하기로 결정했다. <br>
V1에서는 예상 Peak Traffic이 약 1.13 RPS 수준으로 높지 않기 때문에 다중 인스턴스는 고려 대상에서 제외하고 각 역할별 단일 VM으로 시작한다. <br>
각 서비스는 하나의 VM에 여러 서비스가 올라가기 때문에 자원 격리가 필요하고, 팀원이 관리하기 쉽도록 인스턴스와 컨테이너는 ECS로 관리한다.

## 4-1. 서비스를 띄울 수 있는 방법
> 자원 격리와 관리하기 쉬운 구조로 되어있다면 안정성을 높이고 운영 복잡도를 낮출 수 있기 때문에 컨테이너를 사용한다.<br>
> Docker Compose 같이 통일된 구조로 관리할 수 있고, 자원 격리가 가능한 서비스를 선택하기로 했다.
### systemd
- systemd 는 유닛 파일을 서비스별로 만들어서 병렬로 여러 백그라운드 서비스를 띄울 수 있지만 여러 서비스가 동시에 돌아갈 때 OOM 등의 문제를 방지할 수 없기 때문에 컨테이너를 이용하기로 했다.
  - 만약 우리가 예산이 넘친다면 여유롭게 설정해서 이 문제가 발생하지 않게 할 수 있지만 현재 우리 예산 목표에서는 컨테이너를 통해 필요한 양의 자원만 사용하는 게 적합하다.
### 컨테이너
- 컨테이너를 이용할 수 있는 서비스로는 docker, Podman가 존재하는데 우리 팀의 상황을 고려해보았을 때 가장 익숙하게 사용할 수 있는 docker를 선택했다.
  - Podman이 데몬을 쓰지 않아 보안적으로 더 좋지만 현재 우리는 보안성을 어느정도 포기한 상태이다.

## 4-2. 이미지 관리 : Registry 선택하기
> 코드 내부에 민감 사항이 없고 비용과 운영 복잡도를 고려했을 때 Docker Hub의 public Registry를 사용한다.

- 사용할 수 있는 Registry는 Docker Hub와 ECR이 있다.

| | Docker Hub (Public) | ECR (Private) |
|---|---|---|
| 비용 | $0 | 스토리지 $0.10/GB·월 (30GB ≈ 월 $3) |
| 인증 | 불필요 (public pull) | 항상 필요(IAM 정책 생성 필요) |
| pull 한도 | 미인증 IPv4당 6시간에 100회 | 없음 |
| pull 경로 | 인터넷 경유 | 같은 리전 내부 |
| 관리 대상 | 리포지토리 | 리포지토리 + IAM 정책 + Lifecycle Policy |
| 팀 경험 | 있음 | 없음 |

- 코드 내부에 민감한 정보를 저장하지 않기 때문에 public Registry를 사용해도 타격이 없다.
  - 비밀값은 이미지에 굽지 않고 ECS Task Definition의 `secrets`로 런타임에 주입한다.

## 4-3. public vs private
> 운영복잡도를 낮추기 위해서 보안성을 일부 감수하기 때문에 public 서브넷에 배치한다.

- private로 할 경우
  - 이미지 pull/push, 외부 API 이용 등의 이유로 세가지 VM 모두 NAT와 Bastion이 필요한 상황이다.
  - 이는 비용과 운영복잡도를 높인다.

# 5. 컨테이너
## 5-0. 최종 결정
- 컨테이너 서비스는 비용과 운영 복잡도를 고려한 결과 ECS를 이용하기로 했다.
- VM 스펙은 t4g 기반의 small, medium 임을 바탕으로 각 컨테이너 별 제한 사항과 설정 사항을 정리한다.

## 5-1. 컨테이너 서비스 결정하기

### EC2
- 형태 : VM만 제공
- 장점 : 학습 비용이 최소(팀이 이미 완주해본 구조)이고, 컨테이너 배치·자원 배분을 전부 직접 통제할 수 있다.
- 단점 : 스크립트를 통한 수동 관리 필요하다.

### ECS
- 형태 : EC2 위에서 EC2 내부에 있는 컨테이너를 관리한다.
- 장점 : 태스크 정의 기반 롤링 배포·헬스체크 자동 교체를 지원한다.
- 단점 : AWS에만 존재해서 정의한 태스크를 다른 CSP에서 이용할 수 없다.

### EC2 vs ECS 비용 비교하기
- ECS를 이용하면 EC2에 별도의 ECS Agent를 설치해야 한다. 이 Agent는 메모리를 사용한다.
  - 현재 베이스로 정한 EC2 스펙에서 ECS Agent 메모리인 약 120MB의 여분은 이미 존재하는 상태이다.
- ECS는 두 가지의 종류가 있다.
  - ECS Fargate는 ALB 구축이 필수인데, 현재 우리는 ALB를 사용하지 않기로 결정했으니 제외한다.

**비용 비교해보기**

| 비용 항목 | EC2 + Compose | ECS on EC2 |
| -- | -- | -- |
| Control Plane | $0 | $0 |
| 컴퓨팅 (2/4) | $30.37(t4g.medium) | $30.37(t4g.medium) |
| 컴퓨팅 소계 | $91.11 | $91.11 |
| 관리 대상 | 호스트 OS + Docker | 호스트 OS + Docker + Agent |
| 컨테이너 무응답 대응 | X | O |

- 현재 우리 서비스 상황은 VM을 분리해서 관리 지점이 많아졌다.
- 안정성을 위해 모니터링을 진행하는 부분이 있지만 적은 팀원(2명)으로 모든 시간을 모니터링 하고 즉각적으로 수동 롤백을 하기에는 현실적으로 어렵다.
- 만약 안정성을 지키지 못하면 목표했던 가용성 95%를 달성하지 못한다.
- 위의 이유로 자동 롤백 기능이 필요한 상황이다.
  - EC2를 이용한다면 별도의 스크립트를 추가로 작성해야되고, 스크립트 또한 관리 지점이 된다.
  - ECS를 이용한다면 초기 구축 단계에서 시간이 걸릴 수 있으나 현재 우리에게 주어진 배포 기간(2주) 동안에는 해결할 수 있다.
    - 가격도 동일하고, 관리 비용이 적게 드는 것이 중요하기 때문에 ECS를 도입하지 않을 이유가 없다.

- public subnet에 배포하기 때문에 보안성 이슈에서 SSH 보안그룹을 열지 않아도 되는 ECS on EC2가 더 유리하다.
- 전체 VM 인프라 구성의 난이도를 봤을 때 ECS는 초기가 어렵다면, EC2는 중기에 어려워 구축 난이도는 비슷하다.
  - 결정 사항 중 로그 수집에 대한 부분이 있는데, ECS를 사용하면 별도의 CloudWatch Agent를 설치하지 않아도 되며 awslogs 설정 한 줄만 추가하면 된다.
  - EC2를 사용하면 비밀값 등록을 별도로 해주어야 하는데, ECS는 한번에 관리할 수 있다.
- 비용과 구축 난이도, 운영 복잡도를 고려했을 때 ECS를 쓰는 게 상황에 적합하다.

## 5-2. 각 VM의 스펙 결정하기
> 해당 부분은 [[CSP 결정하기의 2. VM별 필요 자원 산정|CSP-결정하기#2-VM별-필요-자원-산정]]에서 계산했던 필요 자원을 베이스로 정리한다. <br>
> Backend, AI - small / DB - medium 으로 산정했다.
<details>
<summary>해당 내용 확인하기</summary>
- RPS가 적기 때문에 CPU는 어디서도 병목이 아니다. 백엔드·AI는 아예 계산에서 제외했고, DB조차 정상 부하가 1코어의 0.1%다. 세 VM 모두 사이징을 결정한 것은 메모리와 운영 작업이다.
- 세 인스턴스의 장애 타입이 다르기 때문에 장애 격리를 위해서 분리했다.
- Agent가 이 산정에 빠져 있다. ECS on EC2를 채택했으므로 각 VM의 MEM에 ECS Agent 약 0.12GB + CloudWatch Agent 약 0.07GB = 0.19 가 추가된다.

**백엔드**

- CPU는 RPS가 적어 계산에서 제외한다.
- MEM은 JVM heap, Spring boot runtime, 스레드 스택, Direct Buffer(카카오맵), nginx, OS, Docker를 고려해 1.48 GB가 필요하다고 도출했다.

**AI**

- CPU는 RPS가 적어 계산에서 제외한다.
- MEM은 Python runtime, 슬롯 버퍼, 단편화, 저장 워커 컨테이너, OS, Docker 를 고려해 1.36 GB가 필요하다고 도출했다.

**DB**

- CPU는 MySQL에서 평상시 API 호출에서 0.09, 백업 시 1 / Redis에서 설정되는 1 을 합산해 vCPU 2가 필요하다고 도출했다.
- MEM은 버퍼 풀, Redis maxmemory, OS, Docker를 고려해 1.80 GB가 필요하다고 도출했다.

**최종 스택**
- 백엔드, AI는 Agent를 도입해도 메모리 여유가 있어서 서비스 운영 시 여유분이 고려된다. -> small
- DB는 Agent를 도입하면 메모리가 거의 한계로 다다르기 때문에 느려질 수 있다. -> medium

</details>

### 인스턴스 공통사항

| 항목 | 값 | 근거 |
|---|---|---|
| Instance Type | `t4g` | 전 구간 I/O 대기형 → 버스터블 적합, 비용 절감 |
| Architecture | `arm64` | 3대 기준 월 $22.77 절감 |
| AMI | ECS-optimized Amazon Linux 2023 arm64 | Docker + ECS Agent 사전 설치 |
| Launch Type | ECS on EC2 | 운영 복잡도 감소 |
| Network Mode | bridge | 단일 Host·단일 Task 구조 |
| AZ | `ap-northeast-2a` | AZ 이중화 미적용 |
| Subnet | Public Subnet | NAT·Bastion 비용 삭제 |

## 5-3. 컨테이너 별 제한 사항 및 설정
> 해당 부분은 [[각 VM의 스펙|AWS-배포-설계#4-5. 각 VM의 스펙]]에서 계산했던 인스턴스 공통사항을 바탕으로 정리한다. <br>
> 더불어 컨테이너에 설정해야하는 사항에 대해 서술한다.

## 5-3-1. 인스턴스별 Task 가용량

| | `t4g.small` | `t4g.medium` |
|---|---:|---:|
| 물리 메모리 | 2,048 MiB | 4,096 MiB |
| − 커널·펌웨어 예약 | −106 | −212 |
| − `ECS_RESERVED_MEMORY` | −512 | −512 |
| **= Task 스케줄 가능 자원** | **1,430 MiB** | **3,372 MiB** |
| **CPU units** | **2,048** | **2,048** |

- `ECS_RESERVED_MEMORY` : OS, Docker, ECS Agent, CloudWatch Agent
- 미설정(기본 0) 시 ECS가 등록 메모리 전부를 Task에 배정 가능하다고 판단해, ECS Agent와 Docker daemon이 죽고 인스턴스가 클러스터에서 이탈한다.
- 컨테이너 `cpu` 합계가 2,048을 넘으면 Task가 배치되지 않고 `PENDING`에 머문다.

## 5-3-2. BACKEND

- Nginx, Spring Boot 컨테이너와 ECS Agent를 고려해 최종적으로 `t4g.small`을 이용한다.

**자원 상한**

| 컨테이너 | `cpu` | `memoryReservation` | `memory` | 비율 |
|---|---:|---:|---:|---|
| `nginx` | 256 | 64 MiB | 96 MiB | CPU 1 |
| `spring-boot` | 1,536 | 896 MiB | 1,152 MiB | CPU 6 |
| Task 합계 | 1,792 | 960 MiB | 1,248 MiB | |
| 인스턴스 여유 | 256 | | 182 MiB | CPU 12.5% / MEM 13% |

- CPU 여유는 마이그레이션 Task를 같은 인스턴스에 띄우기 위해 남긴다.

<details>
<summary>구체적인 MEM 계산과 필요한 설정</summary>

**spring-boot MEM 계산**

| 항목 | 크기 | 대응 옵션 |
|---|---:|---|
| JVM heap | 512 MiB | `-Xms512m -Xmx512m` |
| Metaspace + Code Cache | 192 MiB | `-XX:MaxMetaspaceSize=192m` |
| 스레드 스택 (45개 × 512k) | 22 MiB | `-Xss512k` |
| Direct Buffer / NIO | 96 MiB | `-XX:MaxDirectMemorySize=96m` |
| JVM 내부 (GC 구조·심볼 테이블) | 80 MiB | — |
| 실사용 추정 | 902 MiB | |
| 여유 (스파이크 흡수) | 250 MiB | |

**계산에 맞추기 위해 필요한 설정**

| 옵션 | 근거 |
|---|---|
| `-Xms512m -Xmx512m` | 두 값을 같게 두면 heap 확장 시 발생하는 일시 정지가 없어지고 메모리 사용량이 예측 가능해진다. 미지정 시 컨테이너 리밋의 25%만 heap으로 잡아 Full GC가 반복됨 |
| `-XX:MaxMetaspaceSize=192m` | 미지정 시 무제한 증가 → 컨테이너 OOM 발생 가능성 존재함 |
| `-XX:MaxDirectMemorySize=96m` | 카카오맵 아웃바운드 커넥션 풀. 미지정 시 기본값이 heap 크기와 같아져 예산을 초과할 수 있음 |
| `-Xss512k` | Spring Boot 요청 처리는 스택 깊이가 얕아 512k로 충분함 |
| `-XX:+UseSerialGC` | 아래 참조 |
| `-XX:+ExitOnOutOfMemoryError` | OOM 시 프로세스를 종료시켜 ECS가 Task를 교체하게 한다. 미지정 시 OOM 이후 좀비 상태로 남아 헬스체크만 통과하는 경우가 생김 |

<details>
<summary>SerialGC vs G1</summary>

- SerialGC : GC 스레드 1개가 애플리케이션 스레드를 전부 멈추고 힙 전체를 정리
- G1 : 힙을 수백 개 리전으로 쪼갠 뒤, 쓰레기가 많은 리전부터 골라 목표 정지 시간 안에 일부만 정리 (Garbage First)

SerialGC를 채택한다.

- heap 512MB 규모에서 정지는 약 0.5초로, G1(약 200ms)과의 차이가 작다.
- 피크 1.13 RPS 기준 정지 0.5초 동안 도착하는 요청이 0.57건이므로 영향받는 요청이 1건 미만이고, 헬스체크 타임아웃 5초 대비 10배 마진이 있어 Task 교체로 이어지지 않는다.
- G1은 리전 관리 자료구조로 약 50 MiB를 상시 사용한다. 컨테이너 여유가 182 MiB뿐이므로 27%를 소모하며 OOM 위험을 높인다.
- 또한 JVM은 "2 CPU 이상 AND 컨테이너 메모리 1,792 MiB 이상"일 때만 G1을 자동 선택한다. 우리 컨테이너는 1,152 MiB로 사용하려면 VM의 성능을 높여야 하지만 비용면에서 불리하다.

</details>

**spring-boot 추가 설정**

| 옵션 | 근거 |
|---|---|
| bind mount `/data/certs` → `/etc/letsencrypt` | ECS는 컨테이너를 새로 생성하므로 컨테이너 내부 인증서는 Task 교체마다 사라지기 때문에 볼륨으로 관리한다. |
| 인증서 갱신 자동화(certbot 사이드카 또는 Scheduled Task) | Let's Encrypt 90일 만료 → 전면 장애 |
| healthCheck `startPeriod = 120` | 짧으면 기동 중 unhealthy 판정 → Task 무한 교체 루프 |

**nginx 추가 설정**

| 옵션 | 근거 |
|---|---|
| `worker_processes auto` | vCPU 수(2)에 맞춰 자동 설정. 프로세스당 메모리가 수 MB라 부담이 없다 |
| `proxy_read_timeout 60s` | SSE로 잡 진행 상황을 푸시할 경우 3600s로 늘리고 `proxy_buffering off`를 함께 걸어야 한다. 기본 60초는 SSE 연결을 끊고, 버퍼링이 켜져 있으면 이벤트가 즉시 전달되지 않는다 → 개발팀과 SSE 도입 여부 확인 필요 |
| `links: ["spring-boot"]` | `bridge` Network Mode에서 같은 Task의 Nginx가 Spring Boot 컨테이너 이름으로 접근할 수 있도록 연결 |
| `proxy_pass http://spring-boot:8080` | Nginx와 Spring Boot는 서로 다른 컨테이너이므로 `localhost`가 아닌 Container Link 이름을 통해 통신 |

</details>

## 5-3-3. DB

- MySQL, Redis 컨테이너와 ECS Agent를 고려해 최종적으로 `t4g.medium`을 이용한다.

**자원 상한**

| 컨테이너 | `cpu` | `memoryReservation` | `memory` | 비율 |
|---|---:|---:|---:|---|
| `mysql` | 1,024 | 896 MiB | 1,280 MiB | CPU 2 |
| `redis` | 512 | 320 MiB | 512 MiB | CPU 1 |
| 상시 합계 | 1,536 | 1,216 MiB | 1,792 MiB | |
| 백업 Task (일 1회) | 256 | 384 MiB | 512 MiB | |
| 백업 중 합계 | 1,792 | | 2,304 MiB | |
| 인스턴스 여유 | 256 | | 1,068 MiB | CPU 12.5% / MEM 32% |

- CPU 여유는 백업 Task를 같은 인스턴스에 띄우기 위해 남긴다.
- CPU는 경쟁 시 배분 비율로서 MySQL : Redis = 2 : 1 이다.

<details>
<summary>백업 중 실제 CPU 배분</summary>

```
mysqld       1,024 shares  →  50%  = 1.0 vCPU
backup Task    256 shares  →  12%  = 0.25 vCPU
redis          512 shares  →  25%  = 0.5 vCPU     ← 필요량 0.001 vCPU
                            (Redis 미사용분은 mysqld·backup이 흡수)
```

- Redis에 512 shares를 주는 이유는 사용량이 아니라 굶지 않는 보장이다. 필요량은 0.001 vCPU지만, 백업이 CPU를 100% 태우는 동안에도 폴링이 즉시 응답해야 한다. 가중치를 낮게 주면 응답 지연이 사용자에게 노출된다.
- CPU 하드 캡은 컨테이너 단위로 걸 수 없다. `cpu`는 상대 가중치이므로 여유가 있으면 초과 사용하며, 이는 의도한 동작이다.

</details>

<details>
<summary>구체적인 MEM 계산과 필요한 설정</summary>

**MySQL MEM 계산**

| 항목 | 크기 | 대응 옵션 | 근거 |
|---|---:|---|---|
| InnoDB buffer pool | 512 MiB | `innodb_buffer_pool_size = 512M` | 워킹셋 140MB를 전량 상주시키고 1년치 데이터(0.82GB)의 절반까지 수용한다. 미지정 시 기본 128M으로 워킹셋이 들어가지 않아 디스크 읽기가 발생한다 |
| 커넥션 버퍼 (20 × 약 1.2 MiB) | 24 MiB | `max_connections = 20` | Backend 풀 10 + 운영 10. 미지정 시 기본값 151이며, 커넥션당 정렬·조인 버퍼가 할당되어 메모리 상한을 예측할 수 없다 |
| 임시 테이블 | 64 MiB | `tmp_table_size = 32M`<br>`max_heap_table_size = 32M` | 두 값을 같게 두어야 한다. 다르면 작은 값이 적용된다 |
| 커넥션 버퍼 측정 여유 | 66 MiB | — | 커넥션당 실제 버퍼는 쿼리 형태에 따라 달라진다 |
| mysqld 기본 RSS (performance_schema 포함) | 150 MiB | — | 낙관적 추정. MySQL 8.0은 실측 RSS가 200 MiB를 넘는 경우가 있어 실측 후 조정한다 |
| 실사용 추정 | 816 MiB | | |
| 여유 (백업·마이그레이션 스파이크 흡수) | 464 MiB | | |

**MySQL 추가 설정**

| 옵션 | 근거 |
|---|---|
| `character-set-server = utf8mb4` | 한글·이모지 저장. 초기 생성 시점에 정하지 않으면 전체 테이블 재작성이 필요해 사실상 되돌릴 수 없다 |
| `default-time-zone = '+00:00'` | UTC로 저장하고 애플리케이션에서 KST로 변환. DB에 로컬 시간을 저장하면 서버 시간대 변경 시 기존 데이터 해석이 달라진다 |
| `binlog_expire_logs_seconds = 259200` | 3일. 미지정 시 기본 30일로 `/data` 20GB를 채울 수 있다 |
| bind mount `/data/mysql` → `/var/lib/mysql` | named volume은 루트 EBS에 생성되어 인스턴스 교체 시 데이터가 사라짐 |
| `minimumHealthyPercent: 0`<br>`maximumPercent: 100` | MySQL Task 2개가 같은 볼륨에 붙어 데이터 파일이 손상됨 |
| Placement Constraint `attribute:role == db` | 다른 인스턴스로 배치되면 `/data`가 없어 빈 디렉터리에 새 DB를 초기화함 |
| `essential = true`, `stopTimeout = 120`, `startPeriod = 60`, healthCheck = `mysqladmin ping`, 로그 = `/ecs/audigo-db` | 헬스체크와 로그 보관 설정 |


**Redis MEM 계산**

| 항목 | 크기 | 대응 옵션 |
|---|---:|---|
| 데이터 실사용 (세션 1.0MB + 잡 상태 0.03MB + pub/sub 0.5MB) | 약 2 MiB | — |
| `maxmemory` 상한 | 256 MiB | `maxmemory 256mb` |
| 상한 초과분 여유 (단편화·출력 버퍼·수동 BGSAVE) | 256 MiB | — |
| 컨테이너 `memory` | 512 MiB | |
| `maxmemory` / 컨테이너 비율 | 50% | |

**Redis 추가 설정**

| 옵션 | 근거 |
|---|---|
| `maxmemory-policy volatile-lru` | `maxmemory`에 도달했을 때 TTL이 설정된 키 중에서만 LRU로 제거한다. 기본값 `noeviction`은 가득 차는 순간 쓰기 명령이 전부 실패한다. |
| `requirepass` | Redis는 기본적으로 인증이 없다. public subnet에 배치하므로 보안그룹 설정 실수 한 번이 데이터 전량 노출로 직결된다. 값은 SSM Parameter Store에서 주입 |
| `save ""` / `appendonly no` | 영속화 비활성화. 잡 상태 원본은 MySQL, 결과는 S3, 작업 소유권은 SQS에 있으므로 Redis는 캐시 역할만 한다. 영속화를 켜면 fork COW로 메모리가 최대 2배까지 늘어 512 MiB 리밋에서 위험해진다 |
| `rename-command` | 자격증명이 유출되어도 전체 삭제와 설정 변경을 막는다 |
| `essential = false`, `stopTimeout = 30`, `startPeriod = 10`, healthCheck = `redis-cli -a $REDIS_PASSWORD --no-auth-warning ping` | 헬스체크 설정 |

</details>

## 5-3-4. AI

- FastAPI, AI Worker 컨테이너와 ECS Agent를 고려해 최종적으로 `t4g.small`을 이용한다.

**자원 상한**

| 컨테이너 | `cpu` | `memoryReservation` | `memory` | 비율 |
|---|---:|---:|---:|---|
| `fastapi` | 1,024 | 480 MiB | 640 MiB | CPU 2 |
| `ai-worker` | 512 | 384 MiB | 512 MiB | CPU 1 |
| Task 합계 | 1,536 | 864 MiB | 1,152 MiB | |
| 인스턴스 여유 | 512 | | 278 MiB | CPU 25% / MEM 19% |

- CPU는 경쟁 시 배분 비율로서 FastAPI : Worker = 2 : 1 이다.

<details>
<summary>CPU 배분의 근거</summary>

- GIL 때문에 Python 프로세스는 1코어만 쓴다. FastAPI에 1,024 shares(= 1 vCPU 상당) 이상은 낭비다.
- Worker 512는 S3 read → DB INSERT만 하므로 CPU 소모가 미미하다. 다만 큐 폴링이 멈추면 작업이 적체되므로 굶지 않을 만큼은 확보한다.
- 인스턴스 여유 512는 다른 VM과 달리 필수가 아니다. 백엔드는 마이그레이션 Task, DB는 백업 Task를 위해 남겼지만 AI에는 예정된 일회성 Task가 없다. DLQ 재처리 Task를 나중에 돌릴 경우를 위한 여유로 남긴다.
- CPU 하드 캡은 컨테이너 단위로 걸 수 없다. `cpu`는 상대 가중치이므로 여유가 있으면 초과 사용하며, 이는 의도한 동작이다.

</details>

<details>
<summary>구체적인 MEM 계산과 필요한 설정</summary>

**Fast API MEM 계산**

| 항목 | 크기 | 대응 옵션 |
|---|---:|---|
| Python 런타임 RSS | 307 MiB | — |
| 슬롯 버퍼 (3 × 1MB) | 3 MiB | `MAX_CONCURRENT_JOBS=3` |
| 단편화 ×1.5 (glibc arena 미반환) | 155 MiB | `MALLOC_ARENA_MAX=2` |
| 실사용 추정 | 465 MiB | |
| 여유 (스파이크 흡수) | 175 MiB | |

**계산에 맞추기 위해 필요한 설정**

| 옵션 | 근거 |
|---|---|
| `memory = 640` (하드 리밋) | **Python에는 JVM의 `-Xmx`에 해당하는 옵션이 없다.** 프로세스가 스스로를 제한할 수단이 없으므로 컨테이너 하드 리밋이 유일한 방어선이며, 초과 시 경고 없이 OOM Kill된다 |
| `MALLOC_ARENA_MAX=2` | glibc는 스레드마다 malloc arena를 만들고 해제한 메모리를 OS에 반환하지 않아 RSS가 계속 늘어난다. 2로 제한하면 **단편화 계수 ×1.5를 실측에서 낮출 수 있다** |
| `MAX_CONCURRENT_JOBS=3` | 슬롯 버퍼 3 MiB의 근거. 슬롯당 약 1MB(프롬프트 12KB + 응답 버퍼 8KB + Python 객체 오버헤드) |
| `PYTHONDONTWRITEBYTECODE=1` | `.pyc` 생성을 막는다. 컨테이너는 매번 새로 생성되므로 캐시가 재사용되지 않고 디스크만 차지한다 |

**fastapi 추가 설정**

| 옵션 | 근거 |
|---|---|
| `ulimits nofile 65535` | 슬롯 수 = 아웃바운드 소켓 수다. **CPU·메모리에 여유가 있어도 슬롯이 FD 고갈로 직렬화**되어 처리량이 붕괴한다 |
| `linuxParameters.initProcessEnabled: true` | uvicorn이 자식 프로세스를 만들 때 좀비가 남는다. PID 1이 신호를 전달하지 않으면 **SIGTERM이 워커에 도달하지 않아 종료 처리가 무력화된다** |
| `PYTHONUNBUFFERED=1` | 미설정 시 stdout이 버퍼링되어 `awslogs` 수집이 지연되고, **크래시 시 마지막 로그가 유실된다.** 장애 원인 파악이 불가능해지는 지점이다 |
| healthCheck `startPeriod = 60` | Python 기동은 Spring보다 빠르다. 다만 SDK 초기화 시간을 고려해 60초를 둔다 |
| healthCheck `curl -f http://localhost:8000/health` | **외부 LLM API 상태를 포함하지 않는다.** 제공사 장애가 곧 Task 무한 교체가 되고, 큐에 쌓인 정상 처리 가능한 작업까지 멈춘다 |
| `essential: true` | FastAPI가 죽으면 Task를 교체한다 |

**ai-worker MEM 계산**

| 항목 | 크기 | 대응 옵션 |
|---|---:|---|
| Python 런타임 RSS | 307 MiB | — |
| 단편화 ×1.5 | 154 MiB | `MALLOC_ARENA_MAX=2` |
| 실사용 추정 | 461 MiB | |
| 여유 (스파이크 흡수) | 51 MiB | |

**계산에 맞추기 위해 필요한 설정**

| 옵션 | 근거 |
|---|---|
| `memory = 512` (하드 리밋) | fastapi와 동일하게 컨테이너 리밋이 유일한 방어선이다 |
| `MALLOC_ARENA_MAX=2` | 동일 |
| `PYTHONDONTWRITEBYTECODE=1` | 동일 |

<details>
<summary>Python 메모리 관리가 JVM과 다른 점</summary>

| | JVM (spring-boot) | Python (fastapi / ai-worker) |
|---|---|---|
| 프로세스 내부 상한 | `-Xmx`로 heap 상한 지정 | 없음 |
| 상한 초과 시 | `OutOfMemoryError` → `ExitOnOutOfMemoryError`로 정상 종료 | 컨테이너 리밋에서 SIGKILL — 로그도 남지 않음 |
| 메모리 반환 | GC가 heap을 정리 | 참조 카운팅으로 해제하되, glibc가 OS에 반환하지 않아 RSS는 줄지 않음 |

→ Python 컨테이너는 "옵션으로 맞추는" 것이 거의 불가능하고, `MALLOC_ARENA_MAX`로 증가 폭을 억제하고 하드 리밋 + 알람으로 감시하는 방식이 된다. 따라서 모니터링을 통해 메모리 사용률 80% 알림 설정이 필수이다.

</details>

**ai-worker 추가 설정**

| 옵션 | 근거 |
|---|---|
| `stopTimeout = 120`<br>`ECS_CONTAINER_STOP_TIMEOUT=120s` | ECS 종료 대기는 최대 120초인데 AI 작업은 240초다. **완료 대기가 구조적으로 불가능하므로 정리 시간만 확보**하고, 진행 중 작업은 큐 재처리에 맡긴다 |
| SQS **Visibility Timeout = 120초** | 짧으면 처리 중 메시지가 재출현해 **LLM을 두 번 호출한다(비용 2배).** 400초로 길게 고정하면 워커 사망 시 재출현까지 그만큼 기다린다. 초기값을 짧게 두고 앱이 연장하는 방식을 전제한다 |
| SQS `maxReceiveCount = 3` + **DLQ 메시지 알람** | 알람이 없으면 DLQ가 있어도 실패를 인지하지 못한다. **"이미 돈 낸 결과물이 사용자에게 도달하지 못했다"는 신호를 놓친다** |
| SQS Long Polling `WaitTimeSeconds = 20` | 짧은 폴링은 요청 수 과금이 폭증한다 |
| healthCheck 하트비트 파일 mtime 검사 | HTTP 서버가 아니라 엔드포인트가 없다. **이 수단이 없으면 워커에는 "무응답 감지"가 적용되지 않아 ECS 도입 이유의 절반이 사라진다** |
| `PYTHONUNBUFFERED=1` | fastapi와 동일 |
| `JOB_TIMEOUT_SECONDS=300` | LLM 호출 타임아웃. Visibility Timeout 설계의 기준값이 된다 |
| `essential: true` | 워커가 죽으면 큐가 소비되지 않으므로 Task 교체가 맞다 |
| 로그 | `awslogs` → `/ecs/audigo-ai` |

</details>

# 6. 보안그룹
### 6-0. 최종 결정
- VM을 분리했고, public subnet을 사용하기로 결정했기 때문에 최소한의 보안성을 지키기 위해 보안 그룹을 단단하게 설정해야 한다.
- 각 인스턴스별로 통신할 수 있는 범위를 제한했다. 내부 통신은 IP/CIDR 대신 보안그룹 참조(SG 참조)로 지정해 인스턴스가 늘거나 IP가 바뀌어도 룰을 수정하지 않도록 했다.
- 아웃바운드는 별도로 제한하지 않았다.
  - 보안적으로 봤을 때 1차 방어가 아닌, 인바운드로 침입되어 발생한 피해가 2차 피해로 이어지는 것을 막는 성격이므로 우선순위가 낮다.
  - ECR 이미지 pull, SQS·CloudWatch API 호출 등 서비스 동작에 아웃바운드가 필수로 요구된다.
  - 대상이 CDN 뒤에 있어 IP가 고정되지 않고, 보안그룹은 도메인 기반 룰을 지원하지 않아 제한 시 관리 비용만 커진다.
- ECS를 이용해 관리하기 때문에 SSH에 대한 보안그룹은 필요없으나, 초기 구축 시 확인이 필요한 경우 사용하기 위해 별도의 보안그룹을 만들어 필요 시 접근할 수 있도록 설정했다.

## 6-1. SSH
- 이름 : developer-ssh-SG
- 평시에는 어떤 인스턴스에도 부착하지 않고, 초기 구축·장애 대응 시에만 부착 후 제거한다.

| Type | Port | Source | 이유 |
| -- | -- | -- | -- | 
| SSH | 22 | 관리자 IP만 | 관리자가 초기 서버를 구축하기 위해서 |

## 6-2. BACKEND
- 이름 : backend-SG

| Type | Port | Source | 이유 |
| -- | -- | -- | -- |
| HTTPS | 443 | 0.0.0.0/0 | 사용자에게 서빙하기 위해서 |

## 6-3. DB
- 이름 : DB-SG

| Type | Port | Source | 이유 |
| -- | -- | -- | -- |
| 사용자 정의 TCP | 3306 | backend-SG | Spring Server가 데이터 저장을 할 수 있도록 |
| 사용자 정의 TCP | 3306 | AI-SG | AI가 데이터 저장을 할 수 있도록 |


## 6-4. AI
- 이름 : AI-SG

| Type | Port | Source | 이유 |
| -- | -- | -- | -- |
| 사용자 정의 TCP | 5000 | backend-SG | 백엔드 요청을 받기 위해서 |

## 6-5. SQS
- 별도의 보안그룹을 생성하지 않는다.
- SQS는 VPC 내부 리소스가 아닌 리전 단위 관리형 서비스로, HTTPS API 호출로 동작한다. 따라서 인바운드 보안그룹 설정 대상이 아니고 아웃바운드 443만 필요하다.
- 접근 제어는 보안그룹이 아닌 IAM 정책과 Queue Policy로 수행한다.

| 대상 | 역할 | 필요 권한 |
| -- | -- | -- |
| Backend | Producer | sqs:SendMessage, sqs:ReceiveMessage, sqs:DeleteMessage |
| AI | Consumer | sqs:SendMessage, sqs:ReceiveMessage, sqs:DeleteMessage |

# 7. Queue

AI 여행 일정 생성은 비동기 작업으로 처리하며, 요청과 결과 전달을 분리하기 위해 SQS Queue를 2개 사용한다.

```text
Backend
   ↓
Audigo-AI-Job-Queue
   ↓
AI Worker
   ↓
LLM API
   ↓
Audigo-AI-Result-Queue
   ↓
Backend
   ↓
DB 저장
```

| Queue | Producer | Consumer | 역할 |
| --- | --- | --- | --- |
| `Audigo-AI-Job-Queue` | Backend | AI Worker | AI 여행 일정 생성 요청 |
| `Audigo-AI-Result-Queue` | AI Worker | Backend | AI 생성 결과 전달 |

---

## 7-1. Queue 종류

### 최종 결정

- **AI Job Queue:** Standard Queue
- **AI Result Queue:** Standard Queue
- **메시지 순서 보장:** 불필요
- **중복 처리 방지:** `job_id` 기반 멱등 처리

<details>
<summary>상세 근거</summary>

각 여행 일정 생성 Job은 서로 독립적이므로 메시지 처리 순서를 보장할 필요가 없다.

Standard Queue는 메시지가 중복 전달될 수 있으므로 `job_id`를 기준으로 동일 Job이 중복 실행되거나 동일 결과가 중복 저장되지 않도록 애플리케이션에서 처리한다.

</details>

---

## 7-2. AI Job Queue

### 최종 결정

- **Queue Name:** `Audigo-AI-Job-Queue`
- **Producer:** Backend
- **Consumer:** AI Worker
- **AI 생성 1회 최대시간:** 5분
- **최대 생성 시도:** 3회
- **예상 최대 Job 처리시간:** 900초
- **Visibility Timeout:** 960초
- **LLM Retry:** AI 애플리케이션 내부에서 처리
- **동적 Visibility Timeout 연장:** 미적용
- **최종 실패:** 최대 3회 생성 실패 시 Job 실패 처리

<details>
<summary>상세 근거</summary>

AI 여행 일정 생성은 1회 최대 약 5분이 소요될 수 있다고 가정한다.

AI Worker 내부에서 최대 3회까지 생성 시도를 수행하므로 하나의 Job에 대한 최대 처리시간은 다음과 같이 설정한다.

```text
5분 × 최대 3회
= 15분
= 900초
```

AI 처리 완료 후 상태 변경 및 SQS Message 삭제에 필요한 여유시간 60초를 추가하여 Visibility Timeout을 960초로 설정한다.

```text
AI Job 최대 처리시간 900초
+
처리 완료 및 Message 삭제 여유 60초
=
Visibility Timeout 960초
```

LLM Timeout, LLM 5xx, 일시적인 Network 오류는 SQS 재전달이 아닌 AI Worker 내부에서 Retry한다.

이를 통해 AI 내부 Retry와 SQS Retry가 중첩되어 LLM API 호출 횟수가 불필요하게 증가하는 것을 방지한다.

최대 3회 생성 시도 이후에도 실패하면 Job을 최종 실패 처리하므로 `ChangeMessageVisibility`를 이용한 동적 Timeout 연장은 적용하지 않는다.

단, AI Worker 자체가 처리 도중 종료되어 SQS Message를 삭제하지 못하면 Visibility Timeout 이후 동일 Message가 다시 전달될 수 있다.

따라서 `job_id` 기반 중복 처리 방지는 필요하다.

</details>

---

## 7-3. AI Result Queue

### 최종 결정

- **Queue Name:** `Audigo-AI-Result-Queue`
- **Producer:** AI Worker
- **Consumer:** Backend
- **Visibility Timeout:** 초기 60초
- **Retry:** SQS Message 재전달
- **최대 처리 시도:** 3회
- **Retry 횟수 판단:** `ApproximateReceiveCount`
- **DLQ:** 미사용
- **최종 실패:** 3회 처리 실패 시 Job 실패 처리 후 Message 삭제

<details>
<summary>상세 근거</summary>

AI Worker가 생성한 여행 일정 결과는 Result Queue를 통해 Backend로 전달한다.

Backend의 작업은 AI 생성과 달리 결과 검증 및 DB 저장을 중심으로 하기 때문에 AI Job Queue의 960초보다 짧은 Visibility Timeout을 사용한다.

아직 실제 Backend 결과 처리시간을 측정하지 않았으므로 V1 초기값으로 60초를 설정하고 운영 이후 실제 처리시간을 기준으로 조정한다.

정상 처리 시에는 Message를 삭제한다.

```text
Result Queue
     ↓
Backend 수신
     ↓
DB 저장 성공
     ↓
DeleteMessage
```

처리에 실패하면 Message를 삭제하지 않는다.

```text
Result Queue
     ↓
Backend 수신
     ↓
처리 실패
     ↓
DeleteMessage X
     ↓
Visibility Timeout 60초
     ↓
다시 처리 가능
```

Backend는 `ApproximateReceiveCount`를 이용하여 동일 Message가 몇 번 수신되었는지 확인한다.

</details>

---

## 7-4. Retry

### AI Job Retry

- **Retry 위치:** AI Worker 내부
- **최대 생성 시도:** 3회
- **Retry 대상:** LLM Timeout, LLM 5xx, 일시적 Network 오류
- **Retry 제외:** 재시도해도 해결되지 않는 요청 오류 및 인증 오류
- **3회 실패 시:** Job 최종 실패

### Backend Result Retry

- **Retry 위치:** `Audigo-AI-Result-Queue`
- **최대 처리 시도:** 3회
- **Retry 대상:** DB 일시 장애, Backend 일시 오류
- **Retry 제외:** 잘못된 Message 형식 등 재시도로 해결되지 않는 오류
- **3회 실패 시:** Job 최종 실패 후 Message 삭제
- **DLQ:** 미사용

<details>
<summary>상세 동작 방식</summary>

### AI Retry

```text
AI Job 수신
   ↓
LLM 호출
   ↓
실패
   ↓
AI 내부 Retry
   ↓
최대 3회 시도
   ↓
성공 → Result Queue 전달
실패 → Job 최종 실패
```

SQS 재전달을 정상적인 LLM Retry 방식으로 사용하지 않는다.

---

### Backend Result Retry

```text
Result Message
     ↓
Backend 수신 1회
     ↓
처리 실패
     ↓
60초 후 재전달
     ↓
Backend 수신 2회
     ↓
처리 실패
     ↓
60초 후 재전달
     ↓
Backend 수신 3회
     ↓
처리 실패
     ↓
Job 최종 실패
     ↓
DeleteMessage
```

Backend가 완전히 중단된 경우에는 Message를 Receive하지 않기 때문에 Retry 횟수가 증가하지 않는다.

```text
Backend DOWN

Result Queue
├─ Result A
├─ Result B
└─ Result C

→ Queue에 그대로 대기

Backend 복구
     ↓
대기 Message 처리
```

</details>

---

## 7-5. 최종 실패 처리

### 최종 결정

- **AI 생성 3회 실패:** Job 실패 처리
- **Backend Result 처리 3회 실패:** Job 실패 처리
- **사용자:** 새로운 AI 여행 일정 생성 요청 가능
- **DLQ:** 사용하지 않음
- **실패한 Result Message:** 삭제
- **기존 AI 결과 복구:** 하지 않음

<details>
<summary>선택 이유 및 트레이드오프</summary>

V1에서는 DLQ 생성, 모니터링, 장애 원인 확인, Redrive와 같은 별도의 운영 절차를 추가하지 않는다.

일시적인 장애는 Retry를 통해 최대 3회까지 처리하고, 이후에도 정상적으로 처리되지 않는 경우 해당 Job을 최종 실패 처리한다.

사용자에게는 생성 실패를 표시하고 새로운 여행 일정을 다시 생성할 수 있도록 한다.

따라서 다음과 같은 트레이드오프를 허용한다.

```text
AI 생성 성공
   ↓
Backend 결과 처리 실패 × 3
   ↓
Job 최종 실패
   ↓
Result Message 삭제
   ↓
기존 AI 생성 결과 복구 X
   ↓
사용자 재생성
```

즉 V1에서는 **AI 생성 결과의 복구 가능성보다 Queue 운영 구조의 단순성을 우선한다.**

</details>

## 7-6. Worker Polling

### 최종 결정

* **Polling 방식:** Long Polling
* **WaitTimeSeconds:** 20초
* **Worker 동시 처리 수:** 1개 Job
* **ReceiveMessage MaxNumberOfMessages:** 1개
* **HTTP Client Timeout:** 30초 이상

<details>
<summary>상세 근거</summary>
<br>
SQS의 `WaitTimeSeconds`는 최대 20초까지 설정할 수 있다. 따라서 20초보다 길게 설정할 수는 없다.

`WaitTimeSeconds`는 AI 생성 처리시간이나 사용자의 대기시간을 의미하지 않는다.

Worker가 Long Polling 요청을 보낸 뒤 Queue에 Message가 도착하면, SQS는 20초를 모두 기다리지 않고 즉시 Message를 반환한다.

```text
AI Worker가 Queue를 Long Polling 중
        ↓
사용자가 여행 생성 요청
        ↓
Backend가 Job Queue에 Message 전송
        ↓
SQS가 즉시 AI Worker에 Message 반환
        ↓
AI 생성 시작
```

따라서 여행 생성 API 호출 횟수가 적을수록, 빈 Queue를 짧은 간격으로 반복 조회하는 Short Polling보다 Long Polling 20초가 적합하다.

Queue가 비어 있을 때는 최대 20초 동안 대기한 뒤 빈 응답을 반환하므로, 단일 Worker 기준 빈 Queue 조회 요청은 최대 분당 약 3회로 줄어든다.

```text
WaitTimeSeconds = 20초

빈 Queue 상태
→ ReceiveMessage 최대 분당 약 3회
→ 불필요한 Polling 요청 및 비용 감소
```

Worker 동시 처리 수는 V1에서 1개로 제한한다.

AI 생성은 최대 5분이 소요되는 장기 작업이며, 실제 LLM 처리시간·메모리 사용량·LLM API 동시 요청 제한이 아직 측정되지 않았다. 따라서 초기에는 한 번에 하나의 Job을 안정적으로 처리하고, 운영 데이터로 확장 여부를 판단한다.

또한 `MaxNumberOfMessages`를 1로 설정한다. 처리 가능한 수보다 많은 Message를 미리 수신하면, 대기 중인 Message의 Visibility Timeout이 만료되어 중복 처리될 수 있기 때문이다.

```text
AI Worker 처리 가능 Job: 1개
ReceiveMessage MaxNumberOfMessages: 1개
```

V1 운영 후 Queue Backlog 또는 가장 오래 대기한 Message 시간이 지속적으로 증가하고, CPU·Memory·LLM API 동시 요청 제한에 여유가 확인되면 Worker 동시 처리 수를 2개 이상으로 조정한다.

</details>

***

## 7-7. Message 삭제 시점

AI Worker는 `Audigo-AI-Job-Queue`의 Message를 처리하고, 생성 결과는 `Audigo-AI-Result-Queue`를 통해 Backend에 전달한다.

### 최종 결정

* **AI Job Queue Message Delete 시점:**
  LLM 응답 검증과 Result Queue 전송이 모두 성공한 직후

* **Result Queue Message Delete 시점:**
  Backend의 DB 저장과 Job 상태 변경이 성공한 직후

<details>
<summary>상세 근거</summary>

AI Worker는 DB에 직접 결과를 저장하지 않으므로, DB 저장 완료를 Job Queue Message 삭제 기준으로 사용할 수 없다.

또한 LLM 응답만 받은 뒤 Job Queue Message를 삭제하면, 이후 Result Queue 전송이 실패했을 때 Backend는 생성 결과를 받지 못한다. 따라서 AI Worker는 생성 결과 또는 최종 실패 상태를 Result Queue에 성공적으로 전송한 뒤 Job Queue Message를 삭제한다.

LLM 호출, 결과 검증 또는 Result Queue 전송에 실패한 경우에는 Job Queue Message를 삭제하지 않는다. 이후 Visibility Timeout이 만료되면 해당 Job은 다시 처리된다.

Result Queue Message는 Backend가 DB에 여행 일정과 Job 상태를 저장한 뒤 삭제한다. DB 저장에 실패하면 Message를 삭제하지 않아 재처리할 수 있다.

SQS는 동일 Message를 중복 전달할 수 있으므로, Backend는 `job_id`를 기준으로 동일 결과가 중복 저장되지 않도록 멱등 처리한다.

</details>


# 8. Web

### 최종 결정

* **Frontend Hosting:** Vercel
* **Vercel Plan:** Pro — 배포 권한 1개
* **선택 이유:** 프론트엔드 전담 인력이 없는 상황에서 AI로 생성·수정한 화면을 빠르게 확인하고 배포하기 위해 사용한다.
* **Domain:** 초기에는 Vercel 기본 도메인(`{project-name}.vercel.app`)을 사용하고, 서비스 도메인 확정 후 Custom Domain을 연결한다.
* **HTTPS:** Vercel 기본 제공 HTTPS 사용
* **배포 방식:** GitHub Repository 연동 후 Production Branch 병합 시 Production 배포, Pull Request 및 기타 Branch Push 시 Preview 배포
* **GitHub 연동:** 사용

<details>
<summary>상세 근거</summary>

Vercel은 GitHub Repository를 연결하면 코드 변경 시 빌드와 배포를 자동으로 수행한다. 프론트엔드 전담 인력이 없는 현재 팀에서는 AI로 생성한 화면을 수정한 뒤 별도의 서버 접속, 빌드 파일 업로드, CDN 캐시 무효화 없이 Preview URL에서 바로 확인할 수 있다.

Production Branch에 병합하기 전 Pull Request 또는 개발 Branch에서 Preview 배포본을 확인하므로, AI가 생성한 화면의 레이아웃·기능·API 연결을 먼저 검증한 뒤 운영 환경에 반영할 수 있다.

```text
개발 Branch 또는 Pull Request Push
        ↓
Vercel Preview 배포
        ↓
화면 및 API 연결 확인
        ↓
Production Branch 병합
        ↓
Vercel Production 배포
```

Vercel은 기본 도메인과 연결한 Custom Domain에 HTTPS 인증서를 자동으로 제공한다. Custom Domain을 사용하려면 도메인을 구매한 뒤 Vercel이 안내하는 DNS 레코드를 등록해야 한다.

S3 + CloudFront도 정적 프론트엔드 호스팅에는 사용할 수 있지만, S3 업로드, CloudFront 배포 설정, 캐시 무효화, 도메인 및 인증서 설정을 별도로 구성해야 한다. V1에서는 인프라 비용보다 빠른 화면 개발·검증·배포가 더 중요하므로 Vercel을 선택한다.

Vercel Hobby 플랜은 무료이지만 비상업적 개인 용도로 제한된다. 초기 스타트업을 가정한 팀 서비스의 운영 목적이 이에 해당하는지 불명확하므로, 운영 배포는 Pro 플랜을 사용한다.

현재 Vercel Pro는 월 20달러이며 배포 권한 1개와 20달러 사용량 크레딧을 포함한다. 추가 배포 권한은 인당 월 20달러이고, 조회 전용 Viewer 권한은 무료로 추가할 수 있다. 

</details>

# 9. Secret / Configuration 관리

Secret은 Source Code와 Git Repository에 저장하지 않는다.

운영 환경의 Secret은 AWS Secrets Manager에 저장한다. ECS는 Task가 시작될 때 필요한 Secret을 한 번에 가져와 각 컨테이너의 환경변수로 주입한다.

## 9-1. 최종 결정

- **Secret 저장 위치:** AWS Secrets Manager
- **Secret 주입 방식:** ECS Task 시작 시 컨테이너 환경변수로 주입
- **접근 제어:** ECS Task Execution Role에 필요한 Secret 접근 권한만 부여
- **로컬 개발:** `.env` 사용, Git에 저장하지 않음
- **CI/CD:** GitHub Actions에는 운영 Secret을 저장하지 않음

## 9-2. ECS Task별 주입 Secret

| ECS Task | 주입 Secret |
| --- | --- |
| Backend | DB Username, DB Password, Redis Password, JWT Secret, OAuth Client Secret, Kakao REST API Key |
| AI Worker | LLM API Key |
| 해당 기능을 호출하는 Task | 기타 외부 API Key |

DB Host, DB Port, Redis Host, SQS Queue URL, AWS Region, LLM Model 이름 등은 Secret이 아닌 설정값이므로 일반 환경변수로 관리한다.

Secret 값이 변경되면 ECS Service를 새로 배포하여 변경된 값을 가진 Task를 실행한다.

# 10. Monitoring / Logging / Alarm

V1에서는 Prometheus, Loki, Grafana 같은 별도 모니터링 서버를 구축하지 않는다.

Backend, AI Worker, MySQL, Redis는 모두 **ECS on EC2**로 실행하고, Amazon CloudWatch 기반으로 로그 확인·장애 감지·이메일 알림을 구성한다.

V1은 다중 인스턴스 고가용성보다 비용을 우선한다. 따라서 장애를 빠르게 발견하고 복구할 수 있도록 필요한 지표와 알림만 수집한다.

---

## 10-1. 최종 결정

- **모니터링 플랫폼:** Amazon CloudWatch
- **컨테이너 로그 수집:** ECS Task의 `awslogs` Log Driver
- **EC2 Host Memory / Disk 수집:** CloudWatch Agent를 ECS `DAEMON` Service로 배포
- **로그 보관 기간:** 7일
- **EC2 및 서비스 지표 알림:** CloudWatch Alarm
- **ECS Task 중단 알림:** EventBridge `ECS Task State Change`
- **알림 방식:** Amazon SNS Email
- **SNS Topic:** `Audigo-Alert-Topic`
- **알림 수신자:** Cloud 담당자 2명
- **Container Insights Enhanced / EC2 Detailed Monitoring:** V1 미사용

<details>
<summary>상세 근거</summary>

V1은 Backend, AI Worker, DB/Redis를 각각 단일 EC2에서 실행한다. 비용은 낮지만 각 EC2와 ECS Task가 장애 지점이 될 수 있다.

따라서 인스턴스를 이중화하는 대신, 자원 부족·Task 중단·Queue 적체·백업 실패를 빠르게 확인하고 복구하는 방식으로 운영한다.

</details>

---

## 10-2. 수집 대상 및 지표

| 대상 | 수집 지표 또는 로그 | 목적 |
| --- | --- | --- |
| Backend EC2 | CPU, Memory, Disk, Status Check | 서버 자원 부족 및 EC2 장애 확인 |
| AI EC2 | CPU, Memory, Disk, Status Check | AI Worker 실행 환경 확인 |
| DB EC2 | CPU, Memory, DB Data Disk, Status Check | DB 서버 및 저장 공간 부족 확인 |
| Backend | API 5xx, 요청 로그 | API 오류 확인 |
| AI Worker | 최종 실패 Job, 처리 로그 | AI 생성 실패 확인 |
| SQS | 대기 Message 수, 가장 오래 대기한 Message 시간 | Worker 또는 Backend 처리 지연 확인 |
| MySQL / Redis | Error Log, Task 중단 | DB 및 Cache 장애 확인 |
| Backup | 성공 / 실패 로그 | 데이터 복구 가능 여부 확인 |

### 최종 결정

- EC2 CPU는 기본 `CPUUtilization` 지표를 사용한다.
- EC2 Memory와 Disk는 CloudWatch Agent의 `mem_used_percent`, `disk_used_percent`를 사용한다.
- DB Disk는 MySQL 데이터가 저장되는 EBS Mount Point를 기준으로 수집한다.
- MySQL Connection, Slow Query, Redis 내부 Memory는 V1에서 지속 수집하지 않는다.

<details>
<summary>상세 근거</summary>

EC2 기본 지표에는 CPU와 Status Check가 포함되지만 Memory와 Disk 사용률은 포함되지 않는다.

CloudWatch Agent를 ECS `DAEMON` Service로 배포하면 ECS Cluster에 등록된 각 EC2에서 Agent Task가 하나씩 실행된다. 따라서 EC2마다 SSH로 Agent를 직접 설치하지 않는다.

V1에서는 필요한 Host Memory와 Disk 지표만 수집해 Custom Metric 수와 비용을 제한한다.

</details>

---

## 10-3. Logging

| 대상 | CloudWatch Log Group | 보관 기간 |
| --- | --- | --- |
| Backend ECS Task | `/audigo/backend` | 7일 |
| AI ECS Task | `/audigo/ai` | 7일 |
| MySQL ECS Task | `/audigo/mysql` | 7일 |
| Redis ECS Task | `/audigo/redis` | 7일 |
| Backup Task 또는 Script | `/audigo/backup` | 7일 |

### 최종 결정

- 모든 ECS Task는 `awslogs` Log Driver를 사용한다.
- 일반 로그는 `stdout`, 오류 로그는 `stderr`로 출력한다.
- Backend와 AI Worker는 구조화 로그를 출력한다.
- MySQL과 Redis Error Log도 CloudWatch Logs로 전송한다.
- Secret, Password, Token, API Key, 요청 Body 전체, LLM 원문 응답은 로그에 기록하지 않는다.

<details>
<summary>로그 항목 기준</summary>

Backend 로그에는 아래 정보를 포함한다.

```text
request_id
method
path
status
duration_ms
error_code
```

AI Worker 로그에는 아래 정보를 포함한다.

```text
job_id
event
status
attempt
duration_ms
error_code
```

AI Worker의 `AI_JOB_FAILED` 로그는 내부 Retry를 모두 사용한 뒤 최종 실패한 경우에만 기록한다.

</details>

---

## 10-4. ECS Health Check 및 복구

### 최종 결정

- Backend, MySQL, Redis는 ECS Task Definition에 Container Health Check를 설정한다.
- Backend와 FastAPI는 HTTP Health Endpoint를 이용하여 상태를 확인한다.
- AI Worker는 HTTP Server가 아니므로 Heartbeat 파일의 갱신 여부를 이용하여 상태를 확인한다.
- Health Check가 `retries: 3`회 실패하면 ECS가 Task를 비정상 상태로 판단한다.
- ECS Service는 `desiredCount: 1`을 유지하도록 설정해 중단되거나 비정상인 Task를 교체한다.

<details>
<summary>상세 근거</summary>

Backend와 FastAPI는 HTTP 요청을 처리하는 Application이므로 각각 Health Endpoint를 통해 Process가 정상적으로 요청을 처리할 수 있는지 확인한다.

Health Check에는 LLM API 등 외부 서비스 상태를 포함하지 않는다. 외부 API 장애를 Application 자체 장애로 판단하면 정상적인 Container가 반복적으로 재시작될 수 있기 때문이다.

AI Worker는 SQS를 Long Polling하는 Worker이므로 별도의 HTTP Endpoint를 만들지 않는다.

대신 Worker가 정상적으로 Polling Loop를 실행하고 있을 때 Heartbeat 파일을 주기적으로 갱신하도록 하고, 일정 시간 동안 파일이 갱신되지 않으면 Container Health Check가 실패하도록 구성한다.

다만 Container Health Check는 Worker Process 자체의 상태를 확인하는 용도이다.

실제로 AI 작업 처리가 지연되고 있는지는 다음 SQS 지표를 함께 확인한다.

대기 Message 수
가장 오래 대기한 Message 시간

따라서 AI 영역에서는 FastAPI HTTP Health Check + AI Worker Heartbeat Health Check + SQS 처리 지연 모니터링을 함께 사용한다.

</details>

---

## 10-5. Alarm 및 이메일 알림

- **SNS Topic:** `Audigo-Alert-Topic`
- **수신자:** Cloud 담당자 2명
- **CloudWatch Alarm 상태:** `ALARM`, `OK`
- **ECS Task 중단:** `STOPPED` 이벤트 발생 시 Email 전송

| 대상 | 지표 | Alarm 조건 | Alarm 수 |
| --- | --- | --- | ---: |
| Backend / AI / DB EC2 | CPU 사용률 | 80% 초과, 15분 지속 | 3 |
| Backend / AI / DB EC2 | Memory 사용률 | 80% 초과, 15분 지속 | 3 |
| Backend / AI / DB EC2 | Disk 사용률 | 80% 초과, 15분 지속 | 3 |
| Backend / AI / DB EC2 | `StatusCheckFailed` | 1 이상, 5분 지속 | 3 |
| Backend | API 5xx 수 | 5회 이상, 5분 | 1 |
| AI Worker | AI Job 최종 실패 수 | 1회 이상, 5분 | 1 |
| AI Job Queue | 대기 Message 수 | 3개 이상, 15분 지속 | 1 |
| AI Job Queue | 가장 오래 대기한 Message 시간 | 15분 이상 | 1 |
| Result Queue | 가장 오래 대기한 Message 시간 | 5분 이상 | 1 |
| Backup | Backup 실패 수 | 1회 이상 | 1 |

- **총 CloudWatch Alarm 수:** 18개
- **ECS Task 중단 알림:** CloudWatch Alarm이 아닌 EventBridge에서 SNS Email로 전송

<details>
<summary>ECS Task 중단 알림 기준</summary>

Backend, AI Worker, MySQL, Redis Task가 중단되면 EventBridge가 `ECS Task State Change` 이벤트를 수신하고 SNS Topic으로 이메일을 전송한다.

```text
ECS Task STOPPED
        ↓
EventBridge
        ↓
SNS Topic
        ↓
담당자 Email
```

Container Health Check의 `retries: 3`은 Health Check 재시도 횟수이며, “Task가 3회 재시작된 뒤 알림”을 의미하지 않는다.

V1에서는 단일 Task 구조이므로 Task가 실제로 중단되면 즉시 알림을 받는다. 배포 과정에서도 기존 Task 종료 알림이 발생할 수 있으므로 이메일의 `stoppedReason`을 확인한다.

</details>

---

## 10-6. 비용 관리

### 최종 결정

- Prometheus, Loki, Grafana 서버는 구축하지 않는다.
- Container Insights Enhanced와 EC2 Detailed Monitoring은 사용하지 않는다.
- Host Memory와 Disk는 필요한 지표만 수집한다.
- CloudWatch Logs 보관 기간은 7일로 제한한다.
- Debug 로그, 요청 Body, LLM 원문 응답, 전체 SQL Query는 기록하지 않는다.
- CloudWatch Alarm은 18개만 운영하고, 운영 후 Billing에서 사용량을 확인한다.

<details>
<summary>상세 근거</summary>

CloudWatch Logs, Custom Metric, Alarm은 사용량에 따라 비용이 발생할 수 있다.

V1에서는 수집 지표와 로그 보관 기간을 제한해 비용을 관리한다. 비용이 예상보다 높으면 로그 레벨, 로그 보관 기간, Custom Metric 수를 우선 조정한다.

SNS Email은 초기 사용량에서는 비용 부담이 낮고, 별도 협업 도구를 도입하지 않아도 빠르게 구축할 수 있으므로 V1 알림 채널로 사용한다.

</details>

# 11. 현재 구조의 한계 정의

이 구조는 V1의 비용과 구축 속도를 우선한 구조다. 아래 항목은 알려진 한계이며, 장애가 없다는 의미로 해석하면 안 된다.

| 한계 | 현재 구조에서 발생하는 영향 | 다음 단계의 개선 방향 |
| --- | --- | --- |
| 단일 AZ·단일 EC2 | Backend, AI, DB 중 어느 Host 하나가 장애 나면 해당 역할 전체가 중단된다. ECS는 Task만 교체한다. | Multi-AZ, 역할별 다중 EC2, Auto Scaling |
| 단일 Task·고정 Port | Backend 배포 중 기존 Task를 먼저 내려야 하므로 짧은 중단이 발생한다. | ALB, 동적 Port, 최소 2개 Task, Rolling 또는 Blue/Green 배포 |
| DB와 Redis의 단일 Host | DB Host 장애가 데이터·Cache 모두에 영향을 준다. | RDS, ElastiCache 또는 별도 DB Host와 복제 전략 |
| AI Worker 동시성 1 | 평균 처리 시간이 길거나 생성 요청이 몰리면 Queue 대기가 늘어난다. | 실제 LLM 처리 시간과 API Rate Limit을 확인한 뒤 Worker 동시성·Host 수 확장 |
| SQS Standard at-least-once | Task 종료·Ack 실패 시 LLM 호출이 중복될 수 있다. | Durable Attempt 관리, Outbox, 멱등성 강화 |
| DLQ 미사용 | 반복 실패 또는 잘못된 Message가 Main Queue에서 반복되며 Message Retention 이후 유실될 수 있다. | DLQ, Redrive 절차, Poison Message 알림 추가 |
| DB와 SQS 비원자성 | DB에만 남고 Queue로 전송되지 않은 Job이 생길 수 있다. | Transactional Outbox 또는 재조정 Worker |
| Public Subnet | SG 설정 실수나 Host 취약점이 외부 노출로 이어질 수 있다. | Private Subnet, NAT 또는 VPC Endpoint, Bastion/SSM 중심 운영 |
| 7일 로그 보관 | 장기 장애 분석과 감사 추적이 어렵다. | S3 Archive 또는 보관 기간 연장 |
| Email 중심 알림 | 담당자가 즉시 확인하지 못하면 복구가 지연될 수 있다. | 슬랙이나 디코로 실제 핸드폰으로 알림이 올 수 있도록 개선 |
| Backup 성공 검증 부족 | 실패 로그만으로는 스케줄러가 아예 실행되지 않은 상황을 완전히 감지하지 못한다. | 관리형 DB, Backup 검증 프로세스 구축 |
