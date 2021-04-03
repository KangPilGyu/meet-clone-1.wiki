## Spec

- node v14
- mysql v5.6

## Initialization / Setting

### 1. Git

```bash
# 1. 원본 fork

# 2. fork 된 repository remote 설정 rec) origin

# 3. 원본 repository remote 설정 rec) upstream
```

### 2. move to /server diretory

```bash
cd server
```

### 3. DB

```bash
# 로컬 디비 생성 + 유저 생성
# 디비 생성은 생략 추후 필요 시 등록

# ...

# 생성된 유저 / 디비 정보 .env 파일에 업데이트

```

### 4. env 환경 변수 setting

```bash
# node package dotenv 사용 .env 설정을 개별로 해줘야함
# 상세 정보는 서버개발자에게 문의
# 아래는 예시

DB_NAME=trello_dev
DB_HOST=localhost
DB_USER=trello
DB_PASS=12345678

JWT_SECRET=pgkang

GOOGLE_AUTH_CLIENT_ID=
GOOGLE_AUTH_SECRET=
```

### 5. server init

```bash
# 1. npm package install
npm install

# 2. sequelize 모델 마이그레이션
npx sequelize-cli db:migrate

# 3. 서버 동작
npm run start
```