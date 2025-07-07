## Commit Message 작성 규칙

---

 ☝ **커밋 메시지는 “ 머리말 + 본문  “ 구성으로 작성합니다.**

![image](https://github.com/user-attachments/assets/4bbdfd7a-a1cd-433e-9e95-4e566366802c)

1. **머리말**
대괄호 안에 해당 커밋의 성격을 나타내는 접두사 작성
한글로 작성해주세요.
    
    " [적절한 PREFIX] 업무 + 기능 "
    

***상황별 PREFIX 정리*** 
[CREATE]       Repository에 처음 올릴 때 사용
[FEATURE]     새로운 기능 추가
[FIX]                오류를 고쳤거나 추가적인 코드 수정한 경우
[RENAME]     파일 혹은 폴더명을 수정하는 경우
[STYLE]          코드 변경 없이 자잘한 수정을 하는 경우
[HOTFIX]       간단한 수정

예시 :  [FEATURE] 회원관리 개인정보수정
           [FIX] 공지사항 목록조회

![image](https://github.com/user-attachments/assets/b32250d1-fdad-4de1-9009-e84ac39b290c)

**본문**
해당 커밋내용에 대한 설명을 작성합니다.
무엇을, 왜 했는지 명료하게 작성합니다. (어떻게 했는지는 작성하지 않습니다.)
단, 새 기능 추가 시 특별한 경우가 아니면 본문은 생략 가능합니다.
반드시 머리말과 한 줄을 띄워서 작성해야합니다!!!
    
예시: 페이징 버튼이 동작하지 않는 오류가 발생하여 이를 수정했습니다.
    
IntelliJ에서 commit할 때 본문 가장 **마지막 줄**에 **이슈번호** 작성하기
    

![image](https://github.com/user-attachments/assets/7b634a3f-f44b-46ed-8725-0e387b14fbf7)
    
