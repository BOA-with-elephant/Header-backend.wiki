### 브랜치 구조
``` plaintext
main (배포용 - 항상 안정된 상태)
└── develop (개발 통합 브랜치)
    ├── feature/issue-1-user-crud
    ├── feature/issue-2-product-service  
    ├── feature/issue-3-order-repository
    └── hotfix/critical-bug (긴급 수정용)
```

### 워크플로
1. 이슈 생성 → GitHub Issues에서 작업 단위별로 이슈 생성
2. 브랜치 생성 → feature/issue-번호-간단한설명 형태
3. 개발 완료 → develop 브랜치로 PR 생성
4. 코드 리뷰 → 팀원 1-2명이 리뷰 후 승인
5. develop 머지 → PR 승인되면 develop에 머지
6. 통합 테스트 → develop에서 전체 기능 테스트
7. main 배포 → 일정 주기로 develop → main 머지

## 브랜치 명명 규칙
**Feature 브랜치:**
- feature/issue-1-user-crud
- feature/issue-5-exception-handler
- feature/issue-10-user-validation
![image](https://github.com/user-attachments/assets/8a5484d4-685a-4282-92dd-f0772b67c443)


**Hotfix 브랜치:**
- hotfix/login-error
- hotfix/database-connection

### 브랜치 관리 권한
- 팀장 1명: develop → main 머지 권한
- 모든 팀원: feature → develop PR 리뷰 권한
- 2명 이상 승인: develop에 머지 가능
