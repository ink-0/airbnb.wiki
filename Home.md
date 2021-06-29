# 📌 커뮤니케이션 정책
- 매일 `AM 10:00` 스크럼
  - 오전 스크럼  
  - 음악과 함께하는 하루 예상 일과 🎵

- 매일 `PM 4:00` gather 미팅! 
  - FE, iOS 기능 구현 단계 시연
  - API 와 진행 상황 협의


# 📌 Branch Rule
### rule
- `iOS` `BE` `FE` 각각의 dev브랜치 존재
- PR은 각 dev브랜치에서 main브랜치로 보냄

### example
```
{직군} / {기능} / #{이슈번호} / {브랜치제목} 
ex) iOS : iOS/Feature/13/SideBar
```

### 브랜치 나누기
`dev`: 합치고 배포  
`dev-FE`: FE dev브랜치  
`dev-BE`: FE dev브랜치
`dev-iOS`: iOS dev브랜치


# 📌Commit Convention

### Basic Rule
- 커밋 메시지는 알아보기 쉽게 한글로 작성.
- 다만, Commit Header는 영어로 작성.

### Convention

```txt
{헤더}: {커밋 타이틀}
d-h-k/airbnb/#{issue_number}
ex) feat:로그인 UI 구성
d-h-k/airbnb/#24
```

### Commit Header

- feat: 신규 기능 구현 : 사용자를 위한 신 기능; 새로운 빌드 관련 기능은 미포함
- fix: 버그나 에러 수정 : 사용자 버그 수정; 빌드 관련 버그 픽스 미포함
- refactor: 리팩토링 : Production Code ( 비즈니스 로직 ?)의 수정사항; 변수의 이름 변경 포함.
- style: 코드 스타일 수정 : 포멧, 잊어버린 세미 콜론 등; Production Code의 코드 변경이 없음.
- docs: 문서 작업 : 문서의 변경점
- test: 테스트 코드 : 빠진 테스트의 추가, 테스트의 리팩터링; Production Code의 변경 없음 
- chore: 그외 기타 : updating grunt tasks etc; Production Code의 변경 없음 



