### 사용 이유

- 쿠키와 세션으로 인증하는 기능, 로그인을 만들어 배포했을 경우 https 에서만 통신이 가능했음
- http , https 둘 다 동작 가능한 인증, 인가 처리를 만들기 위해 JWT를 발급하는 방법을 선택함
- spring security에 많은 기능들이 있는데 이를 공부해보고 싶어서 적용함

<img align="right" width="450" src="https://user-images.githubusercontent.com/44027393/195023185-962f0302-2f89-4daf-8829-3d99018fcde6.png">

### Spring Security란?

- Spring 기반의 애플리케이션의 보안(인증과 권한, 인가 등)을 담당하는 스프링 하위 프레임워크
- ‘인증’과 ‘권한’에 대한 부분을 Filter 흐름에 따라 처리
- 보안과 관련해서 많은 옵션을 제공해줘서 개발자가 일일이 보안관련 로직을 작성하지 않아도 된다는 장점이 있음

## 쿠키, 세션 로그인과 토큰 인증 차이

### 쿠키, 세션 인증 & 인가

- **쿠키** : 클라이언트 측에서 로컬 웹 브라우저가 저장하는 데이터, 민감한 정보를 그대로 노출하면 탈취당할 수 있음

- **세션** : 민감한 정보는 서버에 저장하고 쿠키에는 서버에 저장된 정보를 찾을 수 있는 키만 전달, 외부에서 열람해도 개인 로그인 정보와 매칭이 불가능함

### **요청 과정**

클라이언트 요청 

→ 클라이언트 식별 객체 만들어 서버에 저장(세션 스토리지)

→ 서버에서 고유 세션 id 클라이언트로 전송

→ 클라이언트가 웹 브라우저에 저장

→ 클라이언트 쿠키에 저장되어 있는 고유 세션 id를 서버에 보냄

### **한계**
- 탈취한 쿠키를 이용해 서버에 요청을 보내면 정보 유출됨(세션 하이재킹)
- 서버의 메모리 공간 차지
- 세션 스토리지 탐색 시간이 들고, 접속자가 많으면 과부하가 걸림


<img align="right" width="450" src="https://user-images.githubusercontent.com/44027393/195026034-298ed224-9a5d-43d0-b74f-bd6c8926512f.png">

## Spring Security 인증 흐름

로그인 요청 

→ Authentication Filter 

→ 유저 이름과 비밀번호 기반으로 토큰 생성 

→ AuthenticationManager에게 전달 

(실제로 인증을 처리할 여러개의 AuthenticationProvider를 가지고 있음) 

→ AuthenticationManager는 토큰을 순차적으로 AuthenticationProvider에 제공해주며 실질적인 인증 과정을 거침 

→ 인증 과정에서 얻은 username을 UserdetailsService로 전달해서 UserDetail통해 DB에서 유저 정보를 얻음 

→ 얻은 유저 정보와 토큰의 정보 (비밀번호)가 일치하는지 인증 

→ 인증 후  AuthenticationManager에 인증된 토큰 생성 후 반환 

→  AuthenticationFilter로 토큰 반환 후 SecurityContextHolder라는 세션에 저장

→ 로그인 성공!


## 잘한 점
- Refresh Token 구현으로 Token 인증 방식의 단점을 보완했다.

## 기술적으로 어려웠던 부분 & 해결
- 배포 후 헤더에 토큰이 담겨서 가지 않음
  - CORS 로 인해서 브라우저에 모든 헤더가 표시가 안되었던 것이었다.
  → CORS 설정에 토큰을 담은 헤더를 추가해서 해결

- 필터의 에러 핸들링
  - 필터는 Spring context의 dispatcher servlet 전에 처리가 되기 때문에 스프링 에러 핸들러가 적용이 되지 않는다.
  → 필터의 에러 처리 핸들러를 따로 구현해서 해결

