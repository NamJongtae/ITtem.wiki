# API Router 명세

## 1. 유저

### 1-1. 로그인
#### API
```javascript
POST /api/auth/signin
```

<br>

#### Req
body( json )
```javascript
{
   email: String,
   password: String,
   isDuplicateLogin: Boolean, // 중복 로그인 확인
}
```

<br>

#### Res
- **Success**
```javascript
{
  user: {
    uid: String,
    email: String,
    nickname: String,
    profileImg: String,
  },
  message: "로그인에 성공했어요."
}
```

- **Fail**


&ensp; &ensp; **이메일 혹은 비밀번호가 없는 경우 (error code: 422)**
```javascript
{
  message: "유효하지 않은 값이 있어요."
}

```

&ensp; &ensp; **이메일 혹은 비밀번호가 일치하지 않는 경우  (error code: 401)**
```javascript
{
  message: "이메일 혹은 비밀번호가 일치하지 않아요."
}
```

&ensp; &ensp; **loginType이 'EMAIL'가 아닌 경우  (error code: 401)**
```javascript
{
  message: "이메일 혹은 비밀번호가 일치하지 않아요."
}
```

&ensp; &ensp; **존재하지 않는 유저인 경우  (error code: 401)**
```javascript
{
  message: "이메일 혹은 비밀번호가 일치하지 않아요."
}
```

&ensp; &ensp; **중복 로그인인 경우  (error code: 409)**
```javascript
{
  message: "제대로 로그아웃 하지 않았거나\n이미 로그인 중인 아이디입니다."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "로그인에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 1-2. KaKao 소셜 로그인
#### API
```javascript
POST /api/auth/signin/kakao
```

<br>

#### Req
body( json )
```javascript
{
   email: String,
   password: String,
   isDuplicateLogin: Boolean, // 중복 로그인 확인
}
```

<br>

#### Res
- **Success**

&ensp; &ensp; **로그인 처리**
```javascript
{
  user: {
    uid: String,
    email: String,
    nickname: String,
    profileImg: String,
  },
  message: "로그인에 성공했어요."
}
```

&ensp; &ensp; **회원가입 처리**
```javascript
{
  user: {
    uid: String,
    email: String,
    nickname: String,
    profileImg: String,
  },
  message: "회원가입에 성공했어요."
}
```

- **Fail**

&ensp; &ensp; **유저 정보가 없는 경우 (error code: 422)**
```javascript
{
  message: "유저정보가 없어요."
}

```

&ensp; &ensp; **이미 가입된 이메일인 경우  (error code: 401)**
```javascript
{
  message: "이미 가입된 이메일입니다."
}
```

&ensp; &ensp; **이메일 혹은 비밀번호가 일치하지 않는 경우  (error code: 401)**
```javascript
{
  message: "이메일 혹은 비밀번호가 일치하지 않아요."
}
```

&ensp; &ensp; **중복 로그인인 경우  (error code: 409)**
```javascript
{
  message: "제대로 로그아웃 하지 않았거나\n이미 로그인 중인 아이디입니다."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "로그인에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 1-3. Kakao 계정 데이터 조회
#### API
```javascript
POST /api/auth/signin/kakao/user
```

<br>

#### Req
body( json )
```javascript
{
  code: String, // 인증 코드
}
```

<br>

#### Res
- **Success**
```javascript
{
  user: {
    id: Number;
    connected_at: String;
    properties: {
    nickname: String;
    profile_image?: String; // 640x640
    thumbnail_image?: String; // 110x110
    }
  },
  message: "유저정보를 성공적으로 가져왔어요."
}
```

- **Fail**

&ensp; &ensp; **code가 없는 경우 (error code: 422)**
```javascript
{
  message: "유저 코드가 없어요."
}
```

&ensp; &ensp; **토큰을 가져오지 못한 경우 (error code: 401)**
```javascript
{
  message: "토큰을 가져오지못했어요."
}
```

&ensp; &ensp; **기타 에러 발생시 (error code: 500)**
```javascript
{
  message: "유저 정보를 가져오지못했어요."
}
```

<br>

### 1-4. Google소셜 로그인
#### API
```javascript
POST /api/auth/signin/google
```

<br>

#### Req
body( json )
```javascript
{
   email: String,
   password: String,
   isDuplicateLogin: Boolean, // 중복 로그인 확인
}
```

<br>

#### Res
- **Success**

&ensp; &ensp; **로그인 처리**
```javascript
{
  user: {
    uid: String,
    email: String,
    nickname: String,
    profileImg: String,
  },
  message: "로그인에 성공했어요."
}
```

&ensp; &ensp; **회원가입 처리**
```javascript
{
  user: {
    uid: String,
    email: String,
    nickname: String,
    profileImg: String,
  },
  message: "회원가입에 성공했어요."
}
```

- **Fail**

&ensp; &ensp; **유저 정보가 없는 경우 (error code: 422)**
```javascript
{
  message: "유저정보가 없어요."
}

```

&ensp; &ensp; **이미 가입된 이메일인 경우  (error code: 401)**
```javascript
{
  message: "이미 가입된 이메일입니다."
}
```

&ensp; &ensp; **이메일 혹은 비밀번호가 일치하지 않는 경우  (error code: 401)**
```javascript
{
  message: "이메일 혹은 비밀번호가 일치하지 않아요."
}
```

&ensp; &ensp; **중복 로그인인 경우  (error code: 409)**
```javascript
{
  message: "제대로 로그아웃 하지 않았거나\n이미 로그인 중인 아이디입니다."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "로그인에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 1-5. Google 계정 데이터 조회
#### API
```javascript
POST /api/auth/signin/google/user
```

<br>

#### Req
body( json )
```javascript
{
  code: String, // 인증 코드
}
```

<br>

#### Res
- **Success**
```javascript
{
  user: {
    email: string;
    given_name: string;
    id: string;
    locale: string;
    name: string;
    picture: string;
    verifired_email: boolean;
    }
  },
  message: "유저정보를 성공적으로 가져왔어요."
}
```

- **Fail**

&ensp; &ensp; **code가 없는 경우 (error code: 422)**
```javascript
{
  message: "유저 코드가 없어요."
}
```

&ensp; &ensp; **토큰을 가져오지 못한 경우 (error code: 401)**
```javascript
{
  message: "토큰을 가져오지못했어요."
}
```

&ensp; &ensp; **기타 에러 발생시 (error code: 500)**
```javascript
{
  message: "유저 정보를 가져오지못했어요."
}
```

### 1-6. 회원가입
#### API
```javascript
POST /api/auth/signup
```

<br>

#### Req
body ( json )
```javascript
{
  email: String, 
  password: String, 
  nickname: String, 
  profileImgData: { 
    url: String, 
    name: String 
  },
  introduce: String, 
}
```

<br>

#### Res
- **Success**
```javascript
{     
  user: { 
    nickname: String,
    profileImg: String 
  },
  message: "회원가입에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **인증 되지 않은 이메일인 경우 (error code: 401)**
```javascript
{
  message: "인증되지 않은 이메일이에요."
}
```

&ensp; &ensp; **필수 입력 값이 없거나 유효하지 않은 값이 있는 경우 (error code: 422)**
```javascript
{
  message: "유효하지 않은 값이 있어요.",
  error: String[], // 에러가 발생한 값들
}
```

&ensp; &ensp; **기타 에러 발생시 (error code: 500)**
```javascript
{
  message: "회원가입에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 1-7. 이메일 중복 확인
### API
```javascript
POST /api/auth/dulication/email
```

<br>

### Req
body( json )
```javascript
{
  email: String,
}
```

<br>

### Res
- **Success**
```javascript
{ 
  ok: true,
  message: "사용 가능한 이메일입니다."
}
```

- **Fail**

&ensp; &ensp; **중복된 이메일인 경우 (error code: 401)**
```javascript
{
  ok: false,
  message: "이미 사용중인 이메일입니다.",  
}
```

&ensp; &ensp; **기타 에러 발생시 (error code: 500)**
```javascript
{
  ok: false,
  message: "이메일 확인에 실패하였습니다.",  
}
```

<br>

### 1-8. 닉네임 중복 확인
### API
```javascript
POST /api/auth/dulication/nickname
```

<br>

### Req
body( json )
```javascript
{
  nickname: String,
}
```

<br>

### Res
- **Success**
```javascript
{ 
  ok: true,
  message: "사용 가능한 닉네임입니다."
}
```

- **Fail**

&ensp; &ensp; **중복된 닉네임인 경우 (error code: 401)**
```javascript
{
  ok: false,
  message: "이미 사용중인 닉네임입니다.",  
}
```

&ensp; &ensp; **기타 에러 발생시 (error code: 500)**
```javascript
{
  ok: false,
  message: "닉네임 확인에 실패하였습니다.",  
}
```

<br>

### 1-9. 이메일 확인
### API
```javascript
POST /api/auth/checkEmail
```

<br>

### Req
body( json )
```javascript
{
  email: String,
}
```

<br>

### Res
- **Success**
```javascript
{ 
  message: "존재하는 이메일이에요."
}
```

- **Fail**

&ensp; &ensp; **존재하지 않는 이메일인 경우 (error code: 401)**
```javascript
{
  message: "존재하지 않는 이메일이에요.",  
}
```

&ensp; &ensp; **기타 에러 발생시 (error code: 500)**
```javascript
{
  message: "이메일 확인에 실패하였습니다.",  
}
```

<br>

### 1-10. 비밀번호 찾기/변경
### API
```javascript
PATCH /api/auth/changePassword
```

<br>

### Req
body( json )
```javascript
{
  email: String, 
  password: String, 
  currentPassword: String, 
  isFindPw: Boolean // 비밀번호 찾기 여부
}
```
- isFindPw: 로그인전 비밀번호 찾기에서 비밀번호를 변경하는 것인지 로그인 후 비밀번호를 변경하는 것인지를 구별하는 플래그 역할을 합니다.

<br>

### Res
- **Success**
```javascript
{ 
  message: 비밀번호가 변경되었어요."
}
```

- **Fail**

**비밀번호 찾기/변경 공통 에러**

&ensp; &ensp; **필수입력 항목이 없는 경우 (error code: 422)**
```javascript
{
  message: "유효하지 않은 값이 있어요.",  
}
```

&ensp; &ensp; **만료된 토큰인 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요.",  
}
```

&ensp; &ensp; **loginType이 'EMAIL'이 아닌 경우 (error code: 403)**
```javascript
{
  message: "소셜 로그인은 해당 소셜 홈페이지에서 비밀번호를 변경해주세요.",  
}
```

&ensp; &ensp; **기타 에러 발생시 (error code: 500)**
```javascript
{
  message: "비밀번호 변경에 실패하였습니다\n잠시 후 다시 시도해주세요.",  
}
```

**비밀번호 찾기 에러**

&ensp; &ensp; **인증 되지 않은 이메일인 경우 (error code: 401)**
```javascript
{
  message: "인증되지 않은 이메일입니다.",  
}
```

**비밀번호 변경 에러**

&ensp; &ensp; **기존 비밀번호가 일치하지 않는 경우 (error code: 401)**
```javascript
{
  message: "기존 비밀번호가 일치하지 않아요.",  
}
```

<br>

### 1-11. 이메일 인증 메일 전송
#### API
```javascript
POST /api/auth/sendVerifyEmail
```

<br>

#### Req
body( json )
```javascript
POST /api/auth/sendVerifyEmail
```

<br>

#### Res
- **Success**
```javascript
{
  ok: true,
  message: "메일로 인증번호가 전송됬어요.", 
}
```

- **Fail**

&ensp; &ensp; **인증 횟수 초과시 (error code: 403)**
```javascript
{
  ok: false,
  message: "인증메일 전송, 인증 일일 시도 횟수를 초과하여\n24시간 동안 요청이 제한되요."
}
```

&ensp; &ensp; **인증번호 전송 실패시 (error code: 4)**
```javascript
{
 ok: false,
 message: "인증번호 전송에 실패했어요.\n잠시후 다시 시도해주세요.",
}
```

<br>

### 1-12. 이메일 인증
#### API
```javascript
POST /api/auth/verfiyEmail
```

<br>

#### Res
body( json )
```javascript
{
  email: String, 
  verifyCode: String, 
  isFindPw: Boolean, // 비밀번호 찾기 여부 
}
```
- isFindPw: 비밀번호 찾기 인증 코드와 회원가입 인증 코드 구분을 위한 플래그 역할을 합니다.

<br>

#### Req
- **Success**
```javascript
{
  message: "인증메일 전송, 인증 일일 시도 횟수를 초과하여\n24시간 동안 요청이 제한되요.",
}
```

- **Fail**

&ensp; &ensp; **인증 횟수 초과시 (error code: 403)**
```javascript
{
  ok: false,
  message: "인증메일 전송, 인증 일일 시도 횟수를 초과하여\n24시간 동안 요청이 제한되요.",
}
```

&ensp; &ensp; **인증코드 불일치 시 (error code: 401)**
```javascript
{
  ok: false,
  message: "인증코드가 일치하지 않아요.",
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  ok: false,
  message: "인증에 실패했어요.\n잠시 후 다시 시도해주세요.",
}
```

<br>

### 1-13. 유저 인증
#### API
```javascript
GET /api/auth/user
```

<br>

#### Res
- **Success**
```javascript
{
  user: {
    uid: String,
    nickname: String,
    profileImg: String,
    email: String
  },
  message: "유저정보를 성공적으로 불러왔어요.",
}
```

- **Fail**

&ensp; &ensp; **만료된 토큰인 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message: "유저 인증에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 1-14. 세션 쿠키 확인
#### API
```javascript
GET /api/auth/session
```

<br>

#### Res
- **Success**

&ensp; &ensp; **세션 쿠기가 존재하는 경우**
```javascript
{
  ok: true,
  message: "세션 쿠기가 존재해요.",
}
```

&ensp; &ensp; **세션 쿠기가 존재하지 않는 경우**
```javascript
{
  ok: false,
  message: "세션 쿠기가 존재하지 않아요.",
}
```

<br>

### 1-15. 토큰 삭제
#### API
```javascript
DELETE /api/auth/deleteToken
```

<br>

#### Req
body( json )
```javascript
{
  email: String,
}
```
<br>

#### Res
- **Success**
```javascript
{ 
  message: "성공적으로 토큰이 삭제됬어요." 
}
```

- **Fail**
&ensp; &ensp; **토큰 삭제에 실패한 경우 (error code: 500)**
```javascript
{
  message: "토큰 삭제에 실패했어요.",  
}
```

<br>

### 1-16. 로그아웃
#### API
```javascript
POST /api/auth/signout
```

<br>

#### Req
body( json )
```javascript
{
  message: "로그아웃에 성공했어요." 
}
```

&ensp; &ensp; **loginType인 'Kakao'인 경우 (status code: 202)**
```javascript
{
 message: "카카오 계정은 별도의 로그아웃이 필요해요." 
}

<br>

#### Res
- **Fail**

&ensp; &ensp; **유효하지 않은 토큰인 경우 (error code: 403)**
```javascript
{
 message: "유효하지 않은 토큰입니다." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message: "로그아웃에 실패 했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>
