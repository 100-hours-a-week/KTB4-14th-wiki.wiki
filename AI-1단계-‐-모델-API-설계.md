<kbd> 상위 항목 [[🤖 AI 위키|🤖 AI Wiki]]</kbd>

## 왜 AI API를 분리하는가

추천 로직과 외부 데이터 제공자는 서비스 개발 중에도 바뀔 가능성이 높다.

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

---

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

---

# V1

V1은 여행 일정 생성과 여행 음악 추천 기능으로 구성한다.

현재 구현 및 테스트가 완료된 범위다.

## V1 주요 필드

| 기능 | 구분 | 주요 필드 |
|---|---|---|
| 여행 일정 생성 | Header 필수 | `Idempotency-Key` |
| 여행 일정 생성 | Body 필수 | `trip`, `preferences` |
| 여행 일정 생성 | Body 선택 | `constraints` |
| 작업 조회 | Path 필수 | `job_id` |
| 여행 일정 결과 | 출력 | `job_id`, `job_type`, `status`, `progress`, `result.days`, `error`, `model_version`, `pipeline_version`, `completed_at` |
| 음악 추천 | Body 필수 | `trip_context`, `music_preferences.genres` |
| 음악 추천 | Body 선택 | `excluded_track_ids` |
| 음악 추천 결과 | 출력 | `track`, `reason`, `model_version` |

---

## V1 여행 일정 생성

### Endpoint

```http
POST /api/ai/v1/itinerary-jobs
```

여행 일정 생성은 장소 조회와 일정 구성에 시간이 걸릴 수 있기 때문에 비동기로 처리한다.

사용자의 중복 클릭이나 네트워크 재시도로 같은 일정 생성 작업이 여러 번 만들어지는 것을 막기 위해 `Idempotency-Key`를 사용한다.

### Header

```text
Idempotency-Key: String(8~128)
```

### Request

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
    "themes": [
      "자연",
      "미식",
      "SNS"
    ],
    "pace": "BALANCED",
    "transport_modes": [
      "PUBLIC_TRANSIT"
    ],
    "budget_min_krw": 300000,
    "budget_max_krw": 800000,
    "distance_preference": 0.35,
    "cuisine_types": [
      "한식"
    ]
  },
  "constraints": {
    "must_visit_place_ids": [
      "place_haeundae"
    ],
    "excluded_place_ids": []
  }
}
```

### 필수·선택값

| 구분 | 필드 |
|---|---|
| Header 필수 | `Idempotency-Key` |
| Body 필수 | `trip` |
| Body 필수 | `preferences` |
| Body 선택 | `constraints` |

Spring Boot가 저장한 `travel_plan_id`와 FastAPI가 반환하는 `job_id`를 연결하여 관리한다.

### Response `202`

```json
{
  "job_id": "job_route_ab12cd34",
  "job_type": "ITINERARY_GENERATION",
  "status": "QUEUED",
  "status_url": "/api/ai/v1/jobs/job_route_ab12cd34"
}
```

FastAPI는 일정 생성 요청을 접수한 뒤 최종 일정 대신 `job_id`를 먼저 반환한다.

Spring Boot는 반환된 `status_url`을 이용하여 이후 작업 상태와 결과를 조회한다.

### Response `400`

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "입력값을 확인해 주세요.",
    "retryable": false,
    "details": []
  },
  "request_id": "req_20260902_001"
}
```

### Response `409`

```json
{
  "error": {
    "code": "IDEMPOTENCY_CONFLICT",
    "message": "같은 키에 다른 요청을 사용할 수 없습니다.",
    "retryable": false,
    "details": []
  },
  "request_id": "req_20260902_001"
}
```

### Response `422`

```json
{
  "error": {
    "code": "DESTINATION_NOT_SUPPORTED",
    "message": "현재 지원하지 않는 여행지입니다.",
    "retryable": false,
    "details": []
  },
  "request_id": "req_20260902_001"
}
```

---

## 공통 AI 작업 상태·결과 조회

### Endpoint

```http
GET /api/ai/v1/jobs/{job_id}
```

V1 여행 일정, V2 동행자 매칭, V3 여행 영상과 같이 비동기로 생성되는 작업에서 공통으로 사용한다.

Request Body는 사용하지 않는다.

### 필수값

| 구분 | 필드 |
|---|---|
| Path 필수 | `job_id` |

`job_id`는 `ai_generation_jobs.external_job_id`에 저장한다.

작업 상태, 오류 정보와 모델 버전도 같은 작업 행에서 관리한다.

### Response `200`

```json
{
  "job_id": "job_route_ab12cd34",
  "job_type": "ITINERARY_GENERATION",
  "status": "SUCCEEDED",
  "progress": 100,
  "result": {
    "days": [
      {
        "date": "2026-10-10",
        "stops": [
          {
            "order": 1,
            "provider": "PLACE_PROVIDER",
            "provider_place_id": "place_haeundae",
            "name": "해운대 해수욕장",
            "latitude": 35.1587,
            "longitude": 129.1604,
            "arrival_at": "10:00:00",
            "departure_at": "11:30:00",
            "recommended_stay_minutes": 90,
            "reason": "선호 키워드 반영"
          }
        ],
        "route_segments": []
      }
    ]
  },
  "error": null,
  "model_version": "audigo-content-route-baseline-1.0.0",
  "pipeline_version": "audigo-itinerary-pipeline-1.0.0",
  "completed_at": "2026-09-02T05:00:01Z"
}
```

Spring Boot는 성공 결과의 다음 정보를 서비스 DB 저장 형식으로 변환한다.

- `days[].date`
- `stops[].order`
- `provider`
- `provider_place_id`
- `name`
- `latitude`
- `longitude`
- `arrival_at`
- `departure_at`
- `recommended_stay_minutes`
- `reason`
- `route_segments`

FastAPI는 결과만 반환하고 실제 서비스 DB 저장은 Spring Boot가 담당한다.

### Response `404`

```json
{
  "error": {
    "code": "JOB_NOT_FOUND",
    "message": "작업을 찾을 수 없습니다.",
    "retryable": false,
    "details": []
  },
  "request_id": "req_20260902_001"
}
```

---

## V1 여행 음악 추천

### Endpoint

```http
POST /api/ai/v1/music-recommendations
```

음악 추천은 여행지·계절·분위기와 사용자가 선택한 장르를 받아 한 곡을 반환한다.

일정 생성보다 처리시간이 짧기 때문에 Job을 별도로 만들지 않고 동기 방식으로 처리한다.

### Request

```json
{
  "trip_context": {
    "destination": "부산",
    "season": "AUTUMN",
    "mood_tags": [
      "청량한",
      "드라이브"
    ]
  },
  "music_preferences": {
    "genres": [
      "INDIE",
      "POP"
    ],
    "excluded_track_ids": []
  }
}
```

### 필수·선택값

| 구분 | 필드 |
|---|---|
| Body 필수 | `trip_context` |
| Body 필수 | `music_preferences.genres` |
| Body 선택 | `excluded_track_ids` |

현재 ERD에는 음악 추천 결과를 저장하는 테이블이 없기 때문에 저장 여부는 팀에서 추가로 결정한다.

### Response `200`

```json
{
  "track": {
    "provider": "AUDIGO_BASELINE_CATALOG",
    "provider_track_id": "demo_track_001",
    "title": "바다로 가는 길",
    "artist": "Audigo Demo",
    "preview_url": null
  },
  "reason": "여행 분위기와 장르를 반영했습니다.",
  "model_version": "audigo-content-music-baseline-1.0.0"
}
```

### Response `400`

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "입력값을 확인해 주세요.",
    "retryable": false,
    "details": []
  },
  "request_id": "req_20260902_001"
}
```

### Response `422`

```json
{
  "error": {
    "code": "NO_MUSIC_CANDIDATES",
    "message": "추천 가능한 음악이 없습니다.",
    "retryable": false,
    "details": []
  },
  "request_id": "req_20260902_001"
}
```

---

# V2

V2에서는 Spring Boot가 사전에 필터링한 동행자 후보를 대상으로 FastAPI가 추천 순위를 계산한다.

현재 API 계약 초안 단계이며 실제 추천 로직은 미구현 상태다.

## V2 주요 필드

| 구분 | 필드 |
|---|---|
| Body 필수 | `matching_request_id` |
| Body 필수 | `travel_plan_id` |
| Body 필수 | `requester_id` |
| Body 필수 | `preferred_companion_gender` |
| Body 필수 | `pace` |
| Body 필수 | `themes` |
| Body 필수 | `candidates` |
| Body 선택 | `budget_min` |
| Body 선택 | `budget_max` |
| Body 선택 | `limit` |
| 출력 | `job_id`, `job_type`, `status`, `status_url` |

매칭 동의 여부와 차단 사용자 필터링은 FastAPI에서 수행하지 않는다.

Spring Boot가 먼저 해당 조건을 확인하고 실제 추천이 가능한 사용자만 `candidates`에 포함하여 전달한다.

---

## V2 동행자 후보 추천 작업 생성

### Endpoint

```http
POST /api/ai/v1/traveler-match-jobs
```

후보 수에 따라 처리시간이 달라질 수 있기 때문에 비동기 작업으로 처리한다.

### Request

```json
{
  "matching_request_id": 201,
  "travel_plan_id": 101,
  "requester_id": 12,
  "preferred_companion_gender": "ANY",
  "pace": "BALANCED",
  "budget_min": 300000,
  "budget_max": 800000,
  "themes": [
    "자연",
    "미식"
  ],
  "candidates": [
    {
      "user_id": 35,
      "pace": "BALANCED",
      "themes": [
        "자연",
        "사진"
      ]
    }
  ],
  "limit": 10
}
```

### 필수·선택값

| 구분 | 필드 |
|---|---|
| Body 필수 | `matching_request_id` |
| Body 필수 | `travel_plan_id` |
| Body 필수 | `requester_id` |
| Body 필수 | `preferred_companion_gender` |
| Body 필수 | `pace` |
| Body 필수 | `themes` |
| Body 필수 | `candidates` |
| Body 선택 | `budget_min` |
| Body 선택 | `budget_max` |
| Body 선택 | `limit` |

### Response `202`

```json
{
  "job_id": "job_match_ab12cd34",
  "job_type": "TRAVELER_MATCHING",
  "status": "QUEUED",
  "status_url": "/api/ai/v1/jobs/job_match_ab12cd34"
}
```

작업 결과는 공통 API인 다음 Endpoint를 이용해 조회한다.

```http
GET /api/ai/v1/jobs/{job_id}
```

### Response `400`

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "입력값을 확인해 주세요.",
    "retryable": false,
    "details": []
  },
  "request_id": "req_20260902_001"
}
```

### Response `422`

```json
{
  "error": {
    "code": "NO_MATCH_CANDIDATES",
    "message": "추천할 동행 후보가 없습니다.",
    "retryable": false,
    "details": []
  },
  "request_id": "req_20260902_001"
}
```

---

# V3

V3는 여행 전 체크리스트 생성과 여행 후 영상 생성 기능으로 구성한다.

현재 API 계약 초안 단계이며 실제 AI 기능은 미구현 상태다.

## V3 주요 필드

| 기능 | 구분 | 필드 |
|---|---|---|
| 체크리스트 생성 | Body 필수 | `travel_plan_id`, `trip_context` |
| 체크리스트 결과 | 출력 | `travel_plan_id`, `title`, `items`, `model_version` |
| 체크리스트 항목 | 출력 | `content`, `is_completed`, `is_checked`, `sort_order` |
| 영상 생성 | Body 필수 | `travel_plan_id`, `title`, `media_urls`, `style` |
| 영상 생성 | Body 선택 | `music_track_id`, `duration_seconds` |
| 영상 작업 접수 | 출력 | `job_id`, `job_type`, `status`, `status_url` |
| 영상 완료 후 저장 | 출력 | `video_url`, `thumbnail_url`, `status` |

---

## V3 여행 체크리스트 생성

### Endpoint

```http
POST /api/ai/v1/checklists
```

여행 목적지, 일정, 인원과 테마를 바탕으로 여행 전에 필요한 체크리스트 초안을 생성한다.

체크리스트는 비교적 짧은 구조화 결과를 반환하기 때문에 동기 방식으로 처리한다.

### Request

```json
{
  "travel_plan_id": 101,
  "trip_context": {
    "destination": "부산",
    "start_date": "2026-10-10",
    "end_date": "2026-10-11",
    "travelers": 2,
    "themes": [
      "자연",
      "미식"
    ]
  }
}
```

### 필수값

| 구분 | 필드 |
|---|---|
| Body 필수 | `travel_plan_id` |
| Body 필수 | `trip_context` |

### Response `200`

```json
{
  "travel_plan_id": 101,
  "title": "부산 바다 여행 준비물",
  "items": [
    {
      "content": "신분증 챙기기",
      "is_completed": false,
      "is_checked": false,
      "sort_order": 1
    }
  ],
  "model_version": "TBD"
}
```

Spring Boot는 생성 결과를 다음 DB 필드에 맞춰 저장한다.

- `checklists.title`
- `checklist_items.content`
- `checklist_items.is_completed`
- `checklist_items.is_checked`
- `checklist_items.sort_order`

### Response `400`

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "입력값을 확인해 주세요.",
    "retryable": false,
    "details": []
  },
  "request_id": "req_20260902_001"
}
```

### Response `422`

```json
{
  "error": {
    "code": "CHECKLIST_GENERATION_FAILED",
    "message": "체크리스트를 생성하지 못했습니다.",
    "retryable": false,
    "details": []
  },
  "request_id": "req_20260902_001"
}
```

---

## V3 여행 영상 생성 작업

### Endpoint

```http
POST /api/ai/v1/video-jobs
```

여행 영상은 사진과 음악을 이용한 렌더링 작업이 필요하며 다른 AI 기능보다 처리시간과 자원 사용량이 크기 때문에 비동기로 처리한다.

### Request

```json
{
  "travel_plan_id": 101,
  "title": "부산 여행 하이라이트",
  "media_urls": [
    "https://example.com/photo-01.jpg"
  ],
  "music_track_id": "demo_track_001",
  "style": "HIGHLIGHT",
  "duration_seconds": 30
}
```

### 필수·선택값

| 구분 | 필드 |
|---|---|
| Body 필수 | `travel_plan_id` |
| Body 필수 | `title` |
| Body 필수 | `media_urls` |
| Body 필수 | `style` |
| Body 선택 | `music_track_id` |
| Body 선택 | `duration_seconds` |

### Response `202`

```json
{
  "job_id": "job_video_ab12cd34",
  "job_type": "TRAVEL_VIDEO_GENERATION",
  "status": "QUEUED",
  "status_url": "/api/ai/v1/jobs/job_video_ab12cd34"
}
```

영상 생성 상태와 결과는 공통 작업 조회 API를 통해 확인한다.

```http
GET /api/ai/v1/jobs/{job_id}
```

영상 생성이 완료되면 Spring Boot가 다음 데이터를 서비스 DB에 저장한다.

- `video_url`
- `thumbnail_url`
- `status`

### Response `400`

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "입력값을 확인해 주세요.",
    "retryable": false,
    "details": []
  },
  "request_id": "req_20260902_001"
}
```

### Response `422`

```json
{
  "error": {
    "code": "INVALID_MEDIA",
    "message": "영상에 사용할 자료를 확인해 주세요.",
    "retryable": false,
    "details": []
  },
  "request_id": "req_20260902_001"
}
```

---

## 데이터 처리 원칙

V1·V2·V3 모두 FastAPI는 서비스 DB를 직접 조회하거나 수정하지 않는다.

Spring Boot가 서비스 DB에서 필요한 데이터를 조회해 AI 요청 형식으로 변환하고 FastAPI에 전달한다.

FastAPI는 추천·생성 작업을 수행한 뒤 결과만 Spring Boot에 반환한다.

```text
Service DB
    ↓
Spring Boot
    ↓
FastAPI
    ↓
추천·생성 결과
    ↓
Spring Boot
    ↓
Service DB
```

V2 동행자 추천에서는 매칭 동의 여부와 차단 여부를 Spring Boot가 먼저 확인한다.

FastAPI에는 추천 가능한 후보만 전달하여 AI가 서비스 권한이나 개인정보 정책을 직접 판단하지 않도록 한다.

---

## 오류 처리

| 기능 | 상황 | 응답 |
|---|---|---|
| 공통 | 잘못된 입력 | `400 INVALID_REQUEST` |
| V1 일정 | 같은 멱등 키에 다른 요청 사용 | `409 IDEMPOTENCY_CONFLICT` |
| V1 일정 | 지원하지 않는 여행지 | `422 DESTINATION_NOT_SUPPORTED` |
| 공통 Job | 없는 작업 조회 | `404 JOB_NOT_FOUND` |
| V1 음악 | 추천 가능한 음악 없음 | `422 NO_MUSIC_CANDIDATES` |
| V2 매칭 | 추천할 동행 후보 없음 | `422 NO_MATCH_CANDIDATES` |
| V3 체크리스트 | 체크리스트 생성 실패 | `422 CHECKLIST_GENERATION_FAILED` |
| V3 영상 | 사용할 수 없는 미디어 | `422 INVALID_MEDIA` |

비동기 작업에서 최종 생성에 실패한 경우 작업 상태를 `FAILED`로 관리하고 실패 원인을 Spring Boot가 확인할 수 있도록 한다.

---

## 현재 구현과 테스트

현재 실제 구현된 범위는 V1이다.

V1은 외부 모델 도입 전 Spring Boot와 FastAPI 사이의 연동 흐름을 확인하기 위한 고정 장소·음악 카탈로그 기반의 규칙·점수 방식이다.

현재 확인한 항목은 다음과 같다.

- 일정 생성 `202 → SUCCEEDED`
- 부산 1박 2일 기준 2일·6개 장소와 좌표 반환
- 동일한 `Idempotency-Key` 요청에 같은 `job_id` 반환
- 날짜 오류 처리
- 예산 오류 처리
- 미지원 여행지 오류 처리
- 존재하지 않는 작업 ID 오류 처리
- 음악 추천 정상 응답
- 자동 테스트 12건 통과

V2 동행자 추천과 V3 체크리스트·여행 영상은 현재 API 계약 초안 단계이며 실제 AI 로직은 이후 구현한다.

---

## 모델 선택 기준

외부 소형 LLM을 도입할 경우 후보 모델을 동일한 테스트셋으로 비교한다.

평가 기준은 다음과 같다.

- 한국어 추천 품질
- 여행 조건 준수 여부
- JSON 스키마 준수율
- p95 응답시간
- 실패율
- 요청당 비용

Gemini Flash 계열 등은 후보일 뿐 아직 최종 선택하지 않았다.

로컬 모델은 GPU 비용과 운영 부담 때문에 현재 단계에서는 보류한다.

최종 모델은 생성 결과의 자연스러움만 기준으로 선택하지 않는다.

어디고에서 요구하는 입력 조건과 JSON 응답 구조를 안정적으로 지키면서 응답시간과 비용을 만족하는지를 함께 비교하여 결정한다.
