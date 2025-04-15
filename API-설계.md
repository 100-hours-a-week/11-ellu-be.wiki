[API 설계 sheet](https://docs.google.com/spreadsheets/d/1tD02BrIi5v7JpTq7oWNwFMDM1Tlr5KG1xWk3RQWLUSo/edit?gid=1878554884#gid=1878554884)  

[REST API Best Practice 문서](https://medium.com/@hojeongkim23/best-practices-for-rest-api-design-aaeb8f22a586)


[Swagger/OpenAPI 문서]()

### 각 엔드포인트의 설계 근거

 
-`GET /notifications`  
`GET /notifications`는 Access Token 기반 인증을 필요로 하고 로그인한 사용자가 받은 알림 목록을 조회하는 api endpoint입니다. 알림은 프로젝트 초대 이벤트를 기반으로 생성됩니다. 클라이언트는 알림을 페이징 및 필터링하여 사용자에게 보여줄 수 있습니다.


#### 사용 시나리오
사용자는 협업 프로젝트에 참여 중이며, 다른 멤버가 프로젝트에 사용자를 초대했을 때 알림을 수신합니다.

#### 페이징 & 정렬
사용자가 오랜 시간 동안 알림을 쌓아둘 수 있으므로 무한스크롤 혹은 리스트 뷰를 고려해 LIMIT, OFFSET을 활용한 페이징 처리를 할 예정입니다.

기본 정렬은 최신순(created_at DESC) 으로 합니다.

#### 유연한 필터링
사용자가 UX 상에서 다음과 같은 필터링이 가능해야 하므로 설계에 포함하고자 합니다.

읽지 않은 알림만 보기 (is_read=false)

초대 상태별 보기 (invite_status=pending)

#### 트랜잭션 및 데이터 일관성 관련 고려사항
이 API는 조회 API이므로 쓰기/변경 없이 읽기 전용입니다. 조회 시에는 soft delete나 is_read 컬럼을 통해 논리적 상태 기반으로 필터링합니다.

하지만 알림 생성(초대 발생 시)은 알림 생성 → 관련 리소스와 함께 트랜잭션 처리가 필요하고, 이는 별도 POST /notifications 등에서 처리됩니다.

#### N+1 문제 방지
리스트에 sender, project 정보도 함께 보여야 하므로 JOIN으로 데이터를 한 번에 가져와 성능 최적화할 예정입니다. 클라이언트는 추가 요청 없이 유저닉네임, 프로젝트명을 바로 표시할 수 있게 할 예정입니다.

