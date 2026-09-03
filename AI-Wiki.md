<html><head></head><body><h1>AI Wiki</h1><h1>어디고(Audigo) AI 설계</h1><p>이 문서는 어디고의 V1·V2·V3 기능 중 AI 담당 범위와 Spring Boot 연동 방식을 정리한 문서다.</p>
서비스 버전 | 사용자 기능 | AI 담당 범위 | 현재 상태
-- | -- | -- | --
V1 | 여행 일정·음악 추천 | 일정 생성, 음악 한 곡 추천 | 구현·테스트 완료
V2 | 동행자 매칭 | 사전 필터된 후보의 추천 순위 계산 | API 계약 초안
V3 | 체크리스트·여행 영상 | 체크리스트 초안, 영상 생성 | API 계약 초안

<p><code inline="">/api/ai/v1</code>의 <code inline="">v1</code>은 API 계약 버전이며, 위 표의 V1·V2·V3는 서비스 출시 단계를 뜻한다.</p><hr><h1><a href="https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/AI-1%EB%8B%A8%EA%B3%84-%E2%80%90-%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84">단계 1. 모델 API 설계</a></h1><h1><a href="https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/AI-2%EB%8B%A8%EA%B3%84-%E2%80%90-%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94">단계 2. 모델 추론 성능 최적화</a></h1><h1><a href="https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/AI-3%EB%8B%A8%EA%B3%84-%E2%80%90-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94">단계 3. 서비스 아키텍처 모듈화</a></h1></body></html># AI Wiki

# 어디고(Audigo) AI 설계

이 문서는 어디고의 V1·V2·V3 기능 중 AI 담당 범위와 Spring Boot 연동 방식을 정리한 문서다.

| 서비스 버전 | 사용자 기능      | AI 담당 범위            | 현재 상태     |
| ------ | ----------- | ------------------- | --------- |
| V1     | 여행 일정·음악 추천 | 일정 생성, 음악 한 곡 추천    | 구현·테스트 완료 |
| V2     | 동행자 매칭      | 사전 필터된 후보의 추천 순위 계산 | API 계약 초안 |
| V3     | 체크리스트·여행 영상 | 체크리스트 초안, 영상 생성     | API 계약 초안 |

`/api/ai/v1`의 `v1`은 API 계약 버전이며, 위 표의 V1·V2·V3는 서비스 출시 단계를 뜻한다.

---

# [[단계 1. 모델 API 설계](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/AI-1%EB%8B%A8%EA%B3%84-%E2%80%90-%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84)](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/AI-1%EB%8B%A8%EA%B3%84-%E2%80%90-%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84)

# [[단계 2. 모델 추론 성능 최적화](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/AI-2%EB%8B%A8%EA%B3%84-%E2%80%90-%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/AI-2%EB%8B%A8%EA%B3%84-%E2%80%90-%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)

# [[단계 3. 서비스 아키텍처 모듈화](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/AI-3%EB%8B%A8%EA%B3%84-%E2%80%90-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)](https://github.com/100-hours-a-week/KTB4-14th-wiki/wiki/AI-3%EB%8B%A8%EA%B3%84-%E2%80%90-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)