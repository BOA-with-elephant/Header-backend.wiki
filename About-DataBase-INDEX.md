`tbl_shop_msg_history`테이블을 재 설계할 때, `tbl_msg_send_batch` 테이블도 추가하게 되었는데
`tbl_msg_send_batch` 테이블을 이용해 단체 메세지를 보냈을 경우 여러 사람에게 보낸 같은 메세지를 history로 보여주는 것이 아니라. 
batch_code(pk)로 `tbl_shop_msg_history`를 조회했을 때 수신자를 조회함으로써 기존 `tbl_shop_msg_history`만 있던 db 설계보다 shop_code로 조회 시 시간 단축을 할 수 있도록 수정하였다. 
또한 여러 숍이 있을 경우 `tbl_msg_send_batch`를 shop_code로 조회 시 모든 라인을 스캔하게 된다. 
이를 개선하기 위해서 INDEX를 이용해 로그 시간 복잡도로 낮출 수 있다.

## INDEX란?
데이터베이스에서 빠른 검색을 위한 별도의 정렬된 구조. 책의 색인(목차)과 비슷한 개념.
```sql
-- INDEX 없이
SELECT * FROM TBL_MSG_SEND_BATCH WHERE SHOP_CODE = 1;
-- 전체 테이블을 처음부터 끝까지 스캔 (Full Table Scan)

-- INDEX 있으면
CREATE INDEX idx_shop_code ON TBL_MSG_SEND_BATCH(SHOP_CODE);
SELECT * FROM TBL_MSG_SEND_BATCH WHERE SHOP_CODE = 1;
-- INDEX를 통해 바로 해당 데이터 위치로 이동
```

## INDEX의 동작 원리
### 책의 목차와 비교
``` plaintext
📖 책 (테이블)
├── 1페이지: 내용A
├── 2페이지: 내용B  
├── 3페이지: 내용C
└── ...

📋 색인 (INDEX)
├── A → 1페이지
├── B → 2페이지  
├── C → 3페이지
└── ...
```
### 데이터베이스에서
``` sql
-- 원본 테이블 (TBL_MSG_SEND_BATCH)
BATCH_CODE | SHOP_CODE | SEND_DATE
1          | 3         | 2024-01-01
2          | 1         | 2024-01-02  
3          | 2         | 2024-01-03
4          | 1         | 2024-01-04

-- SHOP_CODE INDEX 구조
SHOP_CODE | ROW_POINTER
1         | [2번째 행, 4번째 행]
2         | [3번째 행]
3         | [1번째 행]
```
## INDEX의 장점
✅ **1.검색 속도 향상(가장 큰 장점)**
``` sql
-- 100만 건 데이터에서 특정 샵 코드 검색
-- INDEX 없음: 100만 건 모두 확인 (최악의 경우)
-- INDEX 있음: 로그 시간 복잡도 O(log n) - 약 20번 정도만 확인
```
✅ **2.WHERE절 성능 향상**
``` sql
-- 이런 쿼리들이 빨라짐
SELECT * FROM TBL_MSG_SEND_BATCH WHERE SHOP_CODE = 1;
SELECT * FROM TBL_MSG_SEND_BATCH WHERE SEND_DATE = '2024-01-01';
SELECT * FROM TBL_MSG_SEND_BATCH WHERE SHOP_CODE = 1 AND SEND_DATE = '2024-01-01';
```
✅ **3.ORDER BY 성능 향상**
``` sql
-- INDEX가 이미 정렬되어 있어서 빠름
SELECT * FROM TBL_MSG_SEND_BATCH ORDER BY SHOP_CODE;
SELECT * FROM TBL_MSG_SEND_BATCH ORDER BY SEND_DATE DESC;
```
✅ **4. JOIN 성능 향상**
``` sql
-- 두 테이블을 연결할 때 빠름
SELECT b.*, h.* 
FROM TBL_MSG_SEND_BATCH b
JOIN TBL_MSG_HISTORY h ON b.BATCH_CODE = h.BATCH_CODE
WHERE b.SHOP_CODE = 1;
```
✅ **5.GROUP BY, DISTINCT 성능 향상**
``` sql
-- 중복 제거나 그룹핑 시 빠름
SELECT SHOP_CODE, COUNT(*) 
FROM TBL_MSG_SEND_BATCH 
GROUP BY SHOP_CODE;
```

## INDEX의 종류와 활용
### 단일 컬럼 INDEX
``` sql
-- 하나의 컬럼에만 INDEX
CREATE INDEX idx_shop_code ON TBL_MSG_SEND_BATCH(SHOP_CODE);
CREATE INDEX idx_send_date ON TBL_MSG_SEND_BATCH(SEND_DATE);
```

### 복합 INDEX(Composite Index)
``` sql
-- 여러 컬럼을 조합한 INDEX
CREATE INDEX idx_shop_date ON TBL_MSG_SEND_BATCH(SHOP_CODE, SEND_DATE);

-- 이 INDEX가 효과적인 쿼리들
SELECT * FROM TBL_MSG_SEND_BATCH WHERE SHOP_CODE = 1;                    -- ✅ 효과적
SELECT * FROM TBL_MSG_SEND_BATCH WHERE SHOP_CODE = 1 AND SEND_DATE = '2024-01-01'; -- ✅ 매우 효과적
SELECT * FROM TBL_MSG_SEND_BATCH WHERE SEND_DATE = '2024-01-01';         -- ❌ 비효과적 (첫 번째 컬럼 없음)
```

### UNIQUE INDEX
``` sql
-- 중복을 방지하면서 빠른 검색
CREATE UNIQUE INDEX idx_unique_batch ON TBL_MSG_SEND_BATCH(BATCH_CODE);
-- 또는 ⭐ PRIMARY KEY는 자동으로 UNIQUE INDEX 생성
```

## 실제 성능 차이 예시
### INDEX 없을 때
``` sql
-- 100만 건 데이터에서 특정 샵의 발송 이력 조회
SELECT * FROM TBL_MSG_SEND_BATCH WHERE SHOP_CODE = 1;

-- 실행 계획: Full Table Scan
-- 처리 시간: ~1000ms
-- 검사한 행: 1,000,000행
```
### INDEX 있을 때
``` sql
-- 같은 쿼리
SELECT * FROM TBL_MSG_SEND_BATCH WHERE SHOP_CODE = 1;

-- 실행 계획: Index Seek
-- 처리 시간: ~5ms (200배 빠름!)
-- 검사한 행: 1,000행 (실제 결과만)
```

## INDEX 사용 시 주의사항
### ❌ 단점들
``` sql
-- 1. 저장 공간 추가 필요 (약 10-15% 추가)
-- 2. INSERT/UPDATE/DELETE 시 INDEX도 함께 업데이트 (약간의 성능 저하)
-- 3. 너무 많은 INDEX는 오히려 성능 저하
```

### 권장사항
``` sql
-- ✅ 자주 조회하는 컬럼에만 INDEX 생성
-- ✅ WHERE, ORDER BY, JOIN에 사용되는 컬럼 우선
-- ✅ 복합 INDEX 시 선택도가 높은 컬럼을 앞에
-- ❌ 모든 컬럼에 INDEX 생성하지 말기
-- ❌ 데이터 변경이 매우 빈번한 컬럼은 신중히 고려
```

## INDEX 성능 확인 방법
``` sql
-- 실행 계획 확인 (MySQL)
EXPLAIN SELECT * FROM TBL_MSG_SEND_BATCH WHERE SHOP_CODE = 1;

-- INDEX 사용 통계 확인
SHOW INDEX FROM TBL_MSG_SEND_BATCH;

-- 느린 쿼리 로그 확인
SHOW VARIABLES LIKE 'slow_query_log';
```



