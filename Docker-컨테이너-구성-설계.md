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

# 2. Docker 컨테이너 구성 설계
## 2-1. 아키텍처 다이어그램
## 2-2. 컨테이너 구성 명세
## 2-3. 이미지 빌드 전략
- 빌드, 저장, Tag
## 2-4. 환경변수 관리 전략