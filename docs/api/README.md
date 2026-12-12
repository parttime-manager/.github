# REST API 계약

- **진입점·원본**: 기본 경로는 `/api`이며 Scalar(`/docs`)와 OpenAPI(`/v3/api-docs`)는 [백엔드 README](https://github.com/parttime-manager/backend#사용-방법)에 따라 접속한다. 상세 경로·스키마 원본은 [컨트롤러](https://github.com/parttime-manager/backend/tree/main/src/main/kotlin/com/ptmanager/backend/adapter/inbound/web)·[DTO](https://github.com/parttime-manager/backend/tree/main/src/main/kotlin/com/ptmanager/backend/application)·[보안/예외 처리기](https://github.com/parttime-manager/backend/tree/main/src/main/kotlin/com/ptmanager/backend)다.
- **인증·경로 제약**: 인증 경로는 `POST /api/auth/{signup,login,refresh}`(가입 201·로그아웃 204)다. 보호 요청은 무세션 `Authorization: Bearer <accessToken>`을 쓰며 서버가 역할·매장을 검사한다. QR 발급은 `POST /api/workplaces/{workplaceId}/qr-token`만 허용한다(GET·HEAD는 405, 규칙은 [QR 출퇴근](../features/01-requirements.md#qr-출퇴근)).
- **응답·시간 표현**: 성공 응답은 DTO·목록·페이지·빈 본문이고, 오류는 `ApiError(code, message, timestamp, fields)` 또는 인증 필터의 빈 본문이다. 타임스탬프는 DB `TIMESTAMPTZ`에 저장하고 API는 UTC로 전달한다.
- **클라이언트 토큰 갱신**: Android는 동시 401 갱신을 직렬화해 토큰을 재사용하며 600ms 간격 최대 3회 시도한다. 본문 있는 400·401은 세션을 종료하고, 네트워크·5xx·빈 400/401은 유지하며, 재시도 후 401이면 중단한다.

[기술 구조](../architecture/01-architecture.md) · [검증 기준](../development/01-verification.md)
