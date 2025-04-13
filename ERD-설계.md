[ERD diagram](https://www.erdcloud.com/d/AMK2hyLznSy3L2tjb)


## 테이블 설계에 대한 설명

### 1. **Member**
- **설명**: 사용자 정보를 저장하는 테이블입니다. OAuth를 사용하는 외부 로그인 기반으로 설계되어 있으며, soft delete 처리를 위해 `deleted_at` 컬럼을 사용합니다.
- **컬럼 목록** 


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | BIGINT | PK | 회원 고유 ID |
| nickname | VARCHAR(255) | NOT NULL, UNIQUE | 사용자 닉네임 |
| email | VARCHAR(255) | NULL, UNIQUE | 사용자 이메일 (소셜 로그인용) |
| provider | VARCHAR(50) | NULL | 소셜 로그인 플랫폼 |
| provider_id | VARCHAR(50) | NULL | 소셜 로그인 ID |
| refresh_token | VARCHAR(255) | NULL | 리프레시 토큰 |
| token_expires_at | TIMESTAMP | NULL | 토큰 만료일시 |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() | 생성일 |
| deleted_at | TIMESTAMP | NULL | 소프트 삭제 처리용 |

- **기능적 역할**: 인증/인가의 기반 정보 저장.
- **설계 이유**
  - UNIQUE 제약: `nickname`, `email`은 중복 방지를 위해 UNIQUE 처리.
  - Soft delete: 데이터 복구 및 추적 가능성 고려.

---

### 2. **Project**
- **설명**: 하나의 프로젝트 단위를 표현. 프로젝트 생성자는 `creator_id`를 통해 명시됩니다.
- **컬럼 목록**


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | BIGINT | PK | 프로젝트 고유 ID |
| creator_id | BIGINT | FK (Member) | 생성자 ID |
| title | VARCHAR(255) | NOT NULL | 프로젝트 제목 |
| wiki | TEXT | NOT NULL | 프로젝트 소개 및 위키 내용 |

- **기능적 역할**: 프로젝트 개체 정보 저장
- **설계 이유**
  - `creator_id`는 Member 참조 FK로 프로젝트 생성자 명시.
  - TEXT 타입의 `wiki`: 자유 서술식 문서 구조를 수용.

---

### 3. **ProjectMember**
- 설명: 사용자가 어떤 프로젝트에 참여하는지와 그 역할 정보를 함께 저장
- **컬럼 목록**


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| project_id | BIGINT | FK (Project) | 참여한 프로젝트 |
| member_id | BIGINT | FK (Member) | 참여한 구성원 |
| role | VARCHAR(50) | NOT NULL | 역할 (예: owner, editor 등) |

- **기능적 역할**: Member와 Project 간의 다대다(N:M) 관계를 정의하는 연결(매핑) 테이블 (하나의 멤버가 여러 프로젝트 참여 가능)
- **설계 이유**
  - PK 복합키 설정(project_id + member_id)
  - 추후 역할별 권한 분기 가능성 고려


---

### 4. **Task**
- **설명**: 프로젝트 내에서 정의된 작업(Task) 단위
- **컬럼 목록**


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | BIGINT | PK | 작업 ID |
| project_id | BIGINT | FK | 소속 프로젝트 |
| member_id | BIGINT | FK | 작업 작성자 |
| title | VARCHAR(255) | NOT NULL | 작업 제목 |
| description | TEXT | NULL | 상세 설명 |
| start_date | DATE | NOT NULL | 시작일 |
| end_date | DATE | NOT NULL | 마감일 |
| created_at | TIMESTAMP | NOT NULL | 생성일 |

- **기능적 역할**: 업무 관리의 핵심 개체
- **설계 이유**
  - 날짜 정보는 정렬/검색 최적화를 위해 DATE 타입 선택.
  - `project_id`를 통해 프로젝트 소속 명시.

---

### 5. **Assignee**
- **설명**: Task와 Member 간의 다대다 관계 표현, 한 작업에 여러 담당자를 지정할 수 있습니다.
- **컬럼 목록**


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| task_id | BIGINT | FK | 작업 ID |
| member_id | BIGINT | FK | 담당자 ID |

- **기능적 역할**: 협업 가능한 작업 할당, 하나의 작업에 여러 사용자를 할당하거나, 사용자에게 여러 작업을 할당할 수 있음


- **설계 이유**
  - Task:Member = N:M 관계 모델링
  - 단순 연결 테이블이지만 추후 담당자 상태 등 확장 가능

---

### 6. **Schedule**
- **설명**: 일정 정보를 관리하는 테이블. AI 추천 여부 및 완료 상태를 함께 관리합니다.
- **컬럼 목록**


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | BIGINT | PK | 일정 ID |
| title | VARCHAR(255) | NOT NULL | 일정 제목 |
| description | VARCHAR(255) | NULL | 설명 |
| is_completed | BOOLEAN | NOT NULL DEFAULT false | 완료 여부 |
| is_ai_recommended | BOOLEAN | NOT NULL DEFAULT false | AI 추천 여부 |
| start_time | TIMESTAMP | NOT NULL | 시작 시각 |
| end_time | TIMESTAMP | NOT NULL | 종료 시각 |
| deleted_at | TIMESTAMP | NULL | 소프트 삭제 |

- **기능적 역할**: 프로젝트/개인 일정 관리
- **설계 이유**
  - BOOLEAN 타입의 명확한 상태관리.
  - AI 추천 일정 별도 관리 가능성 고려.

---

### 7. **MemberSchedule**
- **설명**: Member와 Schedule 간 N:M 관계를 정의하는 연결 테이블
- **컬럼 목록**


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| member_id | BIGINT | FK | 사용자 ID |
| schedule_id | BIGINT | FK | 일정 ID |

- **설계 이유**
  - 개인 및 공동 일정 구현 가능
  - Soft delete 도입된 Schedule과 함께 사용 시, 사용자별 필터링 용이

---

### 8. **Notification**
- **설명**: 알림(초대/메시지 등)을 기록하는 테이블
- **컬럼 목록**


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | BIGINT | PK | 알림 ID |
| project_id | BIGINT | FK | 관련 프로젝트 |
| sender_id | BIGINT | FK | 보낸 사람 |
| receiver_id | BIGINT | FK | 받은 사람 |
| message | TEXT | NULL | 메시지 내용 |
| is_read | BOOLEAN | NOT NULL DEFAULT false | 읽음 여부 |
| invite_status | ENUM('pending', 'accepted', 'rejected') | NOT NULL DEFAULT 'pending' | 초대 상태 |
| created_at | TIMESTAMP | NOT NULL | 생성일 |

- **기능적 역할**: 사용자 간 알림/초대 관리
- **설계 이유**
  - ENUM 활용: 초대 상태값 한정
  - sender/receiver FK 명시로 명확한 알림 흐름 파악

---

## **설계 근거 및 확장성**

### 정규화 vs 반정규화
- 대부분의 테이블은 **정규화**에 기반: 데이터 중복을 최소화하고 관계를 명확하게 표현함
- 반정규화는 Notification의 `invite_status` 등 ENUM 사용에서 일부 활용됨 (성능/가독성 고려)

### 인덱스 및 키 구성
- 대부분의 테이블은 단일 PK 사용, 연결 테이블은 복합키 도입 (`ProjectMember`, `Assignee` 등)
- 필요한 FK 관계는 명확히 지정되어 데이터 무결성 확보

### 확장성 고려 요소
- `ProjectMember`, `MemberSchedule`, `Assignee` 등의 테이블은 이후 역할, 상태, 권한 등의 메타 정보 확장을 고려한 구조
- `Notification`은 기본 알림 외에도 커뮤니케이션 중심 기능까지 확대 가능 (예: 멘션, 승인 요청 등)

---