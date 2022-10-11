### Branch Naming
1. branch는 크게 main, develop, feature 를 사용
    1. main : 즉시 배포가 가능한 상태의 파일을 올림
    2. develop : 현재 개발중인 파일을 다룸
    3. feature: feature는 하위 브랜치를 사용, 개인의 작업공간을 나누는 용도
2. feature 하위 Branch는 Snake Type으로 네이밍할 것
    ex) feature/member_update
        
    
### Commit Message
1. feat: fix: refactor: 중 하나를 상황에 맞춰 선택
2. 뒤에는 변경사항에 해당하는 내용을 **구체적으로** 작성 (30 ~ 50자로 작성하는 것을 추천)
ex) feat: Table 명세서에 따라 Member Entity 구현
    

### Milestone
- FE / BE 따로 사용
- FE : 화면 별로 MileStone을 사용
- BE : 기능별로 MileStone을 사용
    
### Label
- Frontend :
- Backend :
- fix :
- 나머지는 필요한 FE/BE에서 추가함

### Issue
- Issue는 기본적으로 템플릿에 맞추어 작성
- 한 Issue가 하루 이상 걸릴 시에는 끝날 때 Issue에 현재 진행 상황 Comment를 작성함

### Issue Template, PR Template
- 수정하기 전 디스코드로 모두에게 알림