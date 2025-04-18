[ERD diagram](https://www.erdcloud.com/d/Z97Aj4oLE4znxHsyL)


[notion link](https://www.notion.so/ERD-1d8177047bee80bb9679e99594b0027b?pvs=4)

## 테이블 설계에 대한 설명

- 회원 탈퇴 후 재가입을 하려는 기능을 추후 추가할 수도 있으므로 Member 테이블에만 soft delete를 적용하였습니다. Member 테이블과 연관된 테이블을 처리할 때 soft delete 된 데이터가 제외되도록 JPA에서 글로벌 필터와 조건 필터를 사용할 것이고 하드 딜리트 시 의존 관계를 해제하는 등의 처리를 할 것입니다.

- 알림의 상태를 ENUM으로 관리하려고 했지만 VARCHAR이 낫다는 결론에 이르렀습니다.  
`CANCELLED`: 사용자나 시스템이 알람을 취소한 경우  
`EXPIRED`: 처리되지 않고 일정 시간이 지나 만료된 경우  
`FAILED`: 알람 전송 또는 처리 실패  
`SNOOZED`: 잠시 미뤄진 상태  
`READ`: 사용자에 의해 확인된 상태  
`ARCHIVED`: 더 이상 활성 상태가 아닌 오래된 알람  
위와 같은 상태들이 추가될 수 있고, 추후 알림 기능을 확장할 경우를 고려하면 VARCHAR로 관리하는 것이 유리합니다. 사용자로부터 잘못된 값이 입력될 수도 있지만 유연하게 상태를 추가할 수 있으며 확장성이 높습니다.


- Position 테이블을 생성하지 않고, ProjectMember 테이블에 position이라는 컬럼을 추가하려고 했었습니다. 그런데 기본은 드롭다운으로 선택을 하지만 "직접 입력" 버튼을 통해 새로운 포지션을 추가하도록 하자는 의견이 있었습니다. 저희 서비스에서는 사용자가 회의록을 업로드하면 프로젝트를 생성할 때 입력한 포지션을 사용해서 회의록으로부터 업무를 추출합니다. 하지만 사용자가 포지션을 추가하게 하는 것이 꼭 필요한 것인지에 대해서는 고민이 있었습니다. 
  직접 입력을 허용하면 유연성 확보 (특수한 팀 구조에 대한 대응이 가능함), 사용자 주도 경험이 강화된다는 장점이 있습니다. 하지만 사용자의 오타로 인해 데이터 품질이 저하될 수 있고, 관리 복잡성이 증가(중복/오타 대응 필요)할 수 있다는 단점이 있습니다. 무엇보다 업무 추출 정확도가 하락한다는 단점이 있습니다. 포지션명 기준으로 자연어를 분석할 텐데, 다양성은 혼란을 유발할 수 있습니다. 우리의 목표는 일정한 포지션명을 기준으로 AI 업무 추출 정확도를 높이는 것입니다. 따라서 자유 입력 없이 드롭다운으로만 제한하기로 했습니다.

- 프로젝트 멤버의 역할/권한/상태를 나타내는 컬럼을 추가할지에 대한 고려
저희 서비스에서는 프로젝트를 생성한 사람만 프로젝트를 삭제, 프로젝트 수정, 프로젝트 멤버 추가, 삭제, 프로젝트 스케줄 생성이 가능해야 합니다. DB에 role, status 같은 컬럼을 추가해서 관리할지, 아니면 @PreAuthorize나 서비스 로직에서 권한 체크하는 방식으로 할지 고민되었습니다. 현재 저희 서비스에서는 creator_id만 있어도 서비스 로직에서 충분히 처리할 수 있으므로 따로 컬럼을 추가하지 않아도 된다고 생각했습니다.



### 1. **member**
- **설명**: 사용자 정보를 저장하는 테이블입니다. OAuth를 사용하는 외부 로그인 기반으로 설계되어 있으며, soft delete 처리를 위해 `deleted_at` 컬럼을 사용합니다.
- **컬럼 목록** 


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | BIGINT | PK | 회원 고유 ID |
| nickname | VARCHAR(15) | NOT NULL, UNIQUE | 사용자 닉네임 |
| email | VARCHAR(255) | NULL, UNIQUE | 사용자 이메일 (소셜 로그인용) |
| provider | VARCHAR(50) | NULL | 소셜 로그인 플랫폼 |
| provider_id | VARCHAR(50) | NULL | 소셜 로그인 ID |
| refresh_token | VARCHAR(255) | NULL | 리프레시 토큰 |
| token_expires_at | TIMESTAMP | NULL | 토큰 만료일시 |
| file_name | VARCHAR(255) | NOT NULL | S3에 있는 이미지 파일명 |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 생성일 |
| updated_at | TIMESTAMP | NOT NULL, ON UPDATE CURRENT_TIMESTAMP | 수정일 |
| deleted_at | TIMESTAMP | NULL | 소프트 삭제 처리용 |

- **기능적 역할**: 인증/인가를 위한 사용자 정보 보관
- **설계 이유**
  - UNIQUE 제약: `nickname`, `email`은 중복 방지를 위해 UNIQUE 처리.
  - Soft delete: 데이터 복구 및 추적 가능성 고려.

---

### 2. **project**
- **설명**: 하나의 프로젝트 단위를 나타냄. 프로젝트의 기본 정보와 색상 속성을 가짐.
- **컬럼 목록**


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | BIGINT | PK | 프로젝트 ID |
| creator_id | BIGINT | FK (Member) | 프로젝트 생성자 ID |
| title | VARCHAR(15) | NOT NULL | 프로젝트 제목 |
| color | ENUM('FEC178', 'FFDDB4', 'FFB9B4', 'FFD9D7', 'EECAC5') | NOT NULL | 색상 테마 | 
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 생성일 |
| updated_at | TIMESTAMP | NOT NULL, ON UPDATE CURRENT_TIMESTAMP | 수정일 |
| deleted_at | TIMESTAMP | NULL | 소프트 삭제 처리용 |

- **기능적 역할**: 프로젝트 개체 정보 저장
- **설계 이유**
  - `creator_id`는 Member 참조 FK로 프로젝트 생성자 명시.

---

### 3. **project_member**
- 설명: 특정 멤버가 특정 프로젝트에 어떤 포지션으로 소속되는지를 나타내는 매핑 테이블.
- **컬럼 목록**



컬럼명 | 타입 | 제약조건 | 설명
-- | -- | -- | --
id | BIGINT | PK | ID |
project_id | BIGINT | FK | 프로젝트 ID
member_id | BIGINT | FK | 멤버 ID
position | VARCHAR(15) | NOT NULL | 해당 프로젝트 내 포지션
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 생성일 |
| updated_at | TIMESTAMP | NOT NULL, ON UPDATE CURRENT_TIMESTAMP | 수정일 |
| deleted_at | TIMESTAMP | NULL | 소프트 삭제 처리용 |

- **기능적 역할**: Member와 Project 간의 다대다(N:M) 관계를 정의하는 연결(매핑) 테이블 (하나의 멤버가 여러 프로젝트 참여 가능), 프로젝트 소속 멤버 관리, 포지션 정보 매핑
- **설계 이유** 

  - 추후 역할별 권한 분기 가능성 고려


---

### 4. **project_schedule**
- **설명**: **프로젝트 내의 일정 정보**를 관리하는 테이블.
- **컬럼 목록**


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | BIGINT | PK | 팀 스케줄 ID |
| project_id | BIGINT | FK | 스케줄이 소속된 프로젝트 ID |
| creator_id | BIGINT | FK | 작성자 ID |
| title | VARCHAR(255) | NOT NULL | 팀 스케줄 제목 |
| description | TEXT | NULL | 스케줄 상세 설명 |
| start_date | DATE | NOT NULL | 시작일 |
| end_date | DATE | NOT NULL | 마감일 |
| is_completed | BOOLEAN | NOT NULL, DEFAULT FALSE | 완료 여부 |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 생성일 |
| updated_at | TIMESTAMP | NOT NULL, ON UPDATE CURRENT_TIMESTAMP | 수정일 |
| deleted_at | TIMESTAMP | NULL | 소프트 삭제 처리용 |


- **기능적 역할**: 작업 관리 및 일정 배분  
- **설계 이유**
  - 날짜 정보는 정렬/검색 최적화를 위해 DATE 타입 선택.
  - `project_id`를 통해 프로젝트 소속 명시
  - `creator_id` 를 통해 팀 스케줄 작성자(팀을 생성한 유저만 가능하도록 할 것임) 을 나타냄

---

### 5. **assignee**
- **설명**: 프로젝트 스케줄 담당자 테이블. Task와 Member 간 다대다(N:M) 관계를 정의하는 연결 테이블.

- **컬럼 목록**


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | BIGINT | PK | ID |
| project_schedule_id | BIGINT | FK | 작업 ID |
| member_id | BIGINT | FK | 담당자 ID |
| deleted_at | TIMESTAMP | NULL | 소프트 삭제 처리용 |

- **기능적 역할**: 협업 가능한 작업 할당, 하나의 작업에 여러 사용자를 할당하거나, 사용자에게 여러 작업을 할당할 수 있음
- 단순 다대다 매핑 외에도 추후 상태 등 추가 컬럼 확장 고려 가능함


---

### 6. **schedule**
- **설명**: 사용자 개인 일정에 해당하는 일정 정보를 관리하는 테이블. AI 추천 여부 및 완료 상태를 함께 관리합니다.
- **컬럼 목록**


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | BIGINT | PK | 일정 ID |
| member_id | BIGINT | FK | 사용자 ID |
| title | VARCHAR(255) | NOT NULL | 일정 제목 |
| description | VARCHAR(255) | NULL | 설명 |
| is_completed | BOOLEAN | NOT NULL DEFAULT false | 완료 여부 |
| is_ai_recommended | BOOLEAN | NOT NULL DEFAULT false | AI 추천 여부 |
| start_time | TIMESTAMP | NOT NULL | 시작 시각 |
| end_time | TIMESTAMP | NOT NULL | 종료 시각 |
| deleted_at | TIMESTAMP | NULL | 소프트 삭제 |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 생성일 |
| updated_at | TIMESTAMP | NOT NULL, ON UPDATE CURRENT_TIMESTAMP | 수정일 |
| deleted_at | TIMESTAMP | NULL | 소프트 삭제 처리용 |

- **기능적 역할**: 프로젝트/개인 일정 관리
- **설계 이유**
  - BOOLEAN 타입으로 명확한 상태관리.
  - AI 추천 일정 별도 관리, 추후 장기 일정 관리를 AI 챗봇으로 생성 시 필요함.

---


### 7. **Notification**
- **설명**: 사용자 간 초대, 프로젝트 일정 추가 메시지, 변경 메시지 등 알림 정보를 저장
- **컬럼 목록**


| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | BIGINT | PK | 알림 ID |
| sender_id | BIGINT | FK | 보낸 사람 |
| receiver_id | BIGINT | FK | 받은 사람 |
| project_id | BIGINT | FK | 관련 프로젝트 |
| type | VARCHAR(20) | NOT NULL | 알림 종류 |
| message | TEXT | NULL | 메시지 내용 |
| is_read | BOOLEAN | NOT NULL, DEFAULT false | 읽음 여부 |
| invite_status | VARCHAR(20) | NOT NULL, DEFAULT 'PENDING' | 초대 상태 |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 생성일 |
| updated_at | TIMESTAMP | NOT NULL, ON UPDATE CURRENT_TIMESTAMP | 수정일 |
| deleted_at | TIMESTAMP | NULL | 소프트 삭제 처리용 |

- **기능적 역할**: 사용자 간 알림/초대 관리
- **설계 이유** 
  - sender/receiver FK 명시로 명확한 알림 흐름 파악

---

## **설계 근거 및 확장성**
`color`는 상태값이 제한적이고 빈번하게 변하지 않는다는 전제 하에 ENUM 타입으로 관리하였습니다. 

### 정규화 적용
- 정규화를 적용하여 데이터 중복을 최소화하고 관계를 명확하게 표현했습니다.

### 인덱스 및 키 구성 
- 외래키(FK)는 참조 무결성 유지에 중점을 두고자 했습니다.

### 확장성 고려 요소
- `ProjectMember`, `Assignee` 등은 역할, 상태, 권한 등의 메타 정보를 추가하기 용이하도록 설계된 확장 가능한 구조입니다.
- `Notification` 테이블은 단순 알림 외에도 멘션, 승인 요청, 댓글 알림 등 다양한 커뮤니케이션 기능으로 확장될 수 있도록 설계되었습니다.

---