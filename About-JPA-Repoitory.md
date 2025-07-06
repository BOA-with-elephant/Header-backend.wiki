Spring JPA에서는 여러 종류의 **Repository Interface**를 제공해주는데,
각각 어떤 차이가 있고 성능 면에서 고려 해야 할 부분이 있는지 궁금해서 알아보게 되었다.

## Repository 계층구조
``` plaintext
Repository (기본 인터페이스)
└── CrudRepository (기본 CRUD)
    └── PagingAndSortingRepository (페이징 + 정렬)
        └── JpaRepository (JPA 특화 기능)
```

## 각 Repository 특징
### 1.CrudRepository
- **가장 기본적인 CRUD 기능만** 제공해준다.
- 메모리 효율적(필요한 기능만 상속 받기 때문)
``` java
// 제공하는 메서드들
save(S entity)
findById(ID id)
findAll()
deleteById(ID id)
count()
existsById(ID id)
```

### 2.PagingAndSortingRepository
- CrudRepository + **페이징/정렬** 기능
```java
// CrudRepository + 추가 메서드들
findAll(Sort sort)           // 정렬
findAll(Pageable pageable)   // 페이징
```

### 3.JpaRepository
- 가장 많은 기능 제공
- JPA 특화 기능들 포함
```java
// 위의 모든 기능 + JPA 특화 메서드들
saveAndFlush(S entity)       // 즉시 DB 반영
flush()                      // 영속성 컨텍스트 플러시
deleteInBatch(Iterable<T> entities)  // 배치 삭제
getOne(ID id)               // 지연 로딩 프록시 반환
```

알아본 결과 사용하지 않는 메서드는 메모리에 로딩 되지 않고, 필요할 때만 호출되므로 오버헤드도 적기 때문에 성능 걱정을 할 필요가 없다고 생각되었다.

<hr>
📝 작성: 김예람 | 📅 날짜: 2025.07.06
<hr>