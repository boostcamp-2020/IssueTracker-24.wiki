## 1. src/config

### 01. index.js
- production, development를 나눠서 설정, 모듈화 진행

</br>

## 2. src/controllers
- 미들웨어의 형태로 함수를 작성
- req의 값을 정제하고, res로 json 응답을 하는 흐름으로 구현

### 01. auth.js

### 02. issue.js
- sequelize model들을 불러와 DB에 접근해서 issue 관련 데이터를 가져오는 로직
- include, as, through ???

### 03. user.js

</br>

## 3. src/middlewares
### 01. auth.js

</br>

## 4. src/passport
### 01. github-strategy.js

### 02. index.js

### 03. jwt-strategy.js

</br>

## 5. src/routes
### 01. auth.js

### 02. index.js

