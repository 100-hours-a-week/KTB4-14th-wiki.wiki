# 단계 1. 모델 API 설계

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