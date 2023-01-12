
## 프로젝트 소개
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/194795730-40c78a91-3f14-4652-bb93-ea612585834a.png" width="600" height="250">
<img src="https://user-images.githubusercontent.com/44027393/194795740-0ab213f9-558c-411f-8473-b5755ddbfff2.png" width="600" height="250">
</p>

**Mocco**는 스터디원을 구해서 같이 스터디를 진행하고 서로의 결과물을 확인할 수 있는 서비스입니다.

모각코 모집에서 시작된 아이디어이고, 코딩을 공부하는 저희 팀원들이 필요하다고 느껴 코딩 스터디 모집 서비스를 만들게 되었습니다.

### Mocco의 기능 

- 스터디에서 할 일을 미리 설정하고 스터디가 시작되면 팀원들이 모두 할 일을 기록하고 확인할 수 있습니다.
- 스터디의 목표를 달성할 수 있도록 도와줍니다.
- 귀여운 캐릭터를 통해 다른 팀원들이 과제를 수행했는지 볼 수 있습니다.
- 과제는 사진을 찍어 인증할 수 있고, 다른 팀원들도 확인할 수 있습니다.
- 스터디가 완료되면 팀원들의 참여도나, 태도 등을 평가할 수 있습니다.

Mocco를 통해 성공적인 스터디를 진행할 수 있습니다!

### 접속 링크 
 https://mocco.kr 


## 구현 기능
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/194496679-a8e29933-18d4-4465-8a05-d56febe12378.gif" width="700" height="236"/>
</p>

<br>

<details>
<summary>회원가입</summary>
<div markdown="1">
<ul>
<li>닉네임 중복여부, 이메일 중복여부, 입력한 비밀번호가 같은지 확인 할 수 있다</li>
<li>회원가입 시 로그인 페이지로 이동한다.</li>
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/194739839-7aff7bea-7f8c-4a43-be9e-e2e5f40311c2.gif" width="600" height="600"/>
</p>
</ul>
</div>
</details>

<details>
<summary>로그인</summary>
<div markdown="1">
<ul>
<li>ID, PW가 일치하면 JWT 토큰 발행한다.</li>
<li>로그인 시 마이페이지로 이동한다.</li>
<li>github 소셜 로그인 기능.</li>
<li>비밀번호를 잃어버렸을시 비밀번호를 찾을 수 있다.</li>
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/194740031-df1e5a29-008d-452e-8658-a16867014fe5.gif" width="600" height="600"/>
</p>
</ul>
</div>
</details>

<details open>
<summary>마이페이지 / Github 연동</summary>
<div markdown="1">
<ul>
<li>회원정보수정 페이지에서 수정된 유저정보, 현재 진행중인 스터디, 완료된 스터디를 슬라이드로 볼 수 있다.</li>
<li>Github 소셜로그인하지 않은 유저도 마이페이지에서 Github 연동을 하여 해당 유저의 repository(개인저장소), contributions(잔디)를 가져와 표기할 수 있다.</li>
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/194740102-250c3638-9f27-42b9-ad83-7661f8e8e9e1.gif" width="600" height="600"/>
</p>
</ul>
</div>
</details>

<details open>
<summary>스터디 모집 리스트 조회</summary>
<div markdown="1">
<ul>
<li>현재 모집중인 스터디를 카드 형식으로 볼 수 있다.</li>
<li>스크롤이 일정 부분 아래로 도달할 경우 다음 데이터를 볼 수 있다.</li>
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/194740194-d7f5f28a-56a6-44f9-a3dc-ef204cfa70c0.gif" width="600" height="600"/>
</p>
</ul>
</div>
</details>

<details open>
<summary>스터디 상세 페이지</summary>
<div markdown="1">
<ul>
<li>스터디 관련 정보를 볼 수 있고, 댓글 및 대댓글 작성과 스터디 신청이 가능하다.</li>
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/194740272-82eb1243-ea9f-4e59-af9b-4a167a50c36a.gif" width="600" height="600"/>
</p>
</ul>
</div>
</details>

<details open>
<summary>스터디 진행 메인 페이지</summary>
<div markdown="1">
<ul>
<li>애니메이션을 통해 스터디원이 날짜에 맞춰 정해진 목표를 수행 했는지 알 수 있다.</li>
<li>다른 팀원의 진도율과 수행 기한 대비 나의 달성률을 시각적으로 알 수 있다.</li>
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/194740365-c4625a23-ec8b-462d-948a-ae5f3a5f993c.gif" width="600" height="600"/>
</p>
</ul>
</div>
</details>

<details open>
<summary>스터디 인증 기능</summary>
<div markdown="1">
<ul>
<li>해당 스터디에서 작업해야 하는 일들을 인증할 수 있다.</li>
<li>인증 후에 스터디 진행 페이지로 돌아오면서 애니메이션이 일어난다.</li>
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/194740381-52d40d7c-9638-4dbd-b986-b06be8ab01d1.gif" width="600" height="600"/>
</p>
</ul>
</div>
</details>

<details open>
<summary>스터디 평가 기능</summary>
<div markdown="1">
<ul>
<li>스터디가 종료된 후에 같은 스터디원들을 평가할 수 있다.</li>
<li>각 평가 수치는 멤버 별로 평점에 반영되어 마이페이지에 노출된다.</li>
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/194740390-41457be9-eac6-426d-8acb-f98ba84cc8ab.gif" width="600" height="600"/>
</p>
</ul>
</div>
</details>

<details open>
<summary>알람 기능</summary>
<div markdown="1">
<ul>
<li>스터디 신청 승인, 스터디 오픈 등 특정 이벤트마다 알람이 전송된다.</li>
<li>따로 새로고침하지 않고도 알림을 볼 수 있다.</li>
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/194740395-07936b02-59a6-46a7-9d5b-1bece3ae34f7.gif" width="600" height="367"/>
</p>
</ul>
</div>
</details>
