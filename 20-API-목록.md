# 20. API 목록

Base URL은 환경 변수로 주입한다. OpenAPI 스펙은 `https://dev-api.hapalin.com/v3/api-docs`.

## 식별자 사용 기준

| 식별자 | 용도 | 쓰이는 API |
|---|---|---|
| `inviteToken` | 외부 공유 링크 식별 | 초대장 조회, 참가 처리, 실시간 프로필, 롤링페이퍼 작성 · 참가자 목록 조회 |
| `partyId` | 내부 파티 식별 | 파티 생성 후속 처리, 라이브 진행, 주최자용 롤링페이퍼 조회, 보관함 상세 |

**참가자는 `inviteToken`, 주최자는 `partyId`** 계열 API를 쓴다.

## 파티 생성

| ID | 구 ID | 용도 | 엔드포인트 |
|---|---|---|---|
| C-20-01 | FE C-2 | 라이브 파티 생성 | `POST /api/v1/parties/realtime` |
| C-20-02 | FE C-3 | 롤페 전용 파티 생성 | `POST /api/v1/parties/paper-only` |
| C-20-03 | FE C-4 | 초대 링크 발급 | `POST /api/v1/parties/{partyId}/invite-link` |

파티 생성 성공 후 초대 링크 API를 이어서 호출한다.

## 홈 · 보관함

| ID | 구 ID | 용도 | 엔드포인트 |
|---|---|---|---|
| C-20-10 | FE D-1 | 예정 파티 목록 | `GET /api/v1/me/upcoming-parties` |
| C-20-11 | FE D-2 | 보관함 목록 | `GET /api/v1/archive` |
| C-20-12 | FE H-8 | 보관함 상세 | `GET /api/v1/archive/party/{partyId}` |

보관함 상세는 라이브 파티 · 롤페 전용 파티 공통으로 같은 경로를 쓴다. 롤페 전용은 `participants`, `chatMessages`가 빈 배열로 내려온다 (FE H-9).

## 초대 · 입장

| ID | 구 ID | 용도 | 엔드포인트 |
|---|---|---|---|
| C-20-20 | FE E-1 | 외부 진입 경로 | `/invite/:inviteToken` (화면 라우트) |
| C-20-21 | FE E-2 | 초대장 조회 | `GET /api/v1/party-invites/{inviteToken}` |
| C-20-22 | FE E-5 | 참가 처리 | `POST /api/v1/party-invites/{inviteToken}/participants/me` |
| C-20-23 | FE E-6 | 실시간 프로필 조회 | `GET .../participants/me/realtime-profile` |
| C-20-24 | FE E-7 | 실시간 프로필 저장 | `PUT .../participants/me/realtime-profile` |

## 라이브 진행

| ID | 구 ID | 용도 | 엔드포인트 |
|---|---|---|---|
| C-20-30 | FE F-2 | 단계 조회 | `GET /api/v1/parties/{partyId}/phase` |
| C-20-31 | FE F-3 | 단계 진행 | `POST /api/v1/parties/{partyId}/phase/advance` |
| C-20-32 | FE F-8 | 채팅 전송 | `POST /api/v1/parties/{partyId}/chat-messages` |
| C-20-33 | FE F-13 | 촛불 조회 | `GET .../candle-blow` |
| C-20-34 | FE F-13 | 촛불 끄기 | `POST .../candle-blow/candles/{candleId}` |

실시간 채널은 [[21-실시간-통신]] 참조.

## 롤링페이퍼

| ID | 구 ID | 용도 | 엔드포인트 |
|---|---|---|---|
| C-20-40 | FE G-8 | 작성 | `POST /api/v1/party-invites/{inviteToken}/rolling-papers` |
| C-20-41 | FE G-9 | 주최자 목록 | `GET /api/v1/parties/{partyId}/rolling-papers?page={page}` |
| C-20-42 | FE G-10 | 참가자 목록 | `GET /api/v1/party-invites/{inviteToken}/rolling-papers?page={page}` |
| C-20-43 | FE G-15 | 상세 | `GET .../rolling-papers/{rollingPaperId}` |

## 공통

| ID | 구 ID | 용도 | 엔드포인트 |
|---|---|---|---|
| C-20-50 | — | 캐릭터 목록 | `GET /api/v1/characters` (인증 불필요) |
| C-20-51 | — | 토핑 목록 | `GET /api/v1/rolling-paper-toppings` (인증 불필요) |

## 응답 규약

| ID | 구 ID | 항목 | 규약 |
|---|---|---|---|
| C-20-60 | FE I-10 | 응답 형태 | `res.data`에 본문. 프론트 service layer에서 화면 타입으로 매핑 |
| C-20-61 | FE I-8 | 에러 형태 | `ApiError(status, message, code)` |
| C-20-62 | FE I-9 | 204 응답 | `undefined` 반환 |
| C-20-63 | FE I-14 | 이미지 상대경로 | 프론트가 API host prefix를 붙임 (→ [[90-미결항목]] X-15) |

에러 코드와 문구는 [[23-에러코드와-안내문구]].

## 타입 생성

| ID | 구 ID | 항목 | 정책 |
|---|---|---|---|
| C-20-70 | FE I-11 | 생성 명령 | `npm run api:types` |
| C-20-71 | FE I-12 | 생성 기준 | dev Swagger (`https://dev-api.hapalin.com/v3/api-docs`) |
| C-20-72 | FE I-13 | 생성 파일 | `src/types/api.ts`. 직접 수정 금지 |

갱신 주체와 시점은 [[90-미결항목]] X-14에서 합의 진행 중.
