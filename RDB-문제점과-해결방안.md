# 3-4. MySQL 문제점과 해결 방안

> V1의 컨테이너 기반 단일 MySQL을 관리형 RDS Multi-AZ로 전환해 데이터 접근 중단과 복구 불확실성을 줄이고, Backend 확장으로 인한 DB 병목을 제어한다.

## 0. 요약

V1은 Data EC2에서 MySQL ECS Task 한 개를 실행한다. MySQL Task·EC2 Host·EBS·AZ 중 하나에 장애가 생기면 사용자, 여행 일정, AI 결과 등 영속 데이터에 접근할 수 없다. Redis와 같은 Host에 있어 자원 경쟁과 장애 범위도 공유한다. 일 단위 덤프만으로는 재생성할 수 없는 채팅 데이터의 유실을 충분히 줄이기 어렵고, 복구 절차가 실제로 작동하는지 별도 검증도 필요하다.

V2는 **RDS for MySQL 8.4 Multi-AZ DB Instance**를 선택한다. 읽기 복제본은 도입하지 않는다. RDS Multi-AZ는 장애 복구용 standby이며 읽기 확장용이 아니고, Read Replica는 정상 운영 시 읽기 트래픽 분산을 위한 별도 대안이다. V2 초기에는 Redis 캐시와 쿼리·인덱스 개선을 우선하고, 읽기 병목이 실제로 확인될 때만 Read Replica를 검토한다.

| 항목 | V1 | V2 최종 결정 |
| --- | --- | --- |
| DB 실행 | Data EC2의 MySQL ECS Task 1개 | RDS for MySQL 8.4 |
| 가용성 | Task·Host·AZ 단일 장애점 | Multi-AZ DB Instance, standby 자동 Failover |
| 인스턴스 | Host 자원과 Redis를 공유 | `db.t4g.small` |
| 스토리지 | Host/EBS 운영·확장 관리 | gp3 30 GB |
| 백업 | 일 단위 덤프 중심 | 자동 백업 7일 + Point-in-Time Recovery |
| 네트워크 | V1 Public 중심 | Private Subnet, 두 AZ DB Subnet Group |
| 읽기 확장 | 없음 | Read Replica 미도입, 필요 시 재검토 |

## 1. V1 현재 구성과 사용자 영향

V1에서 MySQL은 Data EC2의 단일 ECS Task로 실행되고 Redis와 같은 Host를 사용한다. 각 컨테이너는 별도 Health Check와 로그를 갖지만, EC2·디스크·AZ 장애는 함께 받는다.

| 상황 | V1 영향 | 사용자·운영 영향 |
| --- | --- | --- |
| MySQL Task 종료 | DB 연결 전체 실패 | 로그인 보조 정보 외의 핵심 조회·저장 API 실패 |
| Data EC2·EBS 장애 | MySQL과 Redis 동시 영향 가능 | API 장애와 캐시·세션 장애가 동시에 확대 |
| 단일 AZ 장애 | DB 전체 중단 | 모든 Backend Task가 DB 대기·오류 상태로 전환 |
| 배포·Task 교체 | 데이터 볼륨·초기화·Health Check 관리 필요 | 복구 시간 예측이 어려움 |
| 덤프 기반 복구 | 마지막 백업 이후 데이터 유실 가능 | 채팅처럼 재생성 불가능한 데이터의 RPO가 큼 |

V1은 빠른 구축과 낮은 비용을 위해 컨테이너 MySQL을 선택한 MVP 구조다. V2에서는 Backend·ALB에만 고가용성을 적용해도 DB가 단일 장애점이면, 사용자 입장에서는 여전히 전체 서비스 중단이 된다.

### V2 가용성 목표와 전환 기준

V2는 실제 사용자 증가가 확인된 단계이므로, V1의 비용·빠른 구축 중심 기준에서 **사용자 이탈을 막는 안정적 운영** 중심으로 우선순위를 전환한다.

Backend만 다중화하더라도 DB가 단일 장애점이면 사용자 입장에서는 일정 조회·저장, 매칭, 채팅을 포함한 서비스 전체가 중단된다. 또한 데이터 계층의 장애 복구 시간과 데이터 유실 가능성은 사용자 신뢰와 직접 연결된다.

따라서 V2의 서비스 가용성 목표를 99.9%로 설정하고, DB는 두 AZ에 Primary와 Standby를 두는 RDS Multi-AZ DB Instance로 구성한다. 이를 통해 단일 DB 인스턴스·Host·AZ 장애 시 자동 Failover가 가능하도록 한다.

## 2. V2에서 커지는 DB 부하

V2의 Backend는 다중 Task로 확장되고, 매칭·채팅 쓰기가 추가된다. Redis와 Browser Cache는 일부 읽기를 줄이지만, 다음 부하는 RDS로 남는다.

- 사용자·여행 일정·매칭·채팅 메시지의 생성·수정·조회
- AI Worker 결과를 Backend가 검증한 뒤 저장하는 쓰기 작업
- 다중 Spring Task가 만드는 Connection Pool
- 채팅 목록·미수신 메시지·상태 동기화의 반복 조회
- 인덱스가 부족한 조건 검색, 대량 정렬, 오래 열린 Transaction의 Lock 경합

단순히 RDS 인스턴스 사양만 높이면 느린 쿼리와 과도한 Connection Pool은 그대로 남는다. 특히 Task 수를 늘린 뒤 DB가 느려지면 Spring Thread가 DB 응답을 기다리고, 이 지연이 다시 API 응답시간 증가로 나타난다.

## 3. 운영 방식 대안 비교

| 대안 | 장애 복구 | 운영 부담 | 읽기 확장 | 주요 한계 | V2 판단 |
| --- | --- | --- | --- | --- | --- |
| EC2/ECS MySQL 유지 | 직접 복제·Failover·백업 구성 필요 | 가장 높음 | 직접 구축 | Host·디스크·binlog·복구 훈련을 모두 운영 | 제외 |
| RDS Single-AZ | 자동 백업·관리형 운영 | 낮음 | Read Replica 별도 | DB 인스턴스·AZ 장애 시 서비스 중단 | 제외 |
| RDS Multi-AZ DB Instance | standby 자동 Failover | 낮음 | standby 읽기 불가 | 쿼리·Connection 병목은 해결하지 않음 | 최종 선택 |
| RDS + Read Replica | Primary 장애 대응과 별개 | 중간 | 읽기 분산 가능 | 복제 지연, 쓰기·Lock 병목은 남음 | 현재 미도입 |
| Aurora | 높은 가용성과 확장 옵션 | 중간 | 가능 | V2 예산 대비 최소 단위·비용이 큼 | 제외 |

RDS Multi-AZ와 Read Replica의 역할을 혼동하지 않는다.

| 구성 | 해결하는 문제 | 해결하지 못하는 문제 |
| --- | --- | --- |
| Multi-AZ DB Instance | Primary 인스턴스·AZ 장애 시 자동 Failover, 백업·운영 부담 감소 | 읽기 트래픽 분산, 느린 쿼리, 과도한 Connection, 잘못된 데이터 변경 |
| Read Replica | 읽기 부하 분산, 분석·조회 워크로드 분리 | Primary 쓰기 병목, 즉시 일관성이 필요한 읽기, 장애 시 자동 Primary 전환 |

## 4. 최종 선택: RDS for MySQL 8.4 Multi-AZ

| 항목 | 최종 값 | 선택 근거 |
| --- | --- | --- |
| 엔진 | MySQL 8.4 | RDS LTS 지원과 기존 MySQL 호환성 |
| 배포 | Multi-AZ DB Instance | standby를 다른 AZ에 두고 장애 시 자동 Failover |
| 인스턴스 | `db.t4g.small` | Redis가 DB Host에서 분리되어 V1의 medium 근거가 사라짐. 초기 부하는 부하 테스트로 검증 |
| 스토리지 | gp3 30 GB | 축소가 어렵고, 채팅 데이터 증가를 고려하되 과도하게 선할당하지 않음 |
| 자동 백업 | 7일 보관 | PITR과 사고 발견 기간 확보 |
| 백업 창 | 새벽 | Multi-AZ 백업은 standby에서 수행해 Primary 영향 완화 |
| 네트워크 | Private Subnet, 두 AZ DB Subnet Group | Multi-AZ 전제 및 인터넷 직접 노출 차단 |
| 암호화 | 활성화 | 채팅·사용자 데이터와 스냅샷 보호 |
| Read Replica | 미도입 | 초기 읽기 규모는 Redis·쿼리 개선으로 처리, 실제 병목 확인 후 검토 |

RDS Endpoint만 Application에 주입하고, Primary·standby의 개별 IP를 사용하지 않는다. Failover 중 짧은 연결 실패와 재연결이 발생할 수 있으므로 Application은 HikariCP의 Connection Timeout과 제한된 재시도 정책을 갖는다. 그러나 모든 DB 오류를 무한 재시도하지 않으며, Failover가 끝나지 않았는데 Task를 계속 늘려 Connection을 폭증시키지 않는다.

DB는 Public Internet에서 직접 접근할 수 없다. DB Security Group은 REST API, WebSocket, Migration Task 등 필요한 Application Security Group만 `3306`으로 허용한다. RDS는 NAT Gateway가 없어도 외부 API 호출이 필요하지 않으며, 관리·점검 접근은 SSM 포트 포워딩 등 통제된 절차로 수행한다.

## 5. Connection Pool과 Backend Auto Scaling

Backend Auto Scaling은 DB 연결 예산 안에서만 동작해야 한다. REST·WebSocket Service가 같은 RDS를 공유하므로 Service별 Task 최대치와 HikariCP Pool을 함께 계산한다.

```text
전체 DB 연결 예산
= REST API 최대 Task 수 × REST Task당 maximumPoolSize
+ WebSocket 최대 Task 수 × WebSocket Task당 maximumPoolSize
+ Flyway Migration Task의 일시 연결
+ 운영·점검·예외 작업 여유

전체 DB 연결 예산 < RDS가 안정적으로 처리 가능한 Connection 수
```

예시로 REST 최대 5 Task, WebSocket 최대 4 Task, Task당 Pool 15를 설정하면 Application Pool만 최대 135개 Connection이 된다. 이 수치는 RDS 설정값이 아니라 **검증해야 하는 상한 계산 예시**다. 다음을 부하 테스트로 측정한 뒤 Pool과 최대 Task 수를 확정한다.

- RDS 최대 Connection 수와 실제 메모리 사용량
- Peak 동시 요청에서 Connection 사용률과 대기 시간
- Slow Query·Lock 발생 여부
- AI 결과 저장과 Flyway Migration이 겹칠 때의 영향
- RDS Failover 뒤 Connection 재확립 시간

Connection Pool을 크게 잡아도 DB 처리량이 늘지는 않는다. Pool 대기·느린 쿼리가 확인되면 먼저 SQL과 인덱스를 고친다.

| 현상 | 우선 대응 | 사양·구조 변경 전 확인 |
| --- | --- | --- |
| p95 조회 지연 증가 | Execution Plan, 복합 인덱스, N+1 조회 | Cache miss·외부 API 대기와 구분 |
| DB CPU 증가 | Slow Query·Full Scan·정렬 | 같은 시간의 QPS·Lock·IOPS |
| Connection 80% 근접 | HikariCP Pool·Task 최대치 축소 | Connection Leak·긴 Transaction |
| Lock 대기 증가 | Transaction 범위 축소, 인덱스 보강 | 채팅·매칭 쓰기 경합 패턴 |
| 스토리지 80% 사용 | 데이터 보관·정리 정책, 확장 계획 | Snapshot·자동 백업 공간과 분리 확인 |

채팅 기능은 메시지 쓰기와 Room별 최신 메시지 조회를 늘린다. 메시지 목록은 Room/시간 순서에 맞는 인덱스, 페이지네이션, 짧은 Transaction을 기본으로 설계한다. 인덱스 없이 인스턴스만 키우면 쓰기 비용·Lock·스토리지 증가를 근본적으로 해결하지 못한다.

## 6. 백업·복구와 데이터 Migration

V2의 자동 백업과 PITR은 “백업이 있다”는 선언으로 끝나지 않는다. 마지막 복구 가능 시점, 복구 후 데이터 검증, Endpoint 전환 시간을 실제로 연습해야 RTO·RPO를 판단할 수 있다.

| 상황 | 기본 대응 | 주의 사항 |
| --- | --- | --- |
| DB 인스턴스·AZ 장애 | RDS Multi-AZ 자동 Failover | 연결 재시도·사용자 오류 범위를 확인 |
| 실수로 삭제·손상 | PITR 또는 Snapshot 복구 검토 | 복구 시점 이후의 정상 데이터도 되돌아갈 수 있음 |
| Schema Migration 실패 | Application 배포 중단, 호환 가능한 Schema 유지 | 즉시 DB 역방향 변경을 기본 Rollback으로 사용하지 않음 |
| 대량 데이터 오변환 | 쓰기 기능 제한 후 보정 Migration·Batch | Staging에서 보정 절차 검증 |

V1에서 RDS로 전환하기 전에는 데이터 용량, 문자셋·Collation, MySQL 8.4 SQL 호환성, 사용자·권한, Parameter Group, Connection 수, 백업 복원 시간을 검증한다. 전환은 사전 복제 또는 Dump/Restore 리허설 후 짧은 점검 창에 쓰기를 멈추고 Endpoint를 바꾸는 방식으로 진행한다. 마이그레이션 전용 Flyway Task와 `Expand → Migrate → Contract` 원칙은 [Spring Server 문제점과 해결 방안](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/%EB%B0%B1%EC%97%94%EB%93%9C-%EB%AC%B8%EC%A0%9C%EC%A0%90%EA%B3%BC-%ED%95%B4%EA%B2%B0%EB%B0%A9%EC%95%88)에서 다룬다.

## 7. Read Replica 도입 판단

V2 초기에는 Read Replica를 두지 않는다. Redis가 캐시 가능한 읽기를 흡수하고, 초기 읽기 QPS와 쓰기 QPS가 단일 Primary의 측정 가능한 한계를 넘었다는 근거가 아직 없기 때문이다.

다음 조건이 부하 테스트·운영 데이터에서 반복되면 Read Replica를 검토한다.

- 인덱스·쿼리·Cache 정책 개선 후에도 읽기 지연과 Primary CPU가 지속적으로 높음
- 읽기 트래픽을 Eventual Consistency로 처리해도 되는 API가 명확히 분리됨
- Replica Lag가 사용자 기능에 허용되는 범위임
- Primary 쓰기·Lock 병목과 읽기 병목을 구분해 측정함

일정 생성 완료 직후 조회, 채팅 읽음 상태처럼 최신 쓰기를 즉시 봐야 하는 API는 계속 Primary를 사용해야 할 수 있다. Read Replica는 Multi-AZ 대체가 아니며, 복제 지연을 포함한 일관성 비용이 있다.

## 8. 검증 기준

- RDS DB Subnet Group이 두 AZ의 Private Subnet을 사용하고 Public 접근이 비활성화되어 있다.
- Primary 장애 테스트에서 Application이 RDS Endpoint로 재연결되고, 데이터 쓰기·조회가 복구된다.
- PITR 또는 Snapshot 복구 리허설으로 복구 시간과 데이터 검증 절차를 기록한다.
- RDS Connection 예산이 REST·WebSocket 최대 Task·Migration·운영 여유를 포함한다.
- Slow Query·Lock·Connection·Storage 지표가 DB 사양 변경 전에 먼저 확인된다.
- Read Replica를 사용하지 않는 이유와 재검토 조건이 운영 문서에 남아 있다.

## 관련 문서

- [3-2. Spring Server 문제점과 해결 방안](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/%EB%B0%B1%EC%97%94%EB%93%9C-%EB%AC%B8%EC%A0%9C%EC%A0%90%EA%B3%BC-%ED%95%B4%EA%B2%B0%EB%B0%A9%EC%95%88)
- [3-3. Redis 문제점과 해결 방안](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/%EC%84%B8%EC%85%98-%EC%BA%90%EC%8B%B1-%EB%AC%B8%EC%A0%9C%EC%A0%90%EA%B3%BC-%ED%95%B4%EA%B2%B0%EB%B0%A9%EC%95%88)
- [3-5. SQS 문제점과 해결 방안](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/%ED%81%90-%EB%AC%B8%EC%A0%9C%EC%A0%90%EA%B3%BC-%ED%95%B4%EA%B2%B0%EB%B0%A9%EC%95%88)
- [3-6. 모니터링 문제점과 해결 방안](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EB%AC%B8%EC%A0%9C%EC%A0%90%EA%B3%BC-%ED%95%B4%EA%B2%B0%EB%B0%A9%EC%95%88)
