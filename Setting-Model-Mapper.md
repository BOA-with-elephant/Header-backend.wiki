현대 웹 애플리케이션 개발에서 계층 간 데이터 전송은 필수적인 요소다. 
특히 JPA를 사용하는 Spring Boot 프로젝트에서는 데이터베이스와 직접 연결되는 Entity와 클라이언트에게 전송되는 DTO 간의 변환이 빈번하게 발생한다. 
이러한 객체 간 매핑 작업을 수동으로 처리하면 코드의 복잡성이 증가하고 유지보수가 어려워진다. ModelMapper는 이런 문제를 해결해주는 강력한 라이브러리로, 객체 간 자동 매핑을 통해 개발 생산성을 크게 향상시킬 수 있다.

- Entity: 데이터베이스 중심, 영속성 관리
- DTO: 통신 중심, 보안과 성능 최적화
- ModelMapper: 둘 사이의 번거로운 변환 작업을 자동화

우리 프로젝트의 Mapping을 위한 코드는 다음과 같다.
``` java
@Bean
public ModelMapper modelMapper(){
      ModelMapper modelMapper = new ModelMapper();
      modelMapper.getConfiguration()
              .setFieldAccessLevel(
                      org.modelmapper.config.Configuration.AccessLevel.PRIVATE
              )
              .setFieldMatchingEnabled(true);
      return modelMapper;
  }
```

### ModelMapper란?
객체 간 매핑을 자동으로 해주는 라이브러리이다.
``` java
// 수동 매핑 (번거로움)
UserDTO userDTO = new UserDTO();
userDTO.setId(user.getUserCode());
userDTO.setName(user.getUserName());
userDTO.setPhone(user.getUserPhone());

// ModelMapper 사용 (자동)
UserDTO userDTO = modelMapper.map(user, UserDTO.class);
```

### 각 설정 옵션을 알아보자.
**1. setFieldAccessLevel(AccessLevel.PRIVATE)**

`AccessLevel.PRIVATE`으로 설정한다면 private 필드도 접근 할 수 있다.
원래는 일일이 setter을 통해 값을 넣어주어야하지만, 이 설정을 통해 Spring Boot가 private 필드도 접근하여 값을 넣어준다.

``` java
// PRIVATE로 설정하면 private 필드도 접근 가능
public class User {
    private String userName;  // getter/setter 없어도 매핑됨
    private int userCode;
}

// 다른 옵션들
AccessLevel.PUBLIC    // public 필드만
AccessLevel.PROTECTED // protected 이상
AccessLevel.PACKAGE_PRIVATE // package-private 이상
AccessLevel.PRIVATE   // 모든 필드 (권장)
```

**2.setFieldMatcihngEnable(true)**

``` java
// 필드명으로 직접 매핑 허용
public class User {
    private String name;  // ← 이 필드가
}

public class UserDTO {
    private String name;  // ← 이 필드와 자동 매핑
}

// false면 getter/setter 메서드명으로만 매핑
```

**3.setMatchingStrategy(MatchingStrategies.STRICT)**
객체 매칭 전략을 설정하는 옵션이다.
``` java
// STRICT: 완전히 일치하는 것만 매핑
public class User {
    private String userName;
    private String userPhone;
}

public class UserDTO {
    private String userName;    // ✅ 매핑됨 (완전 일치)
    private String name;        // ❌ 매핑 안됨 (다름)
    private String phone;       // ❌ 매핑 안됨 (userPhone과 다름)
}

// 다른 전략들
MatchingStrategies.LOOSE     // 느슨한 매핑 (위험)
MatchingStrategies.STANDARD  // 표준 매핑 (기본값)
MatchingStrategies.STRICT    // 엄격한 매핑 (안전, 권장)
```

**4.setAmbiguityIgnored(false)**
매핑할 객체간 필드이름이 모호하게 다를 때 예외를 발생 시킬지 설정하는 옵션이다.
``` java
// 모호한 매핑 상황
public class User {
    private String firstName;
    private String lastName;
}

public class UserDTO {
    private String name;  // firstName? lastName? → 모호함!
}

// false: 모호한 매핑 시 예외 발생 (안전)
// true: 모호해도 무시하고 매핑 (위험)
```

**5.setSkipNullEnable(true)**

skipNull = true가 유용한 경우:
``` java
// API에서 부분 업데이트할 때
{
  "name": "새로운 이름",    // 이름만 변경
  "phone": null,          // 폰번호는 기존 값 유지하고 싶음
  "email": null           // 이메일도 기존 값 유지하고 싶음
}
```
skipNull = false가 유용한 경우:
``` java
// 전체 데이터를 완전히 교체할 때
{
  "name": "새로운 이름",
  "phone": null,          // 실제로 null로 설정하고 싶음
  "email": null           // 실제로 null로 설정하고 싶음  
}
```

<hr>
📝 작성: 김예람 | 📅 날짜: 2025.07.04
<hr>