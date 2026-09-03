
# AI Wiki

# 어디고(Audigo) AI 설계

이 문서는 어디고의 V1·V2·V3 기능 중 AI 담당 범위와 Spring Boot 연동 방식을 정리한 문서다.

| 서비스 버전 | 사용자 기능 | AI 담당 범위 | 현재 상태 |
|---|---|---|---|
| V1 | 여행 일정·음악 추천 | 일정 생성, 음악 한 곡 추천 | 구현·테스트 완료 |
| V2 | 동행자 매칭 | 사전 필터된 후보의 추천 순위 계산 | API 계약 초안 |
| V3 | 체크리스트·여행 영상 | 체크리스트 초안, 영상 생성 | API 계약 초안 |

`/api/ai/v1`의 `v1`은 API 계약 버전이며, 위 표의 V1·V2·V3는 서비스 출시 단계를 뜻한다.

---

# 단계 1. 모델 API 설계

## 왜 AI API를 분리하는가

추천 로직과 외부 데이터 제공자는 서비스 개발 중에도 바뀔 가능성이 높다. AI 기능을 Spring Boot 안에 넣으면 추천 방식을 바꿀 때 일반 서비스 코드도 함께 수정해야 한다.

따라서 React는 Spring Boot만 호출하고, Spring Boot가 필요한 정보만 FastAPI에 전달한다. FastAPI는 추천·생성 결과를 반환하며 서비스 DB를 직접 수정하지 않는다.

```mermaid
flowchart LR
    FE[React] -->|사용자 요청| BE[Spring Boot]
    BE -->|필요한 여행 정보| AI[FastAPI]
    AI --> LOGIC[추천·생성 로직]
    LOGIC --> DATA[장소·교통·음악 데이터]
    AI -->|job_id 또는 결과| BE
    BE --> DB[(Service DB)]
    BE -->|저장된 결과| FE
```

이 구조를 선택한 이유는 다음과 같다.

- 사용자·여행 데이터의 저장 책임을 Spring Boot로 통일할 수 있다.
- 모델이나 데이터 제공자가 바뀌어도 API 계약을 유지할 수 있다.
- 오래 걸리는 생성 작업을 일반 서비스 요청과 분리할 수 있다.

## 역할 구분

| 담당 | 역할 |
|---|---|
| React | 사용자 입력과 결과 화면 |
| Spring Boot | 사용자·여행 저장, 매칭 정책, 채팅, 알림, AI 결과 저장 |
| FastAPI | 일정·음악·동행자 추천, 체크리스트·영상 생성 |

동행자 매칭 동의·차단·확정과 채팅은 AI 기능이 아니므로 Spring Boot가 처리한다.

## API 목록

| 서비스 버전 | Method | Endpoint | 기능 | 방식 | 상태 |
|---|---|---|---|---|---|
| V1 | `POST` | `/api/ai/v1/itinerary-jobs` | 여행 일정 생성 접수 | 비동기 | 구현 |
| 공통 | `GET` | `/api/ai/v1/jobs/{job_id}` | 작업 상태·결과 조회 | 동기 | 구현 |
| V1 | `POST` | `/api/ai/v1/music-recommendations` | 여행 음악 한 곡 추천 | 동기 | 구현 |
| V2 | `POST` | `/api/ai/v1/traveler-match-jobs` | 동행자 후보 추천 접수 | 비동기 | 초안 |
| V3 | `POST` | `/api/ai/v1/checklists` | 여행 체크리스트 생성 | 동기 | 초안 |
| V3 | `POST` | `/api/ai/v1/video-jobs` | 여행 영상 생성 접수 | 비동기 | 초안 |

세부 필드와 오류 코드는 팀 REST API 명세서의 `AUDIGO AI 인공지능` 탭을 기준으로 관리한다.

## V1 여행 일정 요청

일정 생성은 중복 클릭이나 네트워크 재시도로 같은 작업이 여러 번 생성되는 것을 막기 위해 `Idempotency-Key`를 사용한다.

```json
{
  "trip": {
    "title": "부산 바다 여행",
    "destination": {
      "provider_place_id": "city_busan",
      "name": "부산"
    },
    "start_date": "2026-10-10",
    "end_date": "2026-10-11",
    "daily_start_time": "10:00:00",
    "daily_end_time": "20:00:00",
    "travelers": 2,
    "companion_type": "FRIENDS"
  },
  "preferences": {
    "themes": ["자연", "미식", "SNS"],
    "pace": "BALANCED",
    "transport_modes": ["PUBLIC_TRANSIT"],
    "budget_min_krw": 300000,
    "budget_max_krw": 800000,
    "distance_preference": 0.35,
    "cuisine_types": ["한식"],
    "additional_prompt": "바다를 우선해 주세요."
  },
  "constraints": {
    "must_visit_place_ids": ["place_haeundae"],
    "excluded_place_ids": []
  }
}
```

접수 응답은 다음과 같다.

```json
{
  "job_id": "job_route_ab12cd34",
  "job_type": "ITINERARY_GENERATION",
  "status": "QUEUED",
  "status_url": "/api/ai/v1/jobs/job_route_ab12cd34"
}
```

Spring Boot는 `status_url`로 작업 상태를 조회한다. 성공 결과의 `days[].date`, `stops[].order`, 장소 정보, `arrival_at`, `departure_at`을 DB 저장 형식으로 변환한다.

## V1 음악 추천 요청

음악 추천은 여행지·계절·분위기와 선호 장르를 받아 한 곡을 반환한다.

```json
{
  "trip_context": {
    "destination": "부산",
    "season": "AUTUMN",
    "mood_tags": ["청량한", "드라이브"]
  },
  "music_preferences": {
    "genres": ["INDIE", "POP"],
    "excluded_track_ids": []
  }
}
```

## V2·V3 주요 필드

| 기능 | 주요 입력 | 주요 출력 |
|---|---|---|
| 동행자 추천 | `matching_request_id`, `travel_plan_id`, 요청자 조건, 후보 목록 | `job_id`, 추천 후보와 이유 |
| 체크리스트 | `travel_plan_id`, 목적지·기간·인원·테마 | `title`, `content`, `is_completed`, `is_checked`, `sort_order` |
| 여행 영상 | `travel_plan_id`, `title`, `media_urls`, 스타일·음악·길이 | `job_id`, 완료 후 영상·썸네일 URL |

FastAPI는 서비스 DB를 직접 조회하지 않는다. V2에서는 Spring Boot가 매칭 동의 여부와 차단 사용자를 먼저 확인한 뒤 추천 가능한 후보만 전달한다.

## API와 ERD 연결

| API 데이터 | ERD 저장 위치 | 처리 방식 |
|---|---|---|
| `job_id` | `ai_generation_jobs.external_job_id` | FastAPI의 문자열 작업 ID 저장 |
| 작업 상태·오류 | `status`, `error_code`, `error_message` | 조회 결과 갱신 |
| 결과 버전 | `model_version`, `pipeline_version` | 결과 추적용으로 저장 |
| 여행과 작업 연결 | `ai_generation_jobs.travel_plan_id` | Spring Boot가 내부에서 연결 |
| 일정 날짜·장소·시간 | `itinerary_days`, `itinerary_items`, `places` | API 결과를 테이블별로 나눠 저장 |
| 장소 정보 | `provider_place_id`, `name`, `latitude`, `longitude` | 추천 결과와 지도 표시 정보 저장 |
| 체크리스트 | `checklists`, `checklist_items` | 제목과 항목, `sort_order` 저장 |
| 동행자 추천 요청 | `matching_requests.travel_plan_id` | 어떤 여행의 매칭인지 연결 |
| 영상 결과 | `travel_videos` | `title`, `video_url`, `thumbnail_url`, `status` 저장 |

여행 속도 값은 API와 ERD 모두 `RELAXED`, `BALANCED`, `DENSE`를 사용한다. `distance_preference`는 `0~1`의 소수를 저장한다.

현재 추가 결정이 필요한 부분은 다음 세 가지다.

- API는 `transport_modes`를 최대 3개까지 받지만 현재 ERD는 대표 이동수단 1개만 저장한다.
- 음악 추천 결과를 서비스 DB에 보관할지는 아직 정하지 않았다.
- 영상 제작에 사용한 원본 미디어의 별도 저장 테이블은 아직 정하지 않았다.

## 오류 처리

| 상황 | 응답 | 처리 |
|---|---|---|
| 잘못된 입력 | `400 INVALID_REQUEST` | 입력값 수정 안내 |
| 같은 멱등 키에 다른 본문 사용 | `409 IDEMPOTENCY_CONFLICT` | 새 키로 다시 요청 |
| 지원하지 않는 여행지·장소 | `422` | 지원 범위 안내 |
| 없는 작업 조회 | `404 JOB_NOT_FOUND` | 저장된 작업 ID 확인 |
| 생성 실패 | `FAILED` | 실패 사유 저장 후 재시도 제공 |

## 현재 구현과 테스트

V1은 외부 모델 도입 전 연동 흐름을 확인하기 위한 고정 장소·음악 카탈로그 기반의 규칙·점수 방식이다.

- 일정 생성 `202 → SUCCEEDED`
- 부산 1박 2일 기준 2일·6개 장소와 좌표 반환
- 동일한 `Idempotency-Key` 요청에 같은 `job_id` 반환
- 날짜·예산·미지원 여행지·없는 작업 ID 오류 처리
- 음악 추천 정상 응답
- 자동 테스트 12건 통과

## 모델 선택 기준

외부 소형 LLM을 도입할 경우 후보 모델을 같은 테스트셋으로 비교한다.

- 한국어 추천 품질
- JSON 스키마 준수율
- p95 응답시간
- 요청당 비용

Gemini Flash 계열 등은 후보일 뿐 아직 최종 선택하지 않았다. 로컬 모델은 GPU 비용과 운영 부담 때문에 현재 단계에서는 보류한다.

---

# 단계 2. 모델 추론 성능 최적화

## 왜 필요한가

여행 일정 생성 시간에는 장소 검색, 이동시간 확인, 경로 계산과 결과 검증이 모두 포함된다. 따라서 큰 모델을 먼저 도입하기보다 후보 수와 외부 호출을 줄이는 것이 우선이다.

현재 목표는 실측 결과가 아니라 이후 성능을 판단하기 위한 초기 기준이다.

| 기능 | 초기 목표 | 함께 확인할 품질 |
|---|---:|---|
| V1 일정 생성 | 작업 완료 p95 15초 이하 | 필수 장소 누락 없음 |
| V1 음악 추천 | API p95 2초 이하 | 응답 스키마 준수 |
| V2 동행자 추천 | 작업 완료 p95 5초 이하 | 비동의·차단 후보 노출 0건 |
| V3 체크리스트 | API p95 3초 이하 | 중복·무관 항목 비율 |
| V3 30초 영상 | 작업 완료 p95 90초 이하 | 렌더링 성공률 |

전체 시간은 `큐 대기 + 후보 검색 + 외부 조회 + 경로 계산 + 결과 생성 + 검증`으로 나눠 측정한다. 같은 입력과 같은 모델·파이프라인 버전을 사용해 p50·p95, 실패율, 외부 호출 수와 스키마 통과율을 비교한다.

개선 순서는 다음과 같다.

1. 지역·취향·운영 조건으로 장소 후보 축소
2. 독립적인 외부 조회 병렬 처리
3. 반복되는 장소·이동 정보 캐시
4. 구조화 출력과 추천 이유 길이 제한
5. Spring Boot에서 매칭 후보 사전 필터
6. 영상 작업량이 커지면 별도 Worker 분리

---

# 단계 3. 서비스 아키텍처 모듈화

## 왜 나누는가

여행 저장·매칭·채팅과 AI 추천·생성은 변경 이유와 장애 특성이 다르다. 두 영역을 분리하면 AI 기능에 문제가 생겨도 로그인, 여행 조회와 채팅은 계속 제공할 수 있다.

초기부터 기능마다 서버를 만들면 운영 복잡도가 커지므로 현재는 FastAPI 하나를 유지한다. 처리시간과 자원 사용량이 큰 영상 작업은 사용량이 증가할 때 Queue와 Worker로 분리한다.

## 동기·비동기 기준

| 기능 | 방식 | 이유 |
|---|---|---|
| 여행 일정 | 비동기 | 외부 조회와 경로 계산 시간이 일정하지 않음 |
| 음악 추천 | 동기 | 한 곡을 고르는 짧은 처리 |
| 동행자 추천 | 비동기 | 후보 수에 따라 처리시간이 달라짐 |
| 체크리스트 | 동기 | 짧은 구조화 목록 반환 |
| 여행 영상 | 비동기 | 렌더링 시간이 길고 자원 사용량이 큼 |

현재 참조 구현은 FastAPI `BackgroundTasks`와 메모리 작업 저장소를 사용한다. 여러 인스턴스를 사용하거나 작업량이 증가하면 외부 Queue, Worker와 영속 작업 저장소로 교체한다.

## 데이터와 장애 처리

- 사용자·여행 원본과 AI 결과는 Spring Boot가 저장한다.
- FastAPI에는 추천에 필요한 여행 조건과 후보 정보만 전달한다.
- 비밀번호, 연락처와 전체 채팅 내용은 AI 요청에 포함하지 않는다.
- Spring Boot는 연결 실패를 제한적으로 재시도하고 최종 실패 상태를 저장한다.
- 긴 작업은 `job_id`로 상태를 관리해 요청 타임아웃을 피한다.
- 영상 작업이 증가하면 별도 Worker로 분리해 일정·음악 추천 성능을 보호한다.

## 최종 결정

V1에서는 Spring Boot와 FastAPI 사이의 API 계약과 데이터 경계를 먼저 고정한다. V2·V3는 같은 구조로 확장하되 실제 사용자 데이터, 비용과 성능을 확인한 뒤 모델과 Worker 구성을 결정한다.
