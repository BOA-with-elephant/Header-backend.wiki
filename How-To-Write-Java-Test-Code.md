### 📒 테스트 기본 개념
- 단위 테스트: 하나의 메서드만 테스트
- 통합 테스트: 여러 컴포넌트가 함께 잘 동작되는지 테스트
- Given-When-Then 패턴: 준비-실행-검증 구조로 테스트 작성

### 💛 Service 테스트 작성 방법
**테스트 클래스 기본 구조:**
``` java
@SpringBootTest
@Transactional  // 테스트 후 데이터 롤백
class UserServiceTest {
    
    @Autowired
    private UserService userService;
    
    @Test
    @DisplayName("사용자 생성 테스트")
    void createUserTest() {
        // Given (준비): 테스트 데이터 준비
        UserDto userDto = new UserDto();
        userDto.setName("홍길동");
        userDto.setEmail("hong@test.com");
        
        // When (실행): 실제 메서드 실행
        UserDto result = userService.createUser(userDto);
        
        // Then (검증): 결과 검증
        assertThat(result.getId()).isNotNull();
        assertThat(result.getName()).isEqualTo("홍길동");
        assertThat(result.getEmail()).isEqualTo("hong@test.com");
    }
}
```

### ✏️ 각 CRUD별 테스트 예시
**CREATE 테스트:**

- [ ] 정상 생성되는지 확인
- [ ] 생성된 객체의 ID가 있는지 확인
- [ ] 입력값과 출력값이 일치하는지 확인

**READ 테스트:**

- [ ] 존재하는 ID로 조회 시 정상 반환
- [ ] 존재하지 않는 ID로 조회 시 예외 발생
- [ ] 전체 조회 시 개수 확인

**UPDATE 테스트:**

- [ ] 정상 수정되는지 확인
- [ ] 존재하지 않는 ID 수정 시 예외 발생

**DELETE 테스트:**

- [ ] 정상 삭제되는지 확인
- [ ] 삭제 후 조회 시 예외 발생

### 테스트 데이터 준비 팁
``` java
// 테스트용 데이터 생성 메서드
private UserDto createTestUserDto() {
    UserDto dto = new UserDto();
    dto.setName("테스트유저");
    dto.setEmail("test@example.com");
    return dto;
}

// 여러 테스트에서 공통으로 사용할 사용자 생성
@BeforeEach
void setUp() {
    // 각 테스트 실행 전 공통 데이터 준비
}
```

<hr>
📝 작성: 김예람 | 📅 날짜: 2025.07.04
<hr>