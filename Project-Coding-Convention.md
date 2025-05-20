<blockquote>

**Google Java Style Guide**를 기반으로 하되, **스프링 부트 아키텍처에 특화된 구조, DTO 설계, 코드 스타일, 성능 고려사항** 등을 모두 반영한 **포괄적인 코드 컨벤션 문서입니다.**

목적: 일관성을 유지하여 코드 유지보수 시 가독성을 높이고자 합니다.

<p> 띄어쓰기 등의 형식은 Google Java Style Guide를 기반으로 하며, 스프링 부트 아키텍처 및 Java 백엔드 개발 시의 실용성과 성능, 유지보수성을 함께 고려합니다.</p>
</blockquote>

<h2>1. 프로젝트 디렉토리 구조</h2>

```
src/
└── main/
    ├── java/
    │   └── com.example.project/
    │       ├── config/           # 설정 관련 클래스
    │       ├── domain/           # JPA Entity (도메인 객체)
    │       ├── dto/              # 요청/응답 DTO
    │       ├── repository/       # JPA Repository 인터페이스
    │       ├── service/          # 비즈니스 로직
    │       ├── controller/       # REST API 컨트롤러
    │       ├── exception/        # 커스텀 예외 처리
    │       └── common/           # 유틸리티, 공통 상수 등
    └── resources/
        ├── application.yml       # 환경 설정
        └── static/, templates/   # 웹 리소스 (필요 시)

```

---

## 2. 클래스 설계 원칙

### DTO (Data Transfer Object)

- 요청/응답 DTO는 **불변(immutable) 객체**로 정의
- Java 16+ 사용 시 `record` 사용 권장
    
    예외적으로 Jackson 등에서 문제가 생기거나 복잡한 객체 매핑이 필요할 경우 `@Builder` 적용 가능
    

### 예시

```java
public record UserResponseDto(
    Long id,
    String username,
    String email
) {}

```

### 불변 객체를 위해 `record`를 사용하지 못할 경우

```java
@Getter
@Builder
@AllArgsConstructor
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class UserRequestDto {
    private String username;
    private String password;
}

```

- DTO에 **setter 절대 사용 금지**
- 필요한 경우 `@JsonCreator`, `@JsonProperty`를 활용하여 생성자 기반 직렬화

---

## 3. 코드 스타일

- 전체 스타일은 [[Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)](https://google.github.io/styleguide/javaguide.html)를 따름
- 주요 예외사항:

| 항목 | 기준 |
| --- | --- |
| 클래스 명명 | `UpperCamelCase` |
| 변수 및 메서드 명 | `lowerCamelCase` |
| 상수 | `UPPER_SNAKE_CASE` |
| `@Override` | 반드시 명시 |
| 람다식 사용 | Stream, 단일 람다 권장 |
| --- | --- |




## 4. JPA Entity

- 무분별한 양방향 매핑 지양
- 모든 필드는 `private` + 접근은 getter
- 생성자 통한 불변성 보장
- `@Builder`, `@NoArgsConstructor(access = PROTECTED)` 사용

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class User {

    @Id
    @GeneratedValue
    private Long id;

    private String username;

    private String email;

    @Builder
    public User(String username, String email) {
        this.username = username;
        this.email = email;
    }
}

```

---

## 5. Controller 계층

- REST API만 제공하며, `@RestController` 사용
- URI는 **명사 기반** + HTTP 메서드로 행위 구분
- `@RequestMapping`, `@GetMapping` 등 명확하게 작성
- 유효성 검증은 `@Valid` + `@Validated`

```java
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    @PostMapping
    public ResponseEntity<UserResponseDto> createUser(
        @Valid @RequestBody UserRequestDto dto
    ) {
        return ResponseEntity.ok(userService.create(dto));
    }
}

```

---

## 6. Service 계층

- 트랜잭션 관리
- 핵심 비즈니스 로직 담당
- 응답은 DTO 또는 ID 반환
- 가능한 한 **의존성은 final 필드로만 주입**

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class UserService {

    private final UserRepository userRepository;

    @Transactional
    public UserResponseDto create(UserRequestDto dto) {
        User user = userRepository.save(User.builder()
            .username(dto.getUsername())
            .email(dto.getEmail())
            .build());
        return new UserResponseDto(user.getId(), user.getUsername(), user.getEmail());
    }
}

```

---

## 7. 금지 사항

| 항목 | 설명 |
| --- | --- |
| Entity에 DTO 변환 메서드 포함 | **금지** – 서비스에서 변환 담당 |
| Setter 사용 | DTO, Entity 모두에서 **금지** |
| 공용 유틸리티에서 상태 저장 | **금지** – thread-safe 보장 안 됨 |
| 직접적인 `new ObjectMapper()` | **금지** – Jackson bean 주입 사용 |

---

## 8. 성능 및 최적화 컨벤션

- **N+1 문제 방지**: `fetch join`, `@EntityGraph` 적극 사용
- **DTO Projection**: Entity 반환 대신 DTO로 JPQL 쿼리
- **Lazy Loading 기본**: 즉시 로딩은 특별한 경우에만
- **빈 등록은 최소화**: `@Component` 사용 시 신중히
- **Lombok**: 필요 최소한 사용, 특히 `@Data`는 사용 금지

---

## 9. 테스트

- 테스트 클래스는 `src/test/java` 하위 동일한 패키지
- 테스트 이름은 `클래스명Test`
- 단위 테스트는 `Mockito`, 통합 테스트는 `@SpringBootTest`
- 네이밍 컨벤션: `methodName_StateUnderTest_ExpectedBehavior`

```java
@Test
void createUser_WithValidInput_ReturnsSavedUser() {
    // Given, When, Then 구조 유지
}

```


# Design Rationales


### 1. DTO는 가능한 `record` 사용 (Java 16+)

* DTO는 순수하게 데이터를 전달하는 용도이며, **불변성(immutable)** 이 중요한 객체입니다.
* `record`는 생성자, getter, equals, hashCode, toString을 자동 생성해 **보일러플레이트를 줄이고 안정성**을 높입니다.
* 단, Jackson 등의 라이브러리와의 호환성 이슈 시에는 `@Builder`를 사용한 class 기반 정의 허용.

---

### 2. DTO에 `setter` 금지, 생성자 기반 직렬화 권장

* setter 사용은 객체의 상태를 외부에서 마음대로 변경 가능하게 하여, **예측 불가능한 동작**을 초래합니다.
* 생성자 기반 매핑(`@JsonCreator`, `@JsonProperty`)을 통해 **불변 객체로서의 안정성** 확보.
* DTO는 **읽기 전용, 검증된 데이터의 컨테이너**로 작동해야 합니다.

---

### 3. Entity의 무분별한 양방향 매핑 지양

* 양방향 매핑은 순환 참조, 무한 로딩, N+1 문제 등의 **복잡성과 위험**을 유발합니다.
* 기본 원칙은 **단방향 매핑 유지**이며, 정말 필요한 경우에만 `mappedBy` 사용.
* Jackson 직렬화 시 무한 루프 방지를 위해 구조적으로 양방향 관계 자체를 회피.

---

### 4. Entity 필드는 `private`, 접근은 `getter`만

* 도메인 객체의 캡슐화를 통해 **상태 변경의 의도를 명확히** 해야 합니다.
* 외부에서 필드 직접 변경 방지 → 객체 일관성 유지

---

### 5. Entity는 `@Builder` + `@NoArgsConstructor(access = PROTECTED)` 사용

* 생성자 주입을 통한 **불완전 객체 생성을 방지**합니다.
* Builder는 필드가 많을 때 생성자보다 **가독성**이 높고, **유연한 객체 생성**을 제공합니다.
* JPA 요구사항으로 인해 기본 생성자는 필수이지만, 외부 생성은 막기 위해 `PROTECTED` 제한자 사용.

---

### 6. Controller: 입력값 검증은 `@Valid` / `@Validated` 사용

* 요청 DTO에 대한 자동 유효성 검사로 **비즈니스 로직을 오염시키지 않음**.
* 실수로 유효하지 않은 값이 서비스 계층까지 흘러들어가는 것을 방지.
* 예외 발생 시 글로벌 에러 핸들러(`@ControllerAdvice`)로 일괄 처리 가능.

---

### 7. Service 계층 의존성은 `final` 필드 + 생성자 주입만 허용

* 의존성은 객체 생성 시 반드시 주입되어야 하며, **불변성 유지로 객체 신뢰성 확보**.
* 컴파일 타임에서 주입 누락 여부 확인 가능 → 유지보수 용이
* 테스트 시 Mock 객체 주입이 쉬워짐

---

### 8. Entity 직접 반환 금지, DTO Projection 사용 권장

* Entity 반환 시 불필요한 데이터 로딩, 지연 로딩 트리거, dirty checking 위험 등 부작용이 존재.
* 조회 목적이라면 필요한 필드만 담은 DTO로 반환하는 것이 **성능, 안전성 모두에 이점**.
* 기본은 JPQL DTO Projection, 복잡할 경우 QueryDSL / Native Query 고려.

---

### 9. JPA 기본 로딩 전략은 Lazy, EAGER는 제한적으로

* Lazy 로딩을 통해 **실제로 필요한 시점에만 연관 데이터 조회**.
* EAGER는 무조건 모든 연관 객체를 로딩해 **쿼리 폭발, 성능 저하** 위험.
* 필요 시 명시적으로 fetch join 사용하여 제어 가능하도록 설계.

---

### 10. Lombok은 최소한만 사용, `@Data` 금지

* `@Data`는 setter, equals, hashCode, toString 등을 무차별적으로 생성하여 **객체의 의도를 흐림**.
* 엔티티, DTO에 모두 사용 시 **예상치 못한 버그, 순환 참조** 등의 위험 증가.
* 대신 명확한 의도가 드러나는 `@Getter`, `@Builder`, `@RequiredArgsConstructor` 등을 선별적으로 사용.

