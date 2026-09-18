# 3-1. ALB 문제점과 해결 방안

> V1의 단일 Nginx 진입 구조를, REST API와 WebSocket을 독립적으로 확장·복구할 수 있는 단일 HTTPS/WSS 진입점으로 전환한다.

## 0. 요약

V1은 Backend EC2 한 대의 Nginx가 TLS 종료와 Spring Boot 프록시를 함께 담당한다. Nginx, Backend EC2 또는 Spring Boot Task 중 하나라도 중단되면 사용자는 로그인, 일정 조회, 일정 생성 요청·상태 확인을 할 수 없다. V2에서 WebSocket까지 같은 진입점으로 제공하면, 단일 Nginx를 유지하는 방식은 가용성과 배포의 병목이 된다.

V2는 인터넷 공개 Application Load Balancer(ALB) 하나를 두 AZ에 배치하고, URL 경로별 Target Group으로 요청을 분기한다. ALB는 정상 Target에만 새 요청을 전달하며, REST API와 WebSocket Service의 확장·배포를 독립적으로 가능하게 한다.

| 구분 | V1 | V2 최종 결정 |
| --- | --- | --- |
| 외부 진입점 | Backend EC2의 Nginx | Internet-facing ALB |
| TLS 종료 | Nginx | ALB의 ACM 인증서 |
| 요청 분기 | 단일 Spring Boot Task | `/api/*`와 `/ws/*` Target Group 분리 |
| 장애 Task 제외 | 수동 확인·복구 | ALB Health Check로 신규 요청 제외 |
| AI Worker 노출 | Backend 경유 | ALB Target으로 등록하지 않음. SQS를 통해서만 처리 |

## 1. V1 현재 구성과 한계

V1의 Nginx는 HTTPS 요청을 받아 단일 Spring Boot Task로 전달하고, 도메인·TLS 설정도 함께 관리한다. 현재 트래픽과 빠른 MVP 배포라는 목표에서는 단순한 구성이었지만, 다음 조건부터 한계가 분명해진다.

- Nginx 또는 Backend EC2가 중단되면 정상 Spring Boot Task가 있어도 사용자가 접근할 진입점이 없다.
- REST API와 WebSocket은 연결 유지 방식과 자원 사용량이 다르지만, 단일 Task·단일 Nginx에서 함께 운영하면 한쪽 부하가 다른 기능에 영향을 준다.
- 고정 Host Port 구조에서는 신규 Task를 먼저 준비한 뒤 트래픽을 전환하기 어렵다.
- 서버별 Nginx를 두면 인증서와 프록시 규칙을 여러 곳에서 관리해야 하며, 별도 Nginx를 한 대만 두면 다시 단일 장애점이 된다.
- DNS Round Robin만으로 여러 Backend를 분산하면 비정상 서버가 DNS 캐시에 남는 동안 사용자 요청이 계속 전달될 수 있다.

사용자에게는 단순히 “서버 한 대가 죽었다”가 아니라, 로그인·여행 일정 조회·생성 상태 확인이 모두 실패하는 전체 서비스 장애로 보인다. V2의 목표는 이 장애를 정상 Target으로의 자동 전환으로 좁히는 것이다.

## 2. 대안 비교

| 대안 | 경로 기반 분기 | 비정상 Target 자동 제외 | TLS·인증서 관리 | WebSocket 적합성 | Audigo V2 평가 |
| --- | --- | --- | --- | --- | --- |
| Nginx 단일 유지 | 가능 | 별도 구현 필요 | 단일 서버 관리 | 가능 | Nginx 자체가 단일 장애점 |
| 각 Backend에 Nginx 배치 | 제한적 | 상위 분산 장치 필요 | 서버마다 관리 | 가능 | 운영 대상과 인증서 관리가 증가 |
| DNS Round Robin | 불가 | 불가 | 각 서버가 담당 | 가능 | DNS 캐시 때문에 장애 서버 회피가 늦음 |
| NLB | 동일 Listener의 HTTP Path 분기 불가 | 가능 | 가능 | 장기 TCP 연결에는 적합 | 포트·도메인 분리 또는 별도 L7 Proxy가 필요 |
| ALB | 가능 | 가능 | ACM과 통합 | HTTP Upgrade 기반 WebSocket 지원 | 최종 선택 |

NLB는 TCP/UDP, 고정 IP, 매우 많은 순수 TCP 연결이 핵심인 서비스에 적합하다. NLB에서 HTTP 경로 기반 분기를 구현하려면 NLB 뒤에 Nginx와 같은 별도의 L7 Proxy를 추가해야 한다. 이 경우 Proxy의 Multi-AZ 구성, 장애 대응, 인증서·TLS 종료 지점 관리가 추가되어 운영 복잡도가 증가한다. NLB에서 TLS를 종료하더라도 NLB는 URL Path를 기준으로 분기하지 못하므로 L7 Proxy는 여전히 필요하다. 또한 순수 TCP 연결 기준으로 기대한 NLB의 비용상 이점도 TLS 연결 기준이 적용되면서 줄어들 수 있다.

따라서 별도의 L7 Proxy를 추가하지 않고 TLS 종료, 경로 분기, Target Group 분리를 하나의 Load Balancer에서 처리할 수 있는 ALB를 선택한다. 

그러나 Audigo는 하나의 `443` 진입점에서 REST API와 WebSocket을 경로로 나누어야 한다. NLB를 선택하면 별도 포트, 별도 도메인 또는 추가 L7 Proxy가 필요해지고, ALB에서 TLS를 종료하는 현재 방식보다 구조가 단순해지지 않는다.

## 3. 최종 선택: ALB + Target Group 분리

ALB는 Public Subnet의 두 AZ에 배치한다. HTTPS `443` Listener에서 ACM 인증서로 TLS를 종료하고, HTTP `80` 요청은 HTTPS로 리다이렉트한다.

| Listener 규칙 | Target Group | 대상 ECS Service | 목적 |
| --- | --- | --- | --- |
| `/api/*` | REST API Target Group | REST API Fargate Service | 로그인, 여행 일정, 사용자·채팅 조회 등 일반 HTTP API |
| `/ws/*` | WebSocket Target Group | WebSocket Fargate Service | 채팅·알림·매칭 상태 Push |
| 기본 규칙 | 고정 404 또는 명시적 안내 | 없음 | 의도하지 않은 경로 차단 |

두 Target Group의 Target Type은 Fargate Task에 맞는 `ip`를 사용한다. Backend Task는 Public IP를 가질 수 있지만, Security Group 인바운드는 `ALB-SG → Backend-SG:8080`만 허용한다. 즉, Public IP는 NAT Gateway 비용을 피하기 위한 아웃바운드 경로일 뿐 사용자가 Task에 직접 접속하는 경로가 아니다.

AI Worker는 외부 HTTP 요청을 직접 받지 않는다. AI 작업은 Backend가 SQS에 적재하고 Worker가 처리하므로, AI Worker를 ALB Target Group에 등록하지 않는다. 자세한 비동기 처리 경계는 [SQS 문제점과 해결 방안](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/%ED%81%90-%EB%AC%B8%EC%A0%9C%EC%A0%90%EA%B3%BC-%ED%95%B4%EA%B2%B0%EB%B0%A9%EC%95%88)에서 다룬다.

## 4. Health Check와 장애 제외

ALB Health Check는 **새 요청을 처리할 수 있는 Task만 Target Group에 유지**하는 기준이다. REST API Target Group은 `8080`, WebSocket Target Group은 `8081`의 `/health`를 확인한다.

Task가 비정상이면 ALB는 해당 Task로의 신규 요청·연결을 중단하고, 남은 정상 Task로 전달한다.

다만 RDS, Redis, 외부 API의 일시 장애는 `/health` 실패 조건에 포함하지 않는다. 의존성 장애까지 모든 Task를 비정상 처리하면 정상 Task도 함께 제외되어 장애가 더 커질 수 있다. 의존성 오류는 애플리케이션 로그와 모니터링으로 확인한다.

Health Check 주기, 임계 횟수, `healthCheckGracePeriodSeconds`는 Spring Boot 기동 시간과 장애 테스트 결과를 기준으로 정한다.

> 배포·Task 복구는 Spring Server 문서에서, 장애 지표와 알림은 모니터링 문서에서 다룬다.

## 5. WebSocket 연결의 확장과 종료

WebSocket은 HTTP Upgrade 이후 하나의 Target과 장시간 연결을 유지한다. 따라서 일반 HTTP 요청처럼 Scale-out 직후 기존 연결이 새 Task로 자동 재분배되지는 않는다.

| 상황 | 반드시 적용할 동작 |
| --- | --- |
| Scale-out | 새 연결을 추가 Task로 받는다. 기존 연결 이동을 기대하지 않고, 연결 수가 한계에 가까워지기 전에 선제 확장한다. |
| Scale-in | 대상 Task를 먼저 등록 해제해 신규 연결 유입을 막고, 종료 유예 시간 동안 기존 연결 정리를 시도한다. |
| 배포·Task 장애 | 연결 종료를 허용하되, 클라이언트가 지수 백오프로 재연결한다. 재연결 후 누락된 채팅·알림·매칭 상태는 REST API로 동기화한다. |

초기 설정은 Target Group 등록 해제 지연 `30초`, 컨테이너 `stopTimeout` 최대 `120초`, Scale-in cooldown `300초`를 출발점으로 삼는다. 이 값은 “연결을 절대 끊지 않는” 보장이 아니라 불필요한 신규 연결과 즉시 종료를 줄이기 위한 값이다. 실제 최대 요청 시간·연결 종료 시간·클라이언트 재연결 동작을 검증한 뒤 조정한다.

WebSocket Service의 Task 수와 연결 복구 전략은 [Spring Server 문제점과 해결 방안](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/%EB%B0%B1%EC%97%94%EB%93%9C-%EB%AC%B8%EC%A0%9C%EC%A0%90%EA%B3%BC-%ED%95%B4%EA%B2%B0%EB%B0%A9%EC%95%88)에서, 연결 수·Target 오류·응답시간 지표는 [모니터링 문제점과 해결 방안](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EB%AC%B8%EC%A0%9C%EC%A0%90%EA%B3%BC-%ED%95%B4%EA%B2%B0%EB%B0%A9%EC%95%88)에서 정의한다.

## 6. 비용과 도입 판단

ALB 비용은 시간당 고정 비용과 LCU 사용량으로 구성된다. LCU는 새 연결 수, 활성 연결 수, 처리 바이트, 규칙 평가 수 중 가장 큰 값으로 산정되므로, WebSocket을 포함하는 서비스는 RPS만으로 월 비용을 확정할 수 없다.

따라서 기존의 “100 RPS에서 월 약 얼마” 같은 단일 추정값은 설계 비교용일 뿐 최종 예산으로 사용하지 않는다. 다음 값을 실제 부하 테스트와 운영 데이터로 확인한 뒤 서울 리전 요금으로 재산정한다.

- REST API의 평균·피크 요청 수와 요청·응답 크기
- 초당 신규 WebSocket 연결 수와 평균 연결 유지 시간
- 최대 활성 WebSocket 연결 수
- Listener 규칙 수와 경로 평가량

V2에서 ALB는 단순 편의 기능이 아니라 다중 Task·다중 AZ 구성의 전제다. Task를 2개 이상 운영하고 배포 중 API 중단을 줄이려는 시점에는 도입해야 하며, 단일 Backend를 유지하고 짧은 중단을 허용하는 V1에서는 도입하지 않아도 된다.

## 7. 검증 기준

- REST API와 WebSocket Target Group이 각각 두 AZ의 정상 Task를 인식한다.
- REST Task 하나를 중단했을 때 신규 API 요청이 남은 Task로 전달된다.
- WebSocket Task 하나를 중단했을 때 새 연결은 정상 Task로 연결되고, 기존 사용자는 자동 재연결 후 상태를 동기화한다.
- 비정상 Health Check Task가 Target Group에서 제외되고, 정상화 후 다시 등록된다.
- Backend Task의 보안 그룹이 ALB Security Group 이외의 `8080` 인바운드를 허용하지 않는다.
- AI Worker가 ALB Target Group이나 외부 보안 그룹 규칙에 포함되지 않는다.

## 관련 문서

- [3-2. Spring Server 문제점과 해결 방안](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/%EB%B0%B1%EC%97%94%EB%93%9C-%EB%AC%B8%EC%A0%9C%EC%A0%90%EA%B3%BC-%ED%95%B4%EA%B2%B0%EB%B0%A9%EC%95%88)
- [3-3. Redis 문제점과 해결 방안](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/%EC%84%B8%EC%85%98-%EC%BA%90%EC%8B%B1-%EB%AC%B8%EC%A0%9C%EC%A0%90%EA%B3%BC-%ED%95%B4%EA%B2%B0%EB%B0%A9%EC%95%88)
- [3-4. MySQL 문제점과 해결 방안](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/RDB-%EB%AC%B8%EC%A0%9C%EC%A0%90%EA%B3%BC-%ED%95%B4%EA%B2%B0%EB%B0%A9%EC%95%88)
- [3-5. SQS 문제점과 해결 방안](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/%ED%81%90-%EB%AC%B8%EC%A0%9C%EC%A0%90%EA%B3%BC-%ED%95%B4%EA%B2%B0%EB%B0%A9%EC%95%88)
- [3-6. 모니터링 문제점과 해결 방안](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EB%AC%B8%EC%A0%9C%EC%A0%90%EA%B3%BC-%ED%95%B4%EA%B2%B0%EB%B0%A9%EC%95%88)
