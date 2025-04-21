[ERD diagram](https://www.erdcloud.com/d/Z97Aj4oLE4znxHsyL)


[notion link](https://www.notion.so/ERD-1d8177047bee80bb9679e99594b0027b?pvs=4)
<html><head></head><body><h2><strong>테이블 설계에 대한 설명</strong></h2>
<ul>
<li>
<p>원래는 <strong>회원 탈퇴 후 재가입 기능을 고려해, <code inline="">Member</code> 테이블에만 soft delete를 적용</strong>하고, 나머지 테이블은 hard delete로 처리할 계획이었습니다. <code inline="">Member</code>와 연관된 엔티티들은 soft delete된 데이터를 제외할 수 있도록 <strong>JPA의 글로벌 필터와 조건 필터</strong>, <strong>하드 딜리트 시 의존 관계 해제</strong> 등의 처리를 하려고 했었습니다.<br>
하지만 테이블 간 매핑 관계가 복잡해지고, soft/hard delete가 혼재되며 생기는 부작용이 있을 것으로 생각합니다.<br>
그래서 현재는 <strong>모든 테이블에 soft delete를 일관되게 적용하는 방향</strong>으로 구조를 변경하려고 합니다.</p>
</li>
<li>
<p><strong>ENUM 대신 VARCHAR로 알림 상태를 관리한 이유</strong><br>
초기 설계 단계에서는 알림 상태를 <code inline="">Enum</code>으로 관리하면 타입 안정성이 보장되고 오타나 잘못된 값이 들어가는 실수를 줄일 수 있어 좋아 보였습니다.<br>
하지만 <strong>유지보수, 확장성, 외부 시스템과의 연동의 측면에서</strong> <code inline="">VARCHAR</code> 타입으로 관리하는 것이 더 적절하다고 판단하였습니다.<br>
알림 상태는 추후에 비즈니스 로직과 UX의 변화에 따라 자주 추가/변경될 수 있습니다. Enum은 새로운 상태가 생길 때마다 코드 수정 + 재배포 + 데이터 마이그레이션까지 필요해 업무 속도에 큰 영향을 줍니다.<br>
또한 <code inline="">VARCHAR</code>의 단점을 보완하기 위해 서비스 계층에서 유효성 검사를 통해 처리할 예정입니다.</p>
</li>
<li>
<p><strong>Position 테이블을 생성하지 않고 ProjectMember 테이블에 position 컬럼을 추가하려던 이유</strong><br>
기본은 드롭다운으로 선택을 하지만 "직접 입력" 버튼을 통해 새로운 포지션을 추가하도록 하자는 의견이 있었습니다.<br>
저희 서비스에서는 사용자가 회의록을 업로드하면 프로젝트를 생성할 때 입력한 포지션을 사용해서 회의록으로부터 업무를 추출합니다.<br>
하지만 사용자가 포지션을 추가하게 하는 것이 꼭 필요한 것인지에 대해서는 고민이 있었습니다.<br>
직접 입력을 허용하면 유연성 확보(특수한 팀 구조에 대한 대응이 가능함), 사용자 주도 경험이 강화된다는 장점이 있습니다.<br>
하지만 사용자의 오타로 인해 데이터 품질이 저하될 수 있고, 관리 복잡성이 증가(중복/오타 대응 필요)할 수 있다는 단점이 있습니다.<br>
무엇보다 <strong>업무 추출 정확도가 하락</strong>한다는 단점이 있습니다.<br>
저희 목표는 일정한 포지션명을 기준으로 AI 업무 추출 정확도를 높이는 것이므로 자유 입력 없이 드롭다운으로만 제한하기로 했습니다.</p>
</li>
<li>
<p><strong>프로젝트 멤버의 역할/권한/상태를 나타내는 컬럼을 추가할지에 대한 고려</strong><br>
저희 서비스에서는 프로젝트를 생성한 사람만 프로젝트를 삭제, 프로젝트 수정, 프로젝트 멤버 추가, 삭제, 프로젝트 스케줄 생성이 가능해야 합니다.<br>
DB에 <code inline="">role</code>, <code inline="">status</code> 같은 컬럼을 추가해서 관리할지, 아니면 <code inline="">@PreAuthorize</code>나 서비스 로직에서 권한을 체크하는 방식으로 할지 고민되었습니다.<br>
현재 저희 서비스에서는 <code inline="">creator_id</code>만 있어도 서비스 로직에서 충분히 처리할 수 있으므로 따로 컬럼을 추가하지 않아도 된다고 생각했습니다.</p>
</li>
</ul>
<hr>
<h2><strong>공통 설계 정책</strong></h2>
<ul>
<li>
<p><strong>삭제 정책</strong>: 모든 테이블에 <code inline="">deleted_at</code> 컬럼을 추가하여 <strong>soft delete</strong>를 일관되게 적용합니다.</p>
</li>
<li>
<p><strong>기본키 정책</strong>: 모든 테이블의 기본키는 <code inline="">BIGINT</code> 타입의 <code inline="">id</code>이며, <code inline="">AUTO_INCREMENT</code>가 부여됩니다.</p>
</li>
<li>
<p><strong>타임스탬프</strong>: <code inline="">created_at</code>, <code inline="">updated_at</code>을 통해 생성/수정 이력을 관리하며, <code inline="">updated_at</code>은 <code inline="">ON UPDATE CURRENT_TIMESTAMP</code>를 사용합니다.</p>
</li>
<li>
<p><strong>외래키 관계(FK)</strong>: 명확한 참조 관계를 정의하여 무결성을 확보합니다.</p>
</li>
</ul>
<hr>
<h2>1. <strong>member</strong></h2>
<ul>
<li>
<p><strong>설명</strong>: 사용자 정보를 저장하는 테이블로, 소셜 로그인(OAuth) 기반입니다.</p>
</li>
</ul>

컬럼명 | 타입 | 제약조건 | 설명
-- | -- | -- | --
id | BIGINT | PK | 회원 고유 ID
nickname | VARCHAR(15) | NOT NULL, UNIQUE | 사용자 닉네임
email | VARCHAR(255) | UNIQUE | 사용자 이메일
provider | VARCHAR(50) |   | OAuth 제공자 (예: kakao, google)
provider_id | VARCHAR(50) |   | OAuth 제공자 ID
file_name | TEXT | NOT NULL | 프로필 이미지 파일명 (S3)
created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 생성일시
updated_at | TIMESTAMP | NOT NULL, ON UPDATE CURRENT_TIMESTAMP | 수정일시
deleted_at | TIMESTAMP | NULL | 소프트 삭제 시각

### 2. project
**설명**: 프로젝트 기본 정보


| 컬럼명 | 타입 | 제약조건 | 설명
| -- | -- | -- | --
id | BIGINT | PK | 프로젝트 ID
creator_id | BIGINT | FK → member(id) | 프로젝트 생성자
title | VARCHAR(15) | NOT NULL | 프로젝트 제목
color | VARCHAR(15) | NOT NULL | 색상 테마
created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 생성일
updated_at | TIMESTAMP | NOT NULL, ON UPDATE CURRENT_TIMESTAMP | 수정일
deleted_at | TIMESTAMP | NULL | 소프트 삭제용

### 3. project_member
**설명** : 프로젝트에 참여한 사용자와 포지션 정보 매핑


| 컬럼명 | 타입 | 제약조건 | 설명 |
| -- | -- | -- | --
| id | BIGINT | PK | 매핑 ID |
project_id | BIGINT | FK → project(id) | 프로젝트 ID |
member_id | BIGINT | FK → member(id) | 멤버 ID |
position | VARCHAR(15) | NOT NULL | 포지션 (드롭다운 선택) |
created_at | TIMESTAMP | NOT NULL | 생성일 |
updated_at | TIMESTAMP | NOT NULL | 수정일 |
deleted_at | TIMESTAMP | NULL | 소프트 삭제 |
 
<ul>
<li>설명: 특정 멤버가 특정 프로젝트에 어떤 포지션으로 소속되는지를 나타내는 매핑 테이블.</li>
<li><strong>기능적 역할</strong>: Member와 Project 간의 다대다(N:M) 관계를 정의하는 연결(매핑) 테이블 (하나의 멤버가 여러 프로젝트 참여 가능), 프로젝트 소속 멤버 관리, 포지션 정보 매핑</li>
<li><strong>설계 이유</strong>
<ul>
<li>추후 역할별 권한 분기 가능성 고려</li>
</ul>
</li>
</ul>
<hr>

## 4. plan

**설명**: 개인이 생성한 플랜 정보

| 컬럼명        | 타입        | 제약조건                         | 설명         |
|---------------|-------------|----------------------------------|--------------|
| id            | BIGINT      | PK                               | 플랜 ID      |
| member_id     | BIGINT      | FK → member(id)                  | 작성자       |
| title         | VARCHAR(100)| NOT NULL                         | 제목         |
| type          | VARCHAR(20) | NOT NULL                         | 분류 (예: 공부, 운동 등) |
| start_date    | DATE        | NOT NULL                         | 시작 날짜    |
| end_date      | DATE        | NOT NULL                         | 종료 날짜    |
| visibility    | VARCHAR(20) | NOT NULL, DEFAULT 'PRIVATE'      | 공개 여부    |
| created_at    | TIMESTAMP   | NOT NULL                         | 생성일       |
| updated_at    | TIMESTAMP   | NOT NULL                         | 수정일       |
| deleted_at    | TIMESTAMP   | NULL                             | 삭제일시     |

---

## 5. plan_clone

**설명**: 플랜 복제 기록 관리

| 컬럼명          | 타입      | 제약조건                    | 설명             |
|-----------------|-----------|-----------------------------|------------------|
| id              | BIGINT    | PK                          | 복제 ID          |
| original_plan_id| BIGINT    | FK → plan(id)               | 원본 플랜        |
| cloned_plan_id  | BIGINT    | FK → plan(id)               | 복제된 플랜      |
| cloner_id       | BIGINT    | FK → member(id)             | 복제한 사용자    |
| cloned_at       | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 복제 시각 |

---

## 6. plan_comment

**설명**: 플랜에 작성된 댓글

| 컬럼명     | 타입      | 제약조건             | 설명       |
|------------|-----------|----------------------|------------|
| id         | BIGINT    | PK                   | 댓글 ID    |
| plan_id    | BIGINT    | FK → plan(id)        | 대상 플랜  |
| member_id  | BIGINT    | FK → member(id)      | 작성자     |
| content    | TEXT      | NOT NULL             | 댓글 내용  |
| created_at | TIMESTAMP | NOT NULL             | 작성 시각  |
| deleted_at | TIMESTAMP | NULL                 | 삭제 시각  |

---

## 7. notification_template

**설명**: 알림 메시지 템플릿

| 컬럼명   | 타입      | 제약조건             | 설명                   |
|----------|-----------|----------------------|------------------------|
| id       | BIGINT    | PK                   | 템플릿 ID              |
| type     | VARCHAR(20)| NOT NULL, UNIQUE     | 유형 (예: PROJECT_INVITE) |
| template | TEXT      | NOT NULL             | 템플릿 메시지          |
| created_at | TIMESTAMP | NOT NULL           | 생성 시각              |

---

## 8. notification

**설명**: 유저 간 알림 메시지 기록 (초대, 일정 추가/변경 등)

| 컬럼명        | 타입      | 제약조건                      | 설명                   |
|----------------|-----------|-------------------------------|------------------------|
| id             | BIGINT    | PK                            | 알림 ID                |
| sender_id      | BIGINT    | FK → member(id)               | 발신자                 |
| receiver_id    | BIGINT    | FK → member(id)               | 수신자                 |
| project_id     | BIGINT    | FK → project(id)              | 관련 프로젝트          |
| template_id    | BIGINT    | FK → notification_template(id)| 알림 유형              |
| payload        | JSON      | NULL                          | 커스터마이징 데이터    |
| is_read        | BOOLEAN   | NOT NULL, DEFAULT false       | 읽음 여부              |
| invite_status  | VARCHAR(20)| NOT NULL, DEFAULT 'PENDING'  | 초대 상태              |
| created_at     | TIMESTAMP | NOT NULL                      | 생성일                 |
| updated_at     | TIMESTAMP | NOT NULL                      | 수정일                 |
| deleted_at     | TIMESTAMP | NULL                          | 소프트 삭제            |

---

## 9. schedule

**설명**: 개인 플랜 하위의 일정 정보

| 컬럼명          | 타입        | 제약조건                    | 설명                 |
|------------------|-------------|-----------------------------|----------------------|
| id               | BIGINT      | PK                          | 일정 ID              |
| member_id        | BIGINT      | FK → member(id)             | 작성자               |
| plan_id          | BIGINT      | FK → plan(id)               | 연관 플랜            |
| title            | VARCHAR(255)| NOT NULL                    | 제목                 |
| description      | VARCHAR(255)| NULL                        | 설명                 |
| is_completed     | BOOLEAN     | NOT NULL, DEFAULT false     | 완료 여부            |
| is_ai_recommended| BOOLEAN     | NOT NULL, DEFAULT false     | AI 추천 여부         |
| start_time       | TIMESTAMP   | NOT NULL                    | 시작 시각            |
| end_time         | TIMESTAMP   | NOT NULL                    | 종료 시각            |
| created_at       | TIMESTAMP   | NOT NULL                    | 생성일               |
| updated_at       | TIMESTAMP   | NOT NULL                    | 수정일               |
| deleted_at       | TIMESTAMP   | NULL                        | 소프트 삭제          |

**설계 이유**
- BOOLEAN 타입으로 명확한 상태 관리.
- AI 추천 일정 별도 관리 (AI 챗봇을 통한 장기 일정 생성에 필요).

---

## 10. project_schedule

**설명**: 프로젝트에 소속된 스케줄 정보

| 컬럼명      | 타입        | 제약조건                   | 설명                 |
|-------------|-------------|----------------------------|----------------------|
| id          | BIGINT      | PK                         | 프로젝트 스케줄 ID   |
| project_id  | BIGINT      | FK → project(id)           | 소속 프로젝트        |
| creator_id  | BIGINT      | FK → member(id)            | 작성자               |
| title       | VARCHAR(255)| NOT NULL                   | 제목                 |
| description | TEXT        | NULL                       | 상세 내용            |
| start_time  | TIMESTAMP   | NOT NULL                   | 시작 시각            |
| end_time    | TIMESTAMP   | NOT NULL                   | 종료 시각            |
| is_completed| BOOLEAN     | NOT NULL, DEFAULT false    | 완료 여부            |
| created_at  | TIMESTAMP   | NOT NULL                   | 생성일               |
| updated_at  | TIMESTAMP   | NOT NULL                   | 수정일               |
| deleted_at  | TIMESTAMP   | NULL                       | 소프트 삭제          |

- `creator_id`를 통해 팀 스케줄 작성자(팀 생성자만 가능)를 나타냄

---

## 11. assignee

**설명**: 프로젝트 스케줄에 배정된 멤버 테이블

| 컬럼명              | 타입      | 제약조건                  | 설명                         |
|---------------------|-----------|---------------------------|------------------------------|
| id                  | BIGINT    | PK                        | ID                           |
| project_schedule_id | BIGINT    | FK → project_schedule(id) | 프로젝트 일정                |
| member_id           | BIGINT    | FK → member(id)           | 배정된 사용자                |
| deleted_at          | TIMESTAMP | NULL                      | 소프트 삭제                  |

**기능적 역할**
- 협업 가능한 작업 할당 (하나의 작업에 여러 사용자 할당 가능)
- 추후 상태 등 추가 컬럼 확장 고려 가능

---

## 12. refresh_token

**설명**: 로그인 유지용 리프레시 토큰 저장 테이블

| 컬럼명        | 타입        | 제약조건             | 설명         |
|---------------|-------------|----------------------|--------------|
| id            | BIGINT      | PK                   | ID           |
| member_id     | BIGINT      | FK → member(id)      | 사용자 ID    |
| refresh_token | VARCHAR(255)| NOT NULL             | 토큰 값      |
| token_expires_at | TIMESTAMP | NOT NULL            | 만료 시각    |
| created_at    | TIMESTAMP   | NOT NULL             | 생성 시각    |

---

## 정규화 적용
- 정규화를 적용하여 데이터 중복을 최소화하고 관계를 명확하게 표현했습니다.

## 인덱스 및 키 구성
- 외래키(FK)는 참조 무결성 유지에 중점을 두고자 했습니다.

## 확장성 고려 요소
- `project_member`, `assignee` 등은 역할, 상태, 권한 등의 메타 정보를 추가하기 용이하도록 설계된 확장 가능한 구조입니다.
- `notification` 테이블은 단순 알림 외에도 멘션, 승인 요청, 댓글 알림 등 다양한 커뮤니케이션 기능으로 확장될 수 있도록 설계되었습니다.
