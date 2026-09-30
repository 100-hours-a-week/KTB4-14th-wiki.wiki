<kbd> 상위 항목 [[🤖 AI 위키|🤖 AI Wiki]]</kbd>


## API 목록

| 서비스 버전 | Method | Endpoint | 기능 | 방식 | 상태 |
|---|---|---|---|---|---|
| V1 | `POST` | `/internal/ai/itineraries/generate` | 여행 일정 생성 | 동기 | 구현 |
| V1 | `POST` | `/internal/ai/music/recommend` | 여행 음악 한 곡 추천 | 동기 | 구현 |
| V2 | `POST` | `/api/ai/v1/traveler-match-jobs` | 동행자 후보 추천 접수 | 비동기 | 초안 |
| V3 | `POST` | `/api/ai/v1/checklists` | 여행 체크리스트 생성 | 동기 | 초안 |
| V3 | `POST` | `/api/ai/v1/video-jobs` | 여행 영상 생성 접수 | 비동기 | 초안 |

V1 세부 필드와 오류 코드는 아래 내부 API 명세를 기준으로 관리한다.

---

# V1

V1은 여행 일정 생성과 여행 음악 추천 기능으로 구성한다.


---

## V1 여행 일정 생성

### Endpoint

```http
POST /internal/ai/itineraries/generate
```

프론트의 여행 생성 1~3단계 임시 데이터를 백엔드가 전달하면 AI가 추천 일정을 생성해 반환한다. 백엔드는 여행 계획과 조건을 저장하고, 성공 응답의 일정 결과를 저장한다.

모든 요청에는 `Authorization: Bearer <AI 서비스 토큰>` 헤더가 필요하다.

### Request

```json
{
  "generation_job_id": 10,
  "region": {
    "region_id": 1,
    "full_name": "제주특별자치도 서귀포시"
  },
  "duration": {
    "arrival_datetime": "2026-08-27T13:00:00",
    "departure_datetime": "2026-08-29T18:00:00"
  },
  "headcount": 2,
  "companion_type": "COUPLE",
  "preference": {
    "pace_type": "RELAXED",
    "transport_type": "PUBLIC_TRANSPORT",
    "budget_min": 300000,
    "budget_max": 800000,
    "budget_currency": "KRW",
    "distance_preference": 70,
    "themes": ["NATURE", "FOOD"],
    "foods": ["KOREAN", "JAPANESE"],
    "extra_request": "너무 빡빡하지 않게 추천해주세요."
  },
  "required_places": [
    {
      "provider": "KAKAO",
      "provider_place_id": "26338954",
      "place_name": "성산일출봉",
      "address": "제주특별자치도 서귀포시 성산읍 성산리 1",
      "road_address": "제주특별자치도 서귀포시 성산읍 일출로 284-12",
      "latitude": 33.458056,
      "longitude": 126.9425,
      "category": "관광명소",
      "order": 1
    }
  ]
}
```

### 요청 필드

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `generation_job_id` | Integer | 일정 생성 작업 ID |
| 필수 | `region.region_id`, `region.full_name` | Integer, String | 지역 ID·전체 지역명 |
| 필수 | `duration.arrival_datetime`, `duration.departure_datetime` | DateTime | 도착·출발 일시 |
| 필수 | `headcount`, `companion_type` | Integer, String | 인원·동행 유형 |
| 필수 | `preference.pace_type`, `transport_type` | String | 여행 속도·이동수단 |
| 선택 | `preference.budget_min`, `budget_max` | Integer | 최소·최대 예산 |
| 필수 | `preference.budget_currency` | String | 요청 화폐 단위 |
| 선택 | `preference.distance_preference`, `themes`, `foods`, `extra_request` | Integer, Array, String | 거리·테마·음식·추가 요청 |
| 선택 | `required_places` | Array | 반드시 방문할 장소 목록 |

`budget_currency`는 요청 키이고, 성공 응답의 화폐 단위 키는 `budget_type`이다. 두 키를 같은 객체에 함께 보내지 않는다.

### Response `200`

```json
{
  "generation_job_id": 10,
  "travel_plan_id": 1,
  "region": {"region_id": 1, "full_name": "제주특별자치도 서귀포시"},
  "duration": {
    "arrival_datetime": "2026-08-27T13:00:00",
    "departure_datetime": "2026-08-29T18:00:00"
  },
  "headcount": 2,
  "companion_type": "COUPLE",
  "preference": {
    "pace_type": "RELAXED",
    "transport_type": "PUBLIC_TRANSPORT",
    "budget_min": 300000,
    "budget_max": 800000,
    "budget_type": "KRW",
    "distance_preference": 70,
    "themes": ["NATURE", "FOOD"],
    "foods": ["KOREAN", "JAPANESE"],
    "extra_request": "너무 빡빡하지 않게 추천해주세요."
  },
  "required_places": [],
  "title": "제주 여행",
  "days": [
    {
      "day_number": 1,
      "travel_date": "2026-08-27",
      "items": []
    }
  ]
}
```

생성에 성공하면 입력 여행 조건과 제목·일자별 일정(`days`)을 반환한다. `days[].items[]`에는 장소 정보, `sequence`, `item_type`, `start_time`, `end_time`, 이전 장소부터의 `route_from_previous` 이동 정보가 포함된다.

### Response `400`

```json
{
  "message": "invalid_request",
  "data": {
    "error_message": "generation_job_id: 필수 값이 없습니다."
  }
}
```

### Response `401`, `422`, `500`, `503`

| 상태 | message | data |
|---|---|---|
| 401 | `unauthorized` | `null` |
| 422 | `ai_itinerary_generation_failed` | `generation_job_id`, `travel_plan_id`, `error_message` |
| 500 | `internal_server_error` | `null` |
| 503 | `ai_service_unavailable` | `error_message` |

`422`는 요청 형식은 정상이나 조건에 맞는 여행 일정을 만들지 못한 경우다. `503`은 AI 또는 외부 연동 서비스가 일시적으로 사용 불가능한 경우다.

---

## V1 여행 음악 추천

### Endpoint

```http
POST /internal/ai/music/recommend
```

백엔드가 생성 완료된 여행 계획의 지역·기간·테마를 전달하면 AI가 한 곡을 추천한다. AI는 `music_id`를 생성하지 않으며, 추천 결과는 `travel_plan_id`와 함께 반환한다.

### Request

```json
{
  "travel_plan_id": 1,
  "region": {
    "region_id": 1,
    "full_name": "강원도"
  },
  "duration": {
    "arrival_datetime": "2026-08-27T13:00:00",
    "departure_datetime": "2026-08-29T18:00:00"
  },
  "preference": {
    "themes": ["NATURE", "FOOD"]
  }
}
```

### 필수·선택값

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `travel_plan_id` | Integer | 여행 계획 ID |
| 필수 | `region.region_id`, `region.full_name` | Integer, String | 지역 ID·전체 지역명 |
| 필수 | `duration.arrival_datetime`, `duration.departure_datetime` | DateTime | 도착·출발 일시 |
| 필수 | `preference.themes` | Array[String] | 여행 테마 |


### Response `200`

```json
{
  "message": "ai_music_recommended",
  "data": {
    "title": "이 도시의 여름 MV",
    "artist": "최영준 (Choi Young Jun)",
    "youtube_url": "https://www.youtube.com/watch?v=3ztuZ61S8mc",
    "travel_plan_id": 1
  }
}
```

#### 응답 스키마

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `message` | String | `ai_music_recommended` |
| 필수 | `data.travel_plan_id` | Integer | 여행 계획 ID |
| 필수 | `data.title`, `data.artist` | String | 곡명·아티스트 |
| 필수 | `data.youtube_url` | String | 확인된 YouTube 영상 URL |

### Response `400`

```json
{
  "message": "invalid_request",
  "data": {
    "error_message": "travel_plan_id: 필수 값이 없습니다."
  }
}
```

### Response `401`, `422`, `500`, `503`

| 상태 | message | data |
|---|---|---|
| 401 | `unauthorized` | `null` |
| 422 | `ai_music_recommendation_failed` | `travel_plan_id`, `error_message` |
| 500 | `internal_server_error` | `null` |
| 503 | `ai_service_unavailable` | `error_message` |

`422`는 여행 정보는 정상이나 추천 결과를 생성하지 못한 경우이며, YouTube 영상을 확인하지 못한 경우도 포함한다.

---

# V2

V2에서는 백엔드가 사전에 필터링한 동행자 후보를 대상으로 FastAPI가 추천 순위를 계산한다.

현재 API 계약 초안 단계이며 실제 추천 로직은 미구현 상태다.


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

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `matching_request_id` | Integer | 매칭 요청 ID |
| 필수 | `travel_plan_id` | Integer | 여행 계획 ID |
| 필수 | `requester_id` | Integer | 요청자 ID |
| 필수 | `preferred_companion_gender` | String | 선호 동행자 성별 |
| 필수 | `pace` | String | 여행 속도 |
| 필수 | `themes` | Array[String] | 여행 테마 |
| 필수 | `candidates` | Array[Object] | 동행 후보 목록 |
| 선택 | `budget_min` | Integer | 최소 예산 |
| 선택 | `budget_max` | Integer | 최대 예산 |
| 선택 | `limit` | Integer | 추천 최대 인원 |

### Response `202`

```json
{
  "job_id": "job_match_ab12cd34",
  "job_type": "TRAVELER_MATCHING",
  "status": "QUEUED"
}
```

#### 응답 스키마

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `job_id` | String | 작업 ID |
| 필수 | `job_type` | String | 작업 유형 |
| 필수 | `status` | String | 작업 상태 |

작업 결과 조회 방식은 V2 구현 전에 별도로 확정한다.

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
#### 오류 응답 스키마

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `error` | Object | 오류 정보 |
| 필수 | `error.code` | String | 오류 코드 |
| 필수 | `error.message` | String | 오류 메시지 |
| 필수 | `error.retryable` | Boolean | 재시도 가능 여부 |
| 필수 | `error.details` | Array | 오류 상세 정보 |
| 필수 | `request_id` | String | 요청 ID |

`error.retryable`이 `false`인 경우 동일한 요청을 그대로 재시도하지 않는다. 입력값을 수정한 뒤 다시 요청한다.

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
#### 오류 응답 스키마

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `error` | Object | 오류 정보 |
| 필수 | `error.code` | String | 오류 코드 |
| 필수 | `error.message` | String | 오류 메시지 |
| 필수 | `error.retryable` | Boolean | 재시도 가능 여부 |
| 필수 | `error.details` | Array | 오류 상세 정보 |
| 필수 | `request_id` | String | 요청 ID |

---

# V3

V3는 여행 전 체크리스트 생성과 여행 후 영상 생성 기능으로 구성한다.

현재 API 계약 초안 단계이며 실제 AI 기능은 미구현 상태다.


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

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `travel_plan_id` | Integer | 여행 계획 ID |
| 필수 | `trip_context` | Object | 여행 정보 |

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

#### 응답 스키마

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `travel_plan_id` | Integer | 여행 계획 ID |
| 필수 | `title` | String | 체크리스트 제목 |
| 필수 | `items` | Array[Object] | 체크리스트 항목 |
| 필수 | `items[].content` | String | 항목 내용 |
| 필수 | `items[].is_completed` | Boolean | 완료 여부 |
| 필수 | `items[].is_checked` | Boolean | 확인 여부 |
| 필수 | `items[].sort_order` | Integer | 정렬 순서 |
| 필수 | `model_version` | String | 모델 버전 |

백엔드는 생성 결과를 다음 DB 필드에 맞춰 저장한다.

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
#### 오류 응답 스키마

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `error` | Object | 오류 정보 |
| 필수 | `error.code` | String | 오류 코드 |
| 필수 | `error.message` | String | 오류 메시지 |
| 필수 | `error.retryable` | Boolean | 재시도 가능 여부 |
| 필수 | `error.details` | Array | 오류 상세 정보 |
| 필수 | `request_id` | String | 요청 ID |

`error.retryable`이 `false`인 경우 동일한 요청을 그대로 재시도하지 않는다. 입력값을 수정한 뒤 다시 요청한다.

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
#### 오류 응답 스키마

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `error` | Object | 오류 정보 |
| 필수 | `error.code` | String | 오류 코드 |
| 필수 | `error.message` | String | 오류 메시지 |
| 필수 | `error.retryable` | Boolean | 재시도 가능 여부 |
| 필수 | `error.details` | Array | 오류 상세 정보 |
| 필수 | `request_id` | String | 요청 ID |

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

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `travel_plan_id` | Integer | 여행 계획 ID |
| 필수 | `title` | String | 영상 제목 |
| 필수 | `media_urls` | Array[String] | 미디어 URL 목록 |
| 필수 | `style` | String | 영상 스타일 |
| 선택 | `music_track_id` | String | 음악 ID |
| 선택 | `duration_seconds` | Integer | 영상 길이(초) |

### Response `202`

```json
{
  "job_id": "job_video_ab12cd34",
  "job_type": "TRAVEL_VIDEO_GENERATION",
  "status": "QUEUED"
}
```

#### 응답 스키마

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `job_id` | String | 작업 ID |
| 필수 | `job_type` | String | 작업 유형 |
| 필수 | `status` | String | 작업 상태 |

영상 생성 상태와 결과 조회 방식은 V3 구현 전에 별도로 확정한다.

영상 생성이 완료되면 백엔드가 다음 데이터를 서비스 DB에 저장한다.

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
#### 오류 응답 스키마

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `error` | Object | 오류 정보 |
| 필수 | `error.code` | String | 오류 코드 |
| 필수 | `error.message` | String | 오류 메시지 |
| 필수 | `error.retryable` | Boolean | 재시도 가능 여부 |
| 필수 | `error.details` | Array | 오류 상세 정보 |
| 필수 | `request_id` | String | 요청 ID |

`error.retryable`이 `false`인 경우 동일한 요청을 그대로 재시도하지 않는다. 입력값을 수정한 뒤 다시 요청한다.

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
#### 오류 응답 스키마

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `error` | Object | 오류 정보 |
| 필수 | `error.code` | String | 오류 코드 |
| 필수 | `error.message` | String | 오류 메시지 |
| 필수 | `error.retryable` | Boolean | 재시도 가능 여부 |
| 필수 | `error.details` | Array | 오류 상세 정보 |
| 필수 | `request_id` | String | 요청 ID |

---

## 데이터 처리 원칙

V1·V2·V3 모두 FastAPI는 서비스 DB를 직접 조회하거나 수정하지 않는다.

백엔드가 서비스 DB에서 필요한 데이터를 조회해 AI 요청 형식으로 변환하고 FastAPI에 전달한다.

FastAPI는 추천·생성 작업을 수행한 뒤 결과만 백엔드에 반환한다.

```text
Service DB
    ↓
백엔드
    ↓
FastAPI
    ↓
추천·생성 결과
    ↓
백엔드
    ↓
Service DB
```

V2 동행자 추천에서는 매칭 동의 여부와 차단 여부를 백엔드가 먼저 확인한다.

FastAPI에는 추천 가능한 후보만 전달하여 AI가 서비스 권한이나 개인정보 정책을 직접 판단하지 않도록 한다.

---

## 오류 처리

### V2·V3 초안 오류 응답 스키마

| 구분 | 필드 | 타입 | 한국어 이름 |
|---|---|---|---|
| 필수 | `error` | Object | 오류 정보 |
| 필수 | `error.code` | String | 오류 코드 |
| 필수 | `error.message` | String | 오류 메시지 |
| 필수 | `error.retryable` | Boolean | 재시도 가능 여부 |
| 필수 | `error.details` | Array | 오류 상세 정보 |
| 필수 | `request_id` | String | 요청 ID |

V2·V3 초안의 비정상 응답은 위 스키마를 사용한다. 오류 상황에 따라 HTTP 상태 코드와 `error.code`, `error.message` 값이 달라진다. V1 오류 응답은 각 V1 API 섹션의 `message`와 `data` 형식을 따른다.

`error.code`는 오류 유형을 구분하는 코드이고, `error.message`는 오류 내용을 설명한다. `error.retryable`은 동일한 요청을 그대로 다시 시도할 수 있는지를 나타낸다. `false`이면 동일 요청을 자동으로 재시도하지 않고 입력값이나 요청 조건을 수정한 뒤 다시 요청한다. `error.details`에는 추가 오류 정보가 들어가며, `request_id`는 해당 요청을 추적할 때 사용한다.

특히 `400 INVALID_REQUEST`에서 `error.retryable`이 `false`이면 현재 요청값 자체에 문제가 있다는 의미이므로 같은 요청을 그대로 재전송하지 않는다. 잘못된 입력값을 수정한 후 다시 요청한다.

| 기능 | 상황 | 응답 |
|---|---|---|
| V2·V3 | 잘못된 입력 | `400 INVALID_REQUEST` |
| V2 매칭 | 추천할 동행 후보 없음 | `422 NO_MATCH_CANDIDATES` |
| V3 체크리스트 | 체크리스트 생성 실패 | `422 CHECKLIST_GENERATION_FAILED` |
| V3 영상 | 사용할 수 없는 미디어 | `422 INVALID_MEDIA` |

비동기 작업에서 최종 생성에 실패한 경우 작업 상태를 `FAILED`로 관리하고 실패 원인을 백엔드가 확인할 수 있도록 한다.

---

## 현재 구현과 테스트

현재 실제 구현된 범위는 V1이다.

V1 일정 생성은 `POST /internal/ai/itineraries/generate`, 음악 추천은 `POST /internal/ai/music/recommend`로 동기 호출한다. 일정 생성 요청은 `budget_currency`, 성공 응답은 `budget_type`을 사용한다. 음악 추천은 `travel_plan_id`와 지역·기간·테마를 입력받아 제목·아티스트·YouTube URL을 반환한다.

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

<kbd> 상위 항목 [[🤖 AI 위키|🤖 AI Wiki]]</kbd>