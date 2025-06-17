## 챗봇 사용자 입력값, 챗봇 응답
**topic** : chatbot-user-input, chatbot-response


**기능 내부 동작**:


단계 | 설명
-- | --
1 | 클라이언트가 Spring Boot에 HTTP 요청 (`POST /chat/messages`)
2 | Spring Boot가 Kafka topic `chatbot-user-input`에 메시지 publish
3 | Spring Kafka Consumer가 메시지를 받아 FastAPI에 HTTP 요청 전송 (WebClient)
4 | FastAPI가 token stream을 반환 → Spring에서 WebClient의 `bodyToFlux()`로 스트리밍 수신 → FastAPI가 HTTP chunked transfer encoding 방식으로 스트리밍 응답을 줘야 함
5 | 수신된 token을 하나씩 Kafka topic `chatbot-response`에 publish
6 | Kafka Streams (chatbot-response)가 사용자별로 token을 분기 처리하여 SSE emitter에 push
7 | 클라이언트가 SSE 스트림 수신 및 렌더링 `GET /sse/chat/stream`
8 | 사용자가 "캘린더에 추가" 버튼 클릭 시, `POST /user/schedules`로 스케줄 저장

 

 

## 알림
**topic** : notification


**기능 내부 동작**:


`Frontend(Client)` → `NotificationService, ProjectService (Kafka로 발행)` → `Kafka` 

→ `NotificationConsumer(Kafka 메시지 소비)` → `SseService(클라이언트에게 응답 전달)` → `Frontend`

 
## 공유 캘린더
**topic** : schedule


**기능 내부 동작**:


`Frontend(Client)` → `StompService(Kafka로 발행)` → `Kafka` 

→ `ScheduleEventConsumer(Kafka 메시지 소비)` → Websocket(STOMP)(클라이언트에게 응답 전달) → `Frontend`

 

## 회의록 기반 일정 추출

**topic** : preview-result

**version2에서 수정된 구조**: 

`FastAPI` → `FastApiCallbackController (Kafka로 발행)` → `Kafka` 

→ `PreviewResultConsumer (Kafka 메시지 소비)` → `PreviewHolder (클라이언트에게 응답 전달)` → `Frontend`



**관련 backend api 명세**:



### 1. **FE → BE: 회의록 저장 요청**

- `POST /projects/{projectId}/notes`
- 회의록 본문을 받아 FastAPI로 WebClient를 통해 전달
- 이후 FE는 preview를 기다리기 위해 Long Polling 요청을 보냄

### 2. **FE → BE: 일정 미리보기(Long Polling)**

- `GET /projects/{projectId}/tasks/preview`
- `PreviewHolder`에 등록하고 일정 시간 동안 응답을 기다림
- AI 응답이 오면 즉시 클라이언트에게 전달

### 3. **AI → BE: AI 결과 Webhook 수신**

- `POST /ai-callback/projects/{projectId}/preview`
- FastAPI가 전송한 AI 응답을 받아 `PreviewHolder.complete()` 호출
- 해당 projectId에 대해 대기 중인 클라이언트에게 응답 전달