### 🤔 백엔드 예외 처리 사고 과정
**1단계: 어떤 상황에서 예외가 발생할까?**
- 존재하지 않는 데이터 조회
- 중복된 데이터 생성(이메일 중복 등)
- 잘못된 입력값 (null, 빈 문자열 등)
- 데이터베이스 연결 오류

**2단계: 사용자에게 어떤 메세지를 보여줄까?**
- 기술적인 에러 메세지 X
- 사용자가 이해할 수 있는 친근한 메세지 O

### 커스텀 예외 클래스 설계
**도메인별 예외 생성**
``` java
// 기본 비즈니스 예외
public class BusinessException extends RuntimeException {
    public BusinessException(String message) {
        super(message);
    }
}

// 구체적인 예외들
public class UserNotFoundException extends BusinessException {
    public UserNotFoundException() {
        super("사용자를 찾을 수 없습니다.");
    }
}

public class DuplicateEmailException extends BusinessException {
    public DuplicateEmailException() {
        super("이미 사용 중인 이메일입니다.");
    }
}
```

### Service에서 예외 처리 패턴
**조회 메서드:**
``` java
public UserDto getUserById(Long id) {
    User user = userRepository.findById(id)
        .orElseThrow(() -> new UserNotFoundException());
    return modelMapper.map(user, UserDto.class);
}
```

**생성 메서드:**
``` java
public UserDto createUser(UserDto userDto) {
    // 중복 체크
    if (userRepository.existsByEmail(userDto.getEmail())) {
        throw new DuplicateEmailException();
    }
    
    User user = modelMapper.map(userDto, User.class);
    User savedUser = userRepository.save(user);
    return modelMapper.map(savedUser, UserDto.class);
}
```

### 예외처리 베스트 프랙티스
**1. 빠른 실패 (Fail Fast)**
잘못된 상황을 빨리 감지하고 예외 발생
메서드 시작 부분에서 유효성 검사

**2. 의미있는 예외 메시지**

사용자가 이해할 수 있는 메시지
해결 방법 힌트 제공

**3.예외 계층 구조**
``` plaintext
Exception
└── RuntimeException
    └── BusinessException (우리가 만든 기본 예외)
        ├── UserNotFoundException
        ├── DuplicateEmailException
        └── InvalidInputException
```

**4.로그 남기기**
``` java
@Slf4j  // Lombok 어노테이션
@Service
public class UserService {
    
    public UserDto getUserById(Long id) {
        log.info("사용자 조회 시작: id={}", id);
        
        User user = userRepository.findById(id)
            .orElseThrow(() -> {
                log.warn("사용자 조회 실패: id={}", id);
                return new UserNotFoundException();
            });
            
        log.info("사용자 조회 성공: id={}, name={}", user.getId(), user.getName());
        return modelMapper.map(user, UserDto.class);
    }
}
```

### ✏️ 초보자를 위한 예외 처리 순서
1. 일단 RuntimeException으로 시작
2. 자주 발생하는 예외부터 커스텀 예외로 만들기
3. 로그 추가해서 디버깅 쉽게 만들기
4. 나중에 GlobalExceptionHandler로 통합 관리

<hr>
📝 작성: 김예람 | 📅 날짜: 2025.07.04 | 🔄 수정: 김예람 (2025.07.04)
<hr>