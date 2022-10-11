&nbsp;참여 인원, 태스크 개수, 유저 별 진행 상황, 상태가 모두 다른 동적인 데이터를 담은 시각 자료를 구현하는 데에 어려움을 느꼈다. 백엔드에서 오는 동적인 데이터를 일정하게 표현하기 위한 로직을 구성하였다.

<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/194496679-a8e29933-18d4-4465-8a05-d56febe12378.gif" width="700" height="236"/>
</p>

### 📌 태스크 개수를 기준으로 캐릭터들이 움직일 거리, 지표 구획

<details>
<summary>먼저, 배경에는 스터디 방에 따라 달라지는 태스크 개수를 일정하게 표현하기 위해, 태스크의 개수만큼 박스를 매핑한다. 박스의 오른쪽에만 border를 줘서 일정한 간격의 선처럼 보이게 한다.</summary>
<div markdown="1">
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/195017553-64989514-4758-4726-87fa-7b7d0ce9516d.png" width="1000"/>
</p>
</div>
</details>


### 📌 유저와 스터디의 태스크 진행 상황을 정량화하여 Progress bar 표현

<details>
<summary>몇 개의 태스크가 있든, 정해진 범위 내에서 같은 비율로 움직여야 하기 때문에 프로그레스 바를 사용했다. 선택된 유저 정보로 진도율을 계산하여 useRef로 특정 태그의 너비를 지정하고, 그 태그 옆에 캐릭터를 두어 캐릭터의 위치로 진도율을 알아볼 수 있게 했다. 다음에는 바의 높이를 없애고 transition을 사용하여 모든 유저와 Mocco캐릭터가 지면에서 앞으로 달려가는 것처럼 보이게 한다.</summary>
<div markdown="1">
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/195016754-d0b62403-db47-4ac9-8067-6c790e3ffb0c.png" width="1000"/>
</p>
</div>
</details>

### 📌 유저 상태에 따른 캐릭터 조건부 렌더링

<details>
<summary>추가로, 태스크 수행상태를 한 눈에 알아볼 수 있게 하기 위해 마감기한이 지난 태스크의 개수 대비, 유저가 수행한 태스크의 개수가 작으면 조건부로 넘어져 있는 모습의 캐릭터를 렌더링한다.</summary>
<div markdown="1">
<p align="center">
<img src="https://user-images.githubusercontent.com/44027393/195017100-a519c4a5-f0eb-471b-8808-e09849dbd791.png" width="1000"/>
</p>
</div>
</details>


### 📌 CSS in JS Library Emotion 활용
&nbsp;엘리먼트 요소들만 보고 한 눈에 골격을 파악해야하는 경우는 미리 선언해둔 객체 형식의 스타일을 이모션의 css 함수에 전달하여 사용했고, 규모가 작고 엘리먼트 요소와 스타일을 동시에 파악해야하는 경우는 css 함수에 바로 문자열 스타일을 적어 사용하였다. 이처럼 컴포넌트의 성격에 따라 필요한 방식으로 스타일을 적용할 수 있어서 편리했다.

&nbsp;이모션은 css 속성 값에 변수를 할당하고  props를 활용하면 가변적이고 복잡한 스타일을 지정할 수 있다는 장점이 있기 때문에, 리팩토링 과정에서 이를 충분히 활용하려 한다. 