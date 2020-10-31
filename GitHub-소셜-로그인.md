### 설치하는 패키지
```npm i passport passport-github passport-jwt jsonwebtoken```

### 기본 설정
- server/src/loaders/index.js

  * ```app.use(passport.initialize())```
  * 요청(req 객체)에 passport 설정을 심는다.
  * session을 사용하지 않고 jwt를 사용할 것이기 때문에, app.use(passport.session())는 생략.

- server/src/passport/index.js 
  * Passport는 로그인 시의 동작을 strategy 라는 용어로 표현.
  * local 전략, GitHub 전략, Kakao 전략 등 여러 passport-strategy를 한데모아 관리.

### 흐름
1. 라우터를 통해 로그인 요청이 들어옴
2. 라우터에서 passport.authenticate('github') 호출
3. github-strategy 수행
4. done 콜백 호출(두 번째 인수로 주로 사용자 정보를 넣는다)
    - done(null, user) => 로그인 성공
    - 두 번째 인수를 사용 X( ex. done(null, false) ) => 로그인 실패
    - 첫 번째 인수를 사용 O( ex. done(error) ) => 서버 에러
5. (성공적으로 done 콜백 호출시) passport.authenticate 의 콜백 함수에서 나머지 로직이 실행된다
    - 이 부분에서 snsId와 provider를 payload로 하는 jwt 토큰을 생성하고 client로 전송.
6. client에서는 jwt를 storage에 저장

**로그인 이후**
- 서버로 api 요청시 storage에 저장하고 있던 jwt를 req.header에 넣어서 요청
- server에서는 passport-jwt 를 통해 설정한 jwt-strategy를 사용하여 token 유효성 검사

### 간단한 테스트
- **http://localhost:3000/auth/github/login 에 접근시**

![image](https://user-images.githubusercontent.com/38288479/97781731-b2180c00-1bd0-11eb-96d1-88e14ab278a5.png)

- **성공적으로 로그인 후에 client에는 json 반환**

![image](https://user-images.githubusercontent.com/38288479/97781736-be9c6480-1bd0-11eb-9f50-3710fce43db7.png)

- **jwt.io에서 decode 하여 확인하면**

![image](https://user-images.githubusercontent.com/38288479/97781781-f3102080-1bd0-11eb-9b06-ed08be503f39.png)

- **Postman을 이용한 로그아웃 테스트**
    * Authorization -> Bearer 토큰을 넣어준다

![image](https://user-images.githubusercontent.com/38288479/97781799-1aff8400-1bd1-11eb-87da-c75c3e7c1486.png)

![image](https://user-images.githubusercontent.com/38288479/97781807-205cce80-1bd1-11eb-84ae-a0a22c1a4b22.png)

- **토큰 없이 logout 요청 시 => unauthorized**

![image](https://user-images.githubusercontent.com/38288479/97781813-2ce12700-1bd1-11eb-89c9-a97df5a8ace5.png)






