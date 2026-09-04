> 이 페이지에서는 [[CSP 결정하기|CSP-결정하기]]에서 결정된 CSP인 AWS에 대해서 어떤 전략을 통해 어떤 전략으로 인프라를 구성할 지 정의한다.

# 최종 AWS 구성
| 영역 | 최종 결정 | 핵심 근거 |
| --- | --- | --- |
| Region | ap-northeast-2 (Seoul) | 주요 사용자가 한국에 위치 |
| VPC | Custom VPC | 초기 구축 부담은 작고 운영 후 이전 비용은 큼 |
| VPC CIDR | 10.10.0.0/16 | 주소 관리 및 향후 Subnet 구분 용이 |
| Subnet | Public Subnet | 외부 API 통신 필요 + NAT 비용/복잡도 회피 |
| VM | ECS | 현재 규모에서 비용과 운영 복잡도 적합 |
| Backend | 별도 EC2 (Srping Boot + Nginx) | 낮은 운영 복잡도와 빠른 배포에 적합 |
| AI | 별도 EC2 (Fast API) | 장기 작업과 Backend 장애 영향 분리 |
| DB | 별도 EC2 (MySQL + Redis) | 현재 규모에서 관리형 서비스 대비 비용 절감 |
| Queue | SQS | AI Job 유실 방지 및 재시도 |
| Registry | Docker Hub | 빠른 배포와 비용 절감 |
| Web | S3+Cloudfront | 초기 구축 후 간단한 배포 파이프라인 구축 |
| Monitoring | CloudWatch + Alarm | 자체 모니터링 스택 구축 부담 완화 및 효율적인 모니터링 |

# 1. Region
- [한국 서빙 P50 기준](https://www.cloudping.co/)
  - 가장 저렴한 리전(미국 동부-버지니아 북부) 기준 레이턴시 : 199.59ms
  - 한국 리전 레이턴시 : 1.30ms
- 한국 리전이 가장 저렴한 버지니아 리전보다 약 153.53배 더 빠르다.
- 이 정도 수치의 차이는 실제로 사용자가 느끼기에 실시간 vs 약간의 버퍼링 수준이다.
- 서비스 특성 상 장소 이동 시마다 우리 서비스를 이용하기 때문에 약간의 느림이 체감된다면, 빠름을 중시하는 한국인 성격 상 이탈률이 높아질 가능성이 있다.
- 따라서 우리나라 국민을 대상으로 서비스하기 때문에 한국 리전으로 선정하여 네트워크 지연을 줄인다.

# 2. VPC

### 최종 결정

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

### 최종 결정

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

### 적용 이유

- 팀원들이 장애 발생 시 서버 상태와 애플리케이션 로그를 직접 확인할 수 있도록 **CloudWatch 조회 권한을 제공한다.**
다만 불필요한 인프라 변경을 방지하기 위해 담당 역할에 필요한 권한만 부여한다.
Root Account는 EC2 생성, VPC 구성, 배포, 모니터링 등의 일반적인 운영에 사용하지 않고 **Root 권한이 필요한 계정 수준의 작업에만 사용한다.**

# 4. VM

## 4-1. 요약하기
Backend, AI Worker, DB의 워크로드와 장애 원인이 서로 다르기 때문에 각각 별도의 VM으로 구성하기로 결정했다. <br>
V1에서는 예상 Peak Traffic이 약 1.13 RPS 수준으로 높지 않기 때문에 다중 인스턴스는 고려 대상에서 제외하고 각 역할별 단일 VM으로 시작한다. <br>
각 서비스는 하나의 VM에 여러 서비스가 올라가기 때문에 자원 격리가 필요하고, 팀원이 관리하기 쉽도록 인스턴스와 컨테이너는 ECS로 관리한다.

## 4-2. 서비스를 띄울 수 있는 방법
> 자원 격리와 관리하기 쉬운 구조로 되어있다면 안정성을 높이고 운영 복잡도를 낮출 수 있기 때문에 컨테이너를 사용한다.<br>
> Docker Compose 같이 통일된 구조로 관리할 수 있고, 자원 격리가 가능한 서비스를 선택하기로 했다.
### systemd
- systemd 는 유닛 파일을 서비스별로 만들어서 병렬로 여러 백그라운드 서비스를 띄울 수 있지만 여러 서비스가 동시에 돌아갈 때 OOM 등의 문제를 방지할 수 없기 때문에 컨테이너를 이용하기로 했다.
  - 만약 우리가 예산이 넘친다면 여유롭게 설정해서 이 문제가 발생하지 않게 할 수 있지만 현재 우리 예산 목표에서는 컨테이너를 통해 필요한 양의 자원만 사용하는 게 적합하다.
### 컨테이너
- 컨테이너를 이용할 수 있는 서비스로는 docker, Podman가 존재하는데 우리 팀의 상황을 고려해보았을 때 가장 익숙하게 사용할 수 있는 docker를 선택했다.
  - Podman이 데몬을 쓰지 않아 보안적으로 더 좋지만 현재 우리는 보안성을 어느정도 포기한 상태이다.

## 4-3. 이미지 관리 : Registry 선택하기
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

## 4-4. public vs private
> 운영복잡도를 낮추기 위해서 보안성을 일부 감수하기 때문에 public 서브넷에 배치한다.

- private로 할 경우
  - 이미지 pull/push, 외부 API 이용 등의 이유로 세가지 VM 모두 NAT와 Bastion이 필요한 상황이다.
  - 이는 비용과 운영복잡도를 높인다.

## 4-5. 컨테이너 서비스 선택하기
> 컨테이너 서비스는 비용과 운영 복잡도를 고려한 결과 ECS를 이용하기로 했다.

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

## 4-6. 각 VM의 스펙
> 해당 부분은 [[CSP 결정하기의 2. VM별 필요 자원 산정|CSP-결정하기#2-VM별-필요-자원-산정]]에서 계산했던 필요 자원을 베이스로 정리한다.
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
| Network Mode | `awsvpc` | Task 단위 보안그룹 부여 가능 |
| AZ | `ap-northeast-2a` | AZ 이중화 미적용 |
| Subnet | Public Subnet | NAT·Bastion 비용 삭제 |

> 인스턴스 별 컨테이너 제한 사항을 정의한다.
### BACKEND
- Nginx, Spring Boot 컨테이너와 ECS Agent를 고려해 최종적으로 t4g.small을 이용한다.
**Nginx**

**Spring Boot**

**ECS Agent**

### DB
- MySQL, Redis 컨테이너와 ECS Agent를 고려해 최종적으로 t4g.medium을 이용한다.
**MySQL**

**Redis**

**ECS Agent**

### AI
- Fast API 컨테이너와 ECS Agent를 고려해 최종적으로 t4g.small을 이용한다.
**Fast API**

**ECS Agent**

## 5. 보안그룹
> VM을 분리했고, public subnet을 사용하기로 결정했기 때문에 최소한의 보안성을 지키기 위해 보안 그룹을 단단하게 설정해야 한다.

### BACKEND
- 

### DB
- 

### AI
- 

## 6. Queue

## 7. Web

## 8. Monitoring / Logging / Alarm

## 현재 구조의 한계 정의