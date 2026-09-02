### 1. 초기 서비스 규모 정의

먼저 우리가 가정하는 서비스의 초기 상황을 정의합니다.

예시:

- 예상 사용자 수
- 예상 Peak Traffic
- 서버 구성요소
- 배포 빈도
- 장애 허용 수준
- 예상 인프라 비용

정확한 숫자를 알 수 없다면 **가정한 수치라는 것을 명확하게 표시**해주세요.

---

### 2. Docker 컨테이너 구성 설계

우리 서비스에서 어떤 구성요소를 컨테이너화할지 결정합니다.

예시:

- Frontend
- Backend
- AI Server
- Nginx
- Redis
- Database
- Batch / Worker

모든 구성요소를 Docker에 넣을 필요는 없습니다.

특히 Database와 같은 Stateful 시스템은

- EC2 내부 컨테이너
- 별도 EC2
- RDS 등의 Managed Service

중 무엇을 사용할지 검토하고 선택 이유를 설명하세요.

---

### 3. Docker Compose 기반 배포 구조 설계

다음을 포함하여 실제 배포 가능한 수준으로 구조를 설계합니다.

- EC2 구성
- Docker Network
- Container 간 통신
- 외부 진입 경로
- Port
- Volume
- Environment Variable
- Secret 관리
- Container Restart 정책
- Image Registry
- Image Tag 정책

---

### 4. 현재 구조의 한계 정의

다음 단계로 넘어가기 전에 현재 구조에서 어떤 문제가 발생할 수 있는지 작성합니다.

예:

> 현재 Peak 50 RPS에서는 단일 EC2로 운영 가능하지만, 트래픽이 증가하여 애플리케이션 컨테이너를 여러 서버에 분산해야 할 경우 Docker Compose만으로는 배치와 장애 복구를 자동화하기 어렵다.
> 

이 부분이 이후 아키텍처 변경의 근거가 됩니다.

---

## 제출 항목

- 초기 서비스 요구사항 정의
- EC2 + Docker Compose 아키텍처 다이어그램
- 컨테이너 구성 명세
- Docker Compose 운영 전략
- 이미지 빌드 / 저장 / Tag 전략
- Secret / 환경변수 관리 전략
- 현재 구조의 장점과 한계

실제 `Dockerfile`, `docker-compose.yml` 전체 코드를 작성할 필요는 없지만, 핵심 설정이 있다면 일부를 예시로 작성해도 좋습니다.