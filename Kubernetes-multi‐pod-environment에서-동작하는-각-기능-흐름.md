

## 1. 회의록 기반 태스크 추출 (Task Extraction from Meeting Notes)

**Flow Overview:**
1. **Frontend** (user uploads meeting notes or requests task extraction)
2. **Backend (Spring Boot, `MeetingNoteController`)**
   - Receives the request (e.g., `/project/meeting-note`)
   - Calls `FastApiService`
3. **FastAPI Service (External, likely Python ML/NLP)**
   - The backend sends the meeting note to the FastAPI service (via HTTP, see `FastApiService`)
   - FastAPI processes the note, extracts tasks, and returns results
4. **Backend**
   - Receives the extracted tasks, processes or stores them as needed
   - Responds to the frontend

**K8s/Multi-pod Considerations:**
- Backend and FastAPI service can be in separate pods/services.
- Communication is via HTTP (service discovery via K8s).
- No direct Kafka/Redis involvement in this flow unless results are cached or events are published.

**Diagram:**
```
Frontend → [Spring Boot: MeetingNoteController → FastApiService] → [FastAPI Service] → (Back)
```

---

## 2. 챗봇 대화 (Chatbot Conversation)

**Flow Overview:**
1. **Frontend** (user sends/receives chat messages)
2. **Backend (Spring Boot, `ChatController`, `ChatService`)**
   - Receives chat messages via REST or WebSocket
   - Stores messages in DB (via `ChatMessageRepository`)
   - Publishes chat events to **Kafka** (`ChatProducer`)
3. **Kafka**
   - Distributes chat events to consumers (other pods/services)
4. **Backend (other pods, `ChatConsumer`)**
   - Consumes chat events, processes them (e.g., for analytics, notifications)
   - May interact with **Redis** for caching or pub/sub (e.g., for SSE or WebSocket push)
5. **Notification/Streaming**
   - Uses Redis pub/sub or direct push to notify users (SSE via `ChatSseService`, WebSocket via STOMP)

**K8s/Multi-pod Considerations:**
- Multiple backend pods can produce/consume Kafka events.
- Redis is used for real-time pub/sub across pods.
- Kafka ensures message delivery even if pods scale up/down.

**Diagram:**
```
Frontend ↔ [Spring Boot: ChatController/Service]
    ↕
  (DB)
    ↕
[Kafka] ←→ [Other Backend Pods: ChatConsumer]
    ↕
[Redis] (for SSE/WebSocket pub/sub)
    ↕
Frontend (real-time updates)
```

---

## 3. 공유 캘린더 (Shared Calendar, STOMP)

**Flow Overview:**
1. **Frontend** (user interacts with calendar, e.g., creates/updates events)
2. **Backend (Spring Boot, `StompController`, `StompService`)**
   - Receives STOMP/WebSocket messages
   - Processes calendar events (CRUD via `ProjectScheduleController/Service`)
   - Publishes updates to **Kafka** (`ScheduleEventProducer`)
3. **Kafka**
   - Distributes schedule events to all interested backend pods
4. **Backend (other pods, `ScheduleEventConsumer`)**
   - Consumes schedule events, updates state or triggers notifications
   - Publishes to **Redis** for real-time updates (SSE or WebSocket)
5. **Frontend**
   - Receives real-time updates via STOMP/WebSocket or SSE

**K8s/Multi-pod Considerations:**
- STOMP/WebSocket connections may be load-balanced; session routing handled via Redis.
- Kafka ensures all pods are in sync with schedule changes.
- Redis used for pub/sub to push updates to all connected clients.

**Diagram:**
```
Frontend ↔ [Spring Boot: StompController/Service]
    ↕
  (DB)
    ↕
[Kafka] ←→ [Other Backend Pods: ScheduleEventConsumer]
    ↕
[Redis] (for STOMP/WebSocket/SSE pub/sub)
    ↕
Frontend (real-time calendar updates)
```

---

## Summary Table

| Feature                | Entry Point (Backend)         | Async/Event | Kafka | Redis | Real-time | External Service |
|------------------------|------------------------------|-------------|-------|-------|-----------|------------------|
| Task Extraction        | MeetingNoteController        | No          | No    | No    | No        | FastAPI (Python) |
| Chatbot Conversation   | ChatController/Service       | Yes         | Yes   | Yes   | Yes       | No               |
| Shared Calendar (STOMP)| StompController/Service      | Yes         | Yes   | Yes   | Yes       | No               |

---

## K8s Multi-pod Notes

- **Kafka**: Decouples producers/consumers, ensures all pods get events.
- **Redis**: Used for pub/sub (SSE, WebSocket session routing, caching).
- **Pods**: Each backend pod can handle any request; state is shared via DB, Kafka, Redis.
- **Service Discovery**: K8s services route traffic to pods; FastAPI and backend communicate via internal service names.
