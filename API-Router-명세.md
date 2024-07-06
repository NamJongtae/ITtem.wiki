# API Router 명세

## 0. 전체 API 엔드 포인트
<details>
<summary>전체 API 엔드 포인트 보기</summary>

<br>

| 번호  | 기능                           | 메서드 | 엔드포인트                         |
| ----- | ------------------------------ | ------ | ---------------------------------- |
| [**1. 유저**](#1-유저)      |
| [1-1](#1-1-로그인)   | 로그인                         | POST   | /api/auth/signin                   |
| [1-2](#1-2-kakao-소셜-로그인)   | Kakao 소셜 로그인              | POST   | /api/auth/signin/kakao             |
| [1-3](#1-3-kakao-계정-데이터-조회)   | Kakao 계정 데이터 조회         | POST   | /api/auth/signin/kakao/user        |
| [1-4](#1-4-google-소셜-로그인)   | Google 소셜 로그인             | POST   | /api/auth/signin/google            |
| [1-5](#1-5-google-계정-데이터-조회)   | Google 계정 데이터 조회        | POST   | /api/auth/signin/google/user       |
| [1-6](#1-6-회원가입)   | 회원가입                       | POST   | /api/auth/signup                   |
| [1-7](#1-7-이메일-중복-확인)   | 이메일 중복 확인               | POST   | /api/auth/dulication/email         |
| [1-8](#1-8-닉네임-중복-확인)   | 닉네임 중복 확인               | POST   | /api/auth/dulication/nickname      |
| [1-9](#1-9-이메일-확인)   | 이메일 확인                    | POST   | /api/auth/checkEmail               |
| [1-10](#1-10-비밀번호-찾기변경)  | 비밀번호 찾기/변경             | PATCH  | /api/auth/changePassword           |
| [1-11](#1-11-이메일-인증-메일-전송)  | 이메일 인증 메일 전송          | POST   | /api/auth/sendVerifyEmail          |
| [1-12](#1-12-이메일-인증)  | 이메일 인증                    | POST   | /api/auth/verfiyEmail              |
| [1-13](#1-13-유저-인증)  | 유저 인증                      | GET    | /api/auth/user                     |
| [1-14](#1-14-세션-쿠키-확인)  | 세션 쿠키 확인                 | GET    | /api/auth/session                  |
| [1-15](#1-15-토큰-재발급) | 토근 재발급 | POST | /api/auth/refreshToken |
| [1-16](#1-16-토큰-삭제)  | 토큰 삭제                      | DELETE | /api/auth/deleteToken              |
| [1-17](#1-17-로그아웃)  | 로그아웃                       | GET    | /api/auth/signout                  |
| [**2. 프로필**](#2-프로필)      |
| [2-1](#2-1-나의-프로필-조회)  | 나의 프로필 조회               | GET    | /api/profile                       |
| [2-2](#2-2-프로필-수정)  | 프로필 수정                    | PATCH  | /api/profile                       |
| [2-3](#2-3-프로필-팔로워-목록-조회)  | 프로필 팔로워 목록 조회        | POST   | /api/profile/followers?cursor={cursor}&limit={limit} |
| [2-4](#2-4-프로필-팔로잉-목록-조회)  | 프로필 팔로잉 목록 조회        | POST   | /api/profile/followings            |
| [2-5](#2-5-프로필-상품-목록-조회)  | 프로필 상품 목록 조회          | POST   | /api/profile/product?category={category}&limit={limit}&cursor={cursor} |
| [2-6](#2-6-프로필-찜-목록-조회)  | 프로필 찜 목록 조회            | POST   | /api/profile/wish?cursor={cursor}&limit={limit} |
| [2-7](#2-7-유저-찜-목록-삭제)  | 유저 찜 목록 삭제              | DELETE | /api/profile/wish                  |
| [2-8](#2-8-유저-프로필-조회)  | 유저 프로필 조회               | GET    | /api/:uid/profile                  |
| [2-9](#2-9-유저-팔로우)  | 유저 팔로우                    | POST   | /api/profile/:uid/follow           |
| [2-10](#2-10-유저-언팔로우)  | 유저 언팔로우                  | POST   | /api/profile/:uid/follow           |
| [2-11](#2-11-유저-리뷰-목록-조회)  | 유저 리뷰 목록 조회            | GET    | /api/profile/:uid/review           |
| [**3. 상품**](#3-상품)      |
| [3-1](#3-1-상품-조회)  | 상품 조회                      | GET   | /api/product                       |
| [3-2](#3-2-상품-검색)  | 상품 검색                      | GET   | /api/product/search?cursor={cursor}&limit={limit}&category={category}&keyword={keyword}                  |
| [3-3](#3-3-오늘의-상품-조회)  | 오늘의 상품 조회               | GET   | /api/product/today?cursor={cursor}&limit={limit} |
| [3-4](#3-4-상품-업로드)  | 상품 업로드                    | POST   | /api/product/upload                |
| [3-5](#3-5-상품-상세)  | 상품 상세                      | GET   | /api/product/:produId              |
| [3-6](#3-6-상품-수정)  | 상품 수정                      | PATCH | /api/product/:produId              |
| [3-7](#3-7-상품-삭제)  | 상품 삭제                      | DELETE | /api/product/:produId              |
| [3-8](#3-8-상품-구매)  | 상품 구매                      | GET    | /api/product/:productId/purchase   |
| [3-9](#3-9-상품-신고)  | 상품 신고                      | PATCH  | /api/product/:productId/report     |
| [3-10](#3-10-상품-리뷰-조회)  | 상품 리뷰 조회                 | GET    | /api/product/:prodcutId/review     |
| [3-11](#3-11-상품-리뷰-작성)  | 상품 리뷰 작성                 | POST   | /api/product/:productId/review     |
| [3-12](#3-12-상품-찜)  | 상품 찜                        | PATCH  | /api/product/:productId/wish       |
| [3-13](#3-13-상품-찜해제)  | 상품 찜해제                    | DELETE | /api/product/:productId/wish       |
| [3-14](#3-14-상품-조회수-증가)  | 상품 조회수 증가               | PATCH  | /api/product/:productId/view       |
| [3-15](#3-15-상품-구매-취소)  | 상품 구매 취소                 | PATCH  | /api/product/:productId/purchase/cancel |
| [3-16](#3-16-상품-구매-취소-철회)  | 상품 구매 취소 철회            | PATCH  | /api/product/:productId/purchase/cancel/withdrawal  |
| [3-17](#3-17-상품-인수-확인)  | 상품 인수 확인                 | PATCH  | /api/product/:productId/purchase/product-receipt-confirmation  |
| [3-18](#3-18-상품-반품)  | 상품 반품                      | PATCH  | /api/product/:productId/purchase/return |
| [3-19](#3-19-상품-반품-철회)  | 상품 반품 철회                  | PATCH   | /api/product/:productId/purchase/return/withdrawal       |
| [3-20](#3-20-상품-반품-전달-확인)  | 상품 반품 전달 확인            | PATCH   | /api/product/:productId/purchase/return/delivery-confirmation  |
| [3-21](#3-21-상품-구매-요청-확인)  | 상품 구매 요청 확인            | PATCH   | /api/product/:productId/sales/purchase-request-confirmation     |
| [3-22](#3-22-상품-구매-요청-거절)  | 상품 구매 요청 거절            | PATCH   | /api/product/:productId/sales/purchase-request-reject  |
| [3-23](#3-23-상품-전달-확인)  | 상품 전달 확인                 | PATCH   | /api/product/:productId/sales/delivery-confirmation    
| [3-24](#3-24-상품-취소-요청-확인)  | 상품 취소 요청 확인            | PATCH   | /api/product/:productId/sales/cancel-comfirmation      |
| [3-25](#3-25-상품-취소-요청-거절)  | 상품 취소 요청 거절            | PATCH   | /api/product/:productId/sales/cancel-reject          |
| [3-26](#3-26-상품-반품-요청-확인)  | 상품 반품 요청 확인            | PATCH   | /api/product/:productId/sales/return-confirmation     |
| [3-27](#3-27-상품-반품-요청-거절)  | 상품 반품 요청 거절            | PATCH   | /api/product/:productId/sales/return-reject           |
| [**4. 거래 정보**](#4-거래-정보)      |
| [4-1](#4-1-판매-거래-정보-조회)  | 판매 거래 정보 조회            | GET   | /api/trading/sales?cursor={cursor}&limit={limt}&status={status}&search={search} |
| [4-2](#4-2-구매-거래-정보-조회)  | 구매 거래 정보 조회            | GET   | /api/trading/purchase?cursor={cursor}&limit={limt}&status={status}&search={search}  |
| [**5. 채팅**](#5-채팅)      |
| [5-1](#5-1-채팅방-조회)  | 채팅방 조회                    | POST   | /api/chat                          |
| [5-2](#5-2-채팅방-삭제)  | 채팅방 삭제                    | DELETE | /api/chat/:chatRoomId          |
| [5-3](#5-3-채팅방-입장)  | 채팅방 입장                    | PATCH  | /api/chat/:chatRoomId/join       |
| [5-4](#5-4-채팅방-퇴장)  | 채팅방 퇴장                    | PATCH  | /api/chat/:chatRoomId/exit        |
| [5-5](#5-5-채팅방-나가기)  | 채팅방 나가기                  | PATCH  | /api/chat/:chatRoomId/leave    |
| [5-6](#5-6-채팅방-메세지-전송)  | 채팅방 메세지 전송             | POST   | /api/chat/:chatRoomId/message  |
| [**6. 알림**](#6-알림)      |
| [6-1](#6-1-알림-메세지-조회)  | 알림 메세지 조회               | GET    | /api/notification                 |
| [6-2](#6-2-알림-메세지-전체-삭제)  | 알림 메세지 전체 삭제          | DELETE | /api/notification                 |
| [6-3](#6-3-알림-메세지-전체-읽음)  | 알림 메세지 전체 읽음          | PATCH  | /api/notification                 |
| [6-4](#6-4-알림-메세지-삭제)  | 알림 메세지 삭제               | DELETE | /api/notification/:messageId      |
| [6-5](#6-5-알림-메세지-읽음)  | 알림 메세지 읽음               | PATCH  | /api/notification/:messageId      |

</details>

<br>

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
  message: "유효하지 않은 값이 있어요.",
  error: String[], // 에러가 발생한 값들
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
  message: "제대로 로그아웃 하지 않았거나\n이미 로그인 중인 ID 입니다."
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
  message: "제대로 로그아웃 하지 않았거나\n이미 로그인 중인 ID 입니다."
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
  message: "제대로 로그아웃 하지 않았거나\n이미 로그인 중인 ID 입니다."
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
  isFindPw?: Boolean // 비밀번호 찾기 여부
}
```
- isFindPw: 로그인전 비밀번호 찾기에서 비밀번호를 변경하는 것인지 로그인 후 비밀번호를 변경하는 것인지를 구별하는 플래그 역할을 합니다.

<br>

### Res
- **Success**
```javascript
{ 
  message: "비밀번호가 변경되었어요."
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
{
  email: String,
  isFindPw?: Boolean,
}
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

&ensp; &ensp; **이메일이 없는 경우 (error code: 422)**
```javascript
{
  ok: false,
  message: "이메일이 없어요."
}
```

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
  isFindPw?: Boolean, // 비밀번호 찾기 여부 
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

### 1-15. 토큰 재발급
#### API
```javascript
POST /api/auth/refresh
```

<br>

#### Res
- **Success**
```javascript
{ 
  message: "토큰이 발급 됬어요." 
}
```

- **Fail**

&ensp; &ensp; **리프레쉬 토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "세션이 만료됬어요.",  
}
```

&ensp; &ensp; **토큰 발급에 실패한 경우 (error code: 500)**
```javascript
{
  message: "토큰 발급에 실패 했어요.",  
}
```

<br>

### 1-16. 토큰 삭제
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

### 1-17. 로그아웃
#### API
```javascript
GET /api/auth/signout
```

<br>

#### Res
- **Success**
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
```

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

## 2. 프로필
### 2-1. 나의 프로필 조회
#### API
```javascript
GET /api/profile
```

<br>

#### Res
- **Success**
```javascript
{
  profile: {
    uid: String,
    email: String,
    nickname: String,
    profileImg: String,
    profileImgFilename: String,
    introduce: String,
    followers: String[],
    followings: String[],
    productIds: String[],
    wishProductIds: String[],
    saleCount: Number,
    purchaseCount: Number,
    transactionCount: Number,
    reviewInfo: {
      totalReviewScore: Number,
      totalReviewCount: Number,
      reviewPercentage: Number,
      reviewTags: Number[],
    },
    reviewPercentage: Number,
  },
  message: "프로필 조회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **만료된 토큰인 경우  (error code: 401)**
```javascript
{
 message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **유저가 존재하지 않을 시 (error code: 404)**
```javascript
{
 message: "유저가 존재하지 않습니다.\n로그인 정보를 확인해주세요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message: "프로필 조회에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 2-2. 프로필 수정
#### API
```javascript
PATCH /api/profile
```

<br>

#### Req
body( json )
```javascript
{
  profileEditData : {
    profileImg?: String,
    profileImgFilename?: String,
    nickname?: String,
    introduce?: String,
  }
}
```

#### Res
- **Success**
```javascript
{
  profile: {
    profileImg: String,
    nickname: String,
    introduce: String,
  },
  message: "프로필을 수정했어요."
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
 message: "만료된 토큰이에요"
}
```

&ensp; &ensp; **중복된 닉네임인 경우 (error code: 401)**
```javascript
{
 message: "중복된 닉네임 입니다."
}
```

&ensp; &ensp; **프로필 수정 실패시 (error code: 500)**
```javascript
{
 message: "프로필 수정에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message: "프로필 수정에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 2-3. 프로필 팔로워 목록 조회
#### API
```javascript
POST /api/profile/followers?cursor={cursor}&limit={limit}
```

<br>

#### Req
body( json )
```javascript
{
  userIds: String[], //팔로우한 유저 ID 목록
}
```
query
```javascript
{
  cursor?: String,
  limit?: Number,
}
```

<br>

#### Res
- **Success**
```javascript
{
  followers: {
    nickname: String,
    profileImg: String,
    followers: String[],
    followings: String[],
    reviewPercentage: Number,
    uid: String,
    productIds: String[]
  }[],
  message: "팔로워 목록 조회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **팔로우한 유저 ID 목록이 없는 경우 (error code: 422)**
```javascript
{
 message: "팔로워 유저 ID 목록이 존재하지 않아요."
}
```

&ensp; &ensp; **유저 팔로워 목록이 없는 경우 (error code: 404)**
```javascript
{
 message: "팔로워 목록이 존재하지 않아요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message: "팔로워 목록 조회에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 2-4. 프로필 팔로잉 목록 조회
#### API
```javascript
POST /api/profile/followings
```

<br>

#### Req
body( json )
```javascript
{
  userIds: String[], // 팔로잉한 유저 ID 목록
}
```

query
```javascript
{
  cursor?: String,
  limit?: Number,
}
```

<br>

#### Res
- **Success**
```javascript
{
  followings: {
    nickname: String,
    profileImg: String,
    followers: String[],
    followings: String[],
    reviewPercentage: Number,
    uid: String,
    productIds: String[]
  }[],
  message: "팔로잉한 목록 조회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **팔로잉 유저 ID 목록이 없는 경우 (error code: 422)**
```javascript
{
 message: "팔로잉 유저 ID 목록이 존재하지 않아요."
}
```

&ensp; &ensp; **유저 팔로잉 목록이 없는 경우 (error code: 404)**
```javascript
{
 message: "팔로잉 목록이 존재하지 않아요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message: "팔로잉 목록 조회에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 2-5. 프로필 상품 목록 조회
#### API
```javascript
POST /api/profile/product?category={category}&limit={limit}&cursor={cursor}
```

<br>

### Req
body( json )
```javascript
{
 productIds: String[],
}
```

query
```javascript
{
  category?: String,
  cursor?: String,
  limit?: Number,
}
```

<br>

### Res
- **Success**
```javascript
{
  products: {
  _id: String,
  name: String,
  description: String,
  uid: String,
  createdAt: String,
  status: String,
  block: Boolean,
  imgData: [{name:String , url: String }],
  price: Number,
  location: String,
  sellType: String,
  category: String,
  }[],
  message: "유저 상품 목록 조회에 성공했어요."
}
```

- **Fail**

&ensp; &ensp; **상품 ID 목록이 없는 경우 (error code: 422)**
```javascript
{
 message: "유저 상품 ID 목록이 없어요."
}
```

&ensp; &ensp; **유저 상품 목록이 없는 경우 (error code: 404)**
```javascript
{
 message: "유저 상품 목록이 존재하지 않아요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message: "유저 상품 목록 조회에 실패했어요.\n잠시 후 다시 시도해주세요"
}
```

<br>

### 2-6. 프로필 찜 목록 조회
#### API
```javascript
POST /api/profile/wish?cursor={cursor}&limit={limit}
```

#### Req
body( json )
```javascript
{
  wishProductIds: String[],
}

query
```javascript
{
  cursor?: String,
  limit?: Number,
}
```

<br>

#### Res
- **Success**
```javascript
{
  products: {
    _id: String,
    price: Number,
    name: String,
    imgData: { url: String, name: String },
    createdAt: String,
    location: Strig,
  },
  message: "찜 목록 조회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **찜 목록 ID가 없는 경우 (error code: 422)**
```javascript
{
 message: "찜 목록 ID가 필요합니다."
}
```

&ensp; &ensp; **찜 목록이 없을 시 (error code: 404)**
```javascript
{
 message: "찜 목록이 없어요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message: "찜 목록 조회에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

### 2-7. 유저 찜 목록 삭제
#### API
```javascript
DELETE /api/profile/wish
```

<br>

#### Req
body( json )
```javascript
{
   wishProductIds: String[],
}
```

<br>

#### Res
- **Success**
```javascript
{
  wishProductIds: String[],
  message: "찜 목록 삭제에 성공했어요."
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **찜 목록 ID가 없는 경우 (error code: 422)**
```javascript
{
 message: "삭제할 찜 목록 ID가 없어요."
}
```

&ensp; &ensp; **찜 목록 삭제 실패 시 (error code: 500)**
```javascript
{
 message: "찜 목록 삭제에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message: "찜 목록 삭제에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 2-8. 유저 프로필 조회
#### API
```javascript
GET /api/:uid/profile
```

<br>

#### Req
query
```javascript
{
  uid: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  profile: {
    nickname: String,
    profileImg: String,
    introduct: String,
    productIds: String[],
    saleCount: Number,
    purchaseCount: Number,
    transactionCount: Number,
    followers: String[],
    followings: String[],
    reviewInfo: {
      totalReviewCount: Number,
      totalReviewScore: Number,
      reviewTags: Number[],
      reviewPercentage: Number,
    },
    uid: String,
  },
  message: "유저 프로필 조회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **유저 ID가 없는 경우 (error code: 500)**
```javascript
{
 message: "유저 ID가 없어요."
}
```

&ensp; &ensp; **존재하지 않는 유저인 경우 (error code: 404)**
```javascript
{
 message: "유저가 존재하지 않아요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"유저 프로필 조회에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 2-9. 유저 팔로우
#### API
```javascript
POST /api/profile/:uid/follow
```

<br>

#### Req
query
```javascript
{
  uid: String
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "유저 팔로우에 성공했어요."
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **유저 ID가 없는 경우 (error code: 422)**
```javascript
{
 message:"팔로우할 유저 ID가 없어요."
}
```

&ensp; &ensp; **존재하지 않는 유저인 경우 (error code: 404)**
```javascript
{
 message:"유저가 존재하지 않아요."
}
```

&ensp; &ensp; **자신을 팔로우한 경우 (error code: 409)**
```javascript
{
 message:"자신을 팔로우 할 수 없어요."
}
```

&ensp; &ensp; **이미 팔로우한 유저인 경우 (error code: 409)**
```javascript
{
 message:"이미 팔로우한 유저입니다."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"유저 팔로우에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 2-10. 유저 언팔로우
#### API
```javascript
POST /api/profile/:uid/follow
```

<br>

#### Req
query
```javascript
{
  uid: String
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "유저 언팔로우에 성공했어요."
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **유저 ID가 없는 경우 (error code: 422)**
```javascript
{
 message:"언팔로우할 유저 ID가 없어요."
}
```

&ensp; &ensp; **존재하지 않는 유저인 경우 (error code: 404)**
```javascript
{
 message:"유저가 존재하지 않아요."
}
```

&ensp; &ensp; **자신을 언팔로우한 경우 (error code: 409)**
```javascript
{
 message:"자신을 언팔로우 할 수 없어요."
}
```

&ensp; &ensp; **이미 언팔로우한 유저인 경우 (error code: 409)**
```javascript
{
 message:"이미 언팔로우한 유저입니다."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"유저 언팔로우에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 2-11. 유저 리뷰 목록 조회
#### API
```javascript
GET /api/profile/:uid/review
```

#### Req
query
```javascript
{
  uid: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  reviews: {
    reviewTags: Number[],
    sellerId: String,
    _id: String,
    reviewScore: Number,
    productName: String,
    productId: String,
    reviewContent: String,
    createdAt: String,
    reviewer: {
      nickname: String,
      profileImg: String,
      uid: String,
    },
  },
  message: "리뷰 목록 조회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **유저 ID가 없는 경우 (error code: 422)**
```javascript
{
 message:"유저 ID가 없어요."
}
```

&ensp; &ensp; **존재하지 않는 유저인 경우 (error code: 404)**
```javascript
{
 message:"유저가 존재하지 않아요."
}
```

&ensp; &ensp; **리뷰 목록이 없는 경우 (error code: 404)**
```javascript
{
 message:"리뷰 목록이 없어요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"리뷰 목록 조회에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

## 3. 상품

### 3-1. 상품 조회
#### API
```javascript
GET /api/product?cursor={cursor}&limit={limit}&category={category}&location={location}
```

<br>

#### Req
query
```javascript
{
  cursor?: String,
  category?: String,
  limit?: Number,
  location?: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  products: {
  _id: String,
  name: String,
  description: String,
  uid: String,
  createdAt: String,
  status: String,
  block: Boolean,
  imgData: { url: String, url: String },
  price: Number,
  location: String,
  sellType: String,
  category: String,
 }[],
  message:"상품 조회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
 message:"상품이 존재하지 않아요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"리뷰 목록 조회에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-2. 상품 검색
#### API
```javascript
GET /api/product/search?cursor={cursor}&limit={limit}&category={category}&keyword={keyword}
```

<br>

#### Req
query
```javascript
{
  cursor?: String,
  category?: String,
  limit?: Number,
  keyword?: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  products: {
  _id: String,
  name: String,
  description: String,
  uid: String,
  createdAt: String,
  status: String,
  block: Boolean,
  imgData: { url: String, url: String },
  price: Number,
  location: String,
  sellType: String,
  category: String,
 }[],
  message: "검색에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **검색어가 없는 경우 (error code: 422)**
```javascript
{
 message:"검색어가 존재하지 않아요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
 message:"상품이 존재하지 않아요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"검색에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-3. 오늘의 상품 조회
#### API
```javascript
GET /api/product/today?cursor={cursor}&limit={limit}
```

<br>

#### Req
query
```javascript
{
  cursor?: String,
  limit?: Number,
}
```

<br>

#### Res
- **Success**
```javascript
{
  products: {
  _id: String,
  name: String,
  description: String,
  uid: String,
  createdAt: String,
  status: String,
  block: Boolean,
  imgData: { url: String, url: String },
  price: Number,
  location: String,
  sellType: String,
  category: String,
 }[],
  message: "상품 조회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
 message:"오늘의 상품이 존재하지 않아요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 조회에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-4. 상품 업로드
#### API
```javascript
POST /api/product/upload
```

<br>

#### Req
body( json )
```javascript
{
  productData: {
    name: String,
    description: String,
    uid: String,
    imgData: { url: String, name: String },
    price: Number,
    location: String,
    sellType: String,
    category: String,
    condition: String,
    returnPolicy: String,
    transaction: String,
    deliveryFee: String,
  },
}
```

<br>

#### Res
- **Success**
```javascript
{
  product: {
    name: String,
    description: String,
    uid: String,
    imgData: { url: String, name: String },
    price: Number,
    location: String,
    sellType: String,
    category: String,
    condition: String,
    returnPolicy: String,
    transaction: String,
    deliveryFee: String,
  },
  message: "상품 등록에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **필수 입력 값이 없거나 유효하지 않은 값이 있는 경우 (error code: 422)**
```javascript
{
  message: "유효하지 않은 값이 있어요.",
  error: String[], // 에러가 발생한 값들
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 등록에 실패하였어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-5. 상품 상세
#### API
```javascript
GET /api/product/:productId
```

<br>

#### Req
query 
```javascript
{
  productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  productData: {
    _id: String,
    name: String,
    description: String,
    uid: String,
    createdAt: String,
    status: String,
    block: Boolean,
    reportCount: Number,
    reportUserIds: String[],
    wishCount: Number,
    wishUserIds: String[],
    viewCount: Number,
    imgData: { url: String, name: String },
    price: Number,
    location: String,
    sellType: String,
    category: String,
    condition: String,
    returnPolicy: String,
    transaction: String,
    deliveryFee: String,
  },
  message: "상품 조회에 성공했어요."
}
```

- **Fail**

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요.",
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
 message:"상품이 존재하지 않아요."
}
```

&ensp; &ensp; **블라인드 처리된 상품인 경우 (error code: 409)**
```javascript
{
 message:"신고에 의해 블라인드 처리된 상품이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 조회에 실패하였어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-6. 상품 수정

#### API
```javascript
PATCH /api/product/:productId
```

<br>

#### Req
body( json )
```javascript
{
  productEditData: {
    name?: String,
    description?: String,
    imgData?: { url: String, name: String },
    price?: Number,
    location?: String,
    sellType?: String,
    category?: String,
    condition?: String,
    returnPolicy?: String,
    transaction?: String,
    deliveryFee?: String,
  },
}
```

query
```javascript
{
  productId: String
}
```

<br>

#### Res
- **Success**
```javascript
{
  product: {
    _id: String,
    name: String,
    description: String,
    uid: String,
    createdAt: String,
    status: String,
    block: Boolean,
    reportCount: Number,
    reportUserIds: String[],
    wishCount: Number,
    wishUserIds: String[],
    viewCount: Number,
    imgData: { url: String, name: String },
    price: Number,
    location: String,
    sellType: String,
    category: String,
    condition: String,
    returnPolicy: String,
    transaction: String,
    deliveryFee: String,
  },
  message: "상품 수정에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품 수정 정보가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 수정 정보가 없어요."
}
```

&ensp; &ensp; **상품 판매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요.\n로그인 정보를 확인해주세요."
}
```

&ensp; &ensp; **거래중인 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래중인 상품은 수정할 수 없어요.",
}
```

&ensp; &ensp; **판매된 상품인 경우 (error code: 409)**
```javascript
{
  message: "판매된 상품은 수정할 수 없어요.",
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 수정에 실패하였어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-7. 상품 삭제
#### API
```javascript
DELETE /api/product/:productId
```

<br>

#### Req
query
```javascript
{
  productId: String
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품이 삭제됬어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요."
}
```

&ensp; &ensp; **상품 판매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요.\n로그인 정보를 확인해주세요."
}
```

&ensp; &ensp; **거래중인 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래중인 상품은 삭제할 수 없어요.",
}
```

&ensp; &ensp; **판매된 상품인 경우 (error code: 409)**
```javascript
{
  message: "판매된 상품은 삭제할 수 없어요.",
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 삭제에 실패하였어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-8. 상품 구매
#### API
```javascript
POST /api/product/:productId/purchase
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 구매에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요."
}
```

&ensp; &ensp; **거래중인 상품인 경우 (error code: 409)**
```javascript
{
  message: "이미 거래중인 상품이에요.",
}
```

&ensp; &ensp; **판매된 상품인 경우 (error code: 409)**
```javascript
{
  message: "이미 판매된 상품이에요.",
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "판매 상품 거래 정보가 없어요.",
}
```

&ensp; &ensp; **상품 구매에 실패한 경우 (error code: 500)**
```javascript
{
 message:"상품 구매에 실패하였어요.\n잠시 후 다시 시도해주세요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 구매에 실패하였어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-9. 상품 신고

#### API
```javascript
PATCH /api/product/:productId/report
```

<br>

#### Req
query
```javascript
{
  productId: String
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 신고에 성공했어요.",
}
```

&ensp; &ensp; **상품이 블라인드 처리된 경우**
```javascript
{
  message: "상품 신고가 누적되어 블라인드 처리되었어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요."
}
```

&ensp; &ensp; **이미 판매된 상품인 경우" (error code: 409)**
```javascript
{
  message: "이미 판매된 상품은 신고할 수 없어요."
}
```

&ensp; &ensp; **이미 신고한 상품인 경우 (error code: 409)**
```javascript
{
  message: "이미 신고한 상품이에요."
}
```

&ensp; &ensp; **본인 상품을 신고한 경우 (error code: 409)**
```javascript
{
  message: "본인 상품은 신고할 수 없어요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 신고에 실패하였어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-10. 상품 리뷰 조회

#### API
```javascript
POST /api/product/:productId/review
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  review: {
    reviewScore: Number,
    reviewTags: Number[],
    reviewContent: String,
    reviewer: {
      nickname: String,
      profileImg: String,
    }
  },
  message: "상품 리뷰 조회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **리뷰가 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품 리뷰가 없어요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 리뷰 조회에 실패하였어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-11. 상품 리뷰 작성
#### API
```javascript
GET /api/product/:productId/review
```

<br>

#### Req
body( json )
```javascript
   reviewData: {
     reviewScore: Number,
     reviewContent: String,
     reviewTags?: Number[],
   }
```

query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 리뷰 작성에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **필수 입력 값이 없거나 유효하지 않은 값이 있는 경우 (error code: 422)**
```javascript
{
  message: "유효하지 않은 값이 있어요."
  error: String[], // 에러가 발생한 값들
}
```

&ensp; &ensp; **상품 구매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 리뷰 작성에 실패하였어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-12. 상품 찜

#### API
```javascript
PATCH /api/product/:productId/wish
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품을 찜했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **존재하지 않는 유저인 경우 (error code: 404)**
```javascript
{
  message: "유저가 존재하지 않아요." 
}
```

&ensp; &ensp; **이미 찜한 상품인 경우 (error code: 409)**
```javascript
{
  message: "이미 찜한 상품이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 찜에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-13 상품 찜해제

#### API
```javascript
DELECTE /api/product/:productId/wish
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품을 찜 삭제에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **존재하지 않는 유저인 경우 (error code: 401)**
```javascript
{
  message: "유저가 존재하지 않아요." 
}
```

&ensp; &ensp; **찜한 상품이 아닌 경우 (error code: 409)**
```javascript
{
  message: "찜한 상품이 아니에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 찜 삭제에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-14. 상품 조회수 갱신

#### API
```javascript
PATCH /api/product/:productId/view
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 조회수 갱신에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 조화수 갱신에 실패했어요."
}
```

<br>

### 3-15. 상품 구매 취소

#### API
```javascript
PATCH /api/product/:productId/purcahse/cancel
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**

&ensp; &ensp; **판매자가 취소요청을 확인한 경우**
```javascript
{
  message: "상품 구매 취소요청에 성공했어요.",
}
```

&ensp; &ensp; **판매자가 취소요청을 확인하지 않은 경우**
```javascript
{
  message: "상품 구매 취소에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 구매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **취소 사유가 없는 경우 (error code: 422)**
```javascript
{
  message: "취소 사유가 입력되지 않았어요." 
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **구매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 구매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **이미 취소 요청한 상품인 경우(error code: 409)**
```javascript
{
  message: "이미 취소 요청한 상품이에요." 
}
```

&ensp; &ensp; **반품을 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "반품 요청한 상품이에요." 
}
```

&ensp; &ensp; **거래가 완료된 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래가 완료된 상품이에요." 
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 판매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **판매자가 이미 전달한 상품인 경우 (error code: 409)**
```javascript
{
  message: "판매자가 전달한 상품은 취소할 수 없어요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 구매 취소에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-16. 상품 구매 취소 철회

#### API
```javascript
PATCH /api/product/:productId/purcahse/cancel/withdrawal
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 구매 취소 철회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 구매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **구매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 구매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **취소 요청한 상품이 아닌 경우 (error code: 409)**
```javascript
{
  message: "취소 요청한 상품이 아니에요." 
}
```

&ensp; &ensp; **반품을 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "반품 요청한 상품이에요." 
}
```

&ensp; &ensp; **거래가 완료된 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래가 완료된 상품이에요." 
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 판매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 구매 취소 철회에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-17. 상품 인수 확인

#### API
```javascript
PATCH /api/product/:productId/purcahse/product-receipt-confirmation
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 인수를 확인했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 구매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **구매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 구매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **취소 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "취소 요청한 상품이에요." 
}
```

&ensp; &ensp; **반품을 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "반품 요청한 상품이에요." 
}
```

&ensp; &ensp; **거래가 완료된 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래가 완료된 상품이에요." 
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 판매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **이미 인수 확인한 상품인 경우 (error code: 409)**
```javascript
{
  message: "이미 상품인수을 확인한 상품이에요."
}
```

&ensp; &ensp; **인수 확인 단계가 아닌 상품인 경우 (error code: 409)**
```javascript
{
  message: "상품 인수단계가 아닌 상품이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 인수 확인에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-18. 상품 반품

#### API
```javascript
PATCH /api/product/:productId/purcahse/return
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 반품 요청에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 구매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **반품이 불가한 상품인 경우 (error code: 404)**
```javascript
{
  message: "반품이 불가한 상품이에요" 
}
```

&ensp; &ensp; **구매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 구매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **취소 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "취소 요청한 상품이에요." 
}
```

&ensp; &ensp; **이미 반품을 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "이미 반품 요청한 상품이에요." 
}
```

&ensp; &ensp; **거래가 완료된 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래가 완료된 상품이에요." 
}
```

&ensp; &ensp; **상품 반품이 가능한 단계가 아닌 경우 (error code: 409)**
```javascript
{
  message: "상품 반품은 상품을 전달받은 후 가능해요."
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 판매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 반품 요청에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-19. 상품 반품 철회

#### API
```javascript
PATCH /api/product/:productId/purcahse/return/withdrawal
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 반품 철회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 구매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **구매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 구매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **취소 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "취소 요청한 상품이에요." 
}
```

&ensp; &ensp; **반품을 요청한 상품이 아닌 경우 (error code: 409)**
```javascript
{
  message: "반품 요청한 상품이 아니에요." 
}
```

&ensp; &ensp; **거래가 완료된 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래가 완료된 상품이에요." 
}
```

&ensp; &ensp; **상품 반품이 철회가 가능한 단계가 아닌 경우 (error code: 409)**
```javascript
{
  message: "반품 철회가 가능한 단계가 아니에요."
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 판매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 반품 요청에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-20. 반품 상품 전달 확인

#### API
```javascript
PATCH /api/product/:productId/purcahse/return/delivery-confirmation
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "반품 상품 전달 확인에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 구매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **구매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 구매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **취소 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "취소 요청한 상품이에요." 
}
```

&ensp; &ensp; **반품을 요청한 상품이 아닌 경우 (error code: 409)**
```javascript
{
  message: "반품 요청한 상품이 아니에요." 
}
```

&ensp; &ensp; **거래가 완료된 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래가 완료된 상품이에요." 
}
```

&ensp; &ensp; **이미 반품 상품 전달을 확인한 경우** (error code: 409)**
```javascript
{
  message: "이미 반품 상품 전달을 확인한 상품이에요."
}
```

&ensp; &ensp; **반품 상품 전달 확인 단계가 아닌 경우 (error code: 409)**
```javascript
{
  message: "반품 상품 전달 확인 단계가 아니에요." 
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 판매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"반품 상품 전달 확인에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-21. 상품 구매 요청 확인

#### API
```javascript
PATCH /api/product/:productId/sales/purchase-request-confirmation
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 구매 요청 확인에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 판매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **구매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 구매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **취소 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "구매자가 취소 요청한 상품이에요." 
}
```

&ensp; &ensp; **반품을 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "구매자가 반품 요청한 상품이에요." 
}
```

&ensp; &ensp; **거래가 완료된 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래가 완료된 상품이에요." 
}
```

&ensp; &ensp; **이미 구매 요청을 확인한 상품인 경우** (error code: 409)**
```javascript
{
  message: "이미 상품 구매 요청을 확인한 상품이에요."
}
```

&ensp; &ensp; **상품 구매 요청 확인 단계가 아닌 경우 (error code: 409)**
```javascript
{
  message: "상품 구매요청확인 단계가 아닌 상품이에요." 
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 판매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 구매 요청 확인에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-22. 상품 구매 요청 거절

#### API
```javascript
PATCH /api/product/:productId/sales/purchase-request-reject
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 구매 요청 거절에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 판매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **상품 구매 요청 거절 사유가 없는 경우 (error code: 422)**
```javascript
{
  message: "구매 요청 거절 사유가 존재하지 않아요." 
}
```

&ensp; &ensp; **구매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 구매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **취소 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "구매자가 취소 요청한 상품이에요." 
}
```

&ensp; &ensp; **반품을 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "구매자가 반품 요청한 상품이에요." 
}
```

&ensp; &ensp; **거래가 완료된 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래가 완료된 상품이에요." 
}
```

&ensp; &ensp; **상품 구매 요청 취소 단계가 아닌 경우 (error code: 409)**
```javascript
{
  message: "구매 요청 취소 단계가 아니에요." 
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 판매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 구매 요청 거절에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-23. 상품 전달 확인

#### API
```javascript
PATCH /api/product/:productId/sales/delivery-confirmation
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 전달 확인에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 판매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **구매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 구매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **취소 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "구매자가 취소 요청한 상품이에요." 
}
```

&ensp; &ensp; **반품을 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "구매자가 반품 요청한 상품이에요." 
}
```

&ensp; &ensp; **거래가 완료된 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래가 완료된 상품이에요." 
}
```

&ensp; &ensp; **이미 전달한 상품인 경우 (error code: 409)**
```javascript
{
  message: "이미 전달한 상품이에요." 
}
```

&ensp; &ensp; **상품 전달 확인 단계가 아닌 경우 (error code: 409)**
```javascript
{
  message: "상품 전달 확인 단계가 아닌 상품이에요." 
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 판매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 전달 확인에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-24. 상품 취소 요청 확인

#### API
```javascript
PATCH /api/product/:productId/sales/return-confirmation
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 취소 요청 확인에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 판매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **구매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 구매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **취소 요청한 상품이 아닌 경우 (error code: 409)**
```javascript
{
  message: "구매자가 취소 요청한 상품이 아니에요." 
}
```

&ensp; &ensp; **반품을 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "구매자가 반품 요청한 상품이에요." 
}
```

&ensp; &ensp; **거래가 완료된 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래가 완료된 상품이에요." 
}
```

&ensp; &ensp; **상품 취소 확인 단계가 아닌 경우 (error code: 409)**
```javascript
{
  message: "상품 취소 확인 단계가 아닌 상품이에요." 
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 판매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 취소 요청 확인에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-25. 상품 취소 요청 거절

#### API
```javascript
PATCH /api/product/:productId/sales/cancel-reject
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 취소 요청 거절에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 판매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **구매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 구매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **취소 요청한 상품이 아닌 경우 (error code: 409)**
```javascript
{
  message: "구매자가 취소 요청한 상품이 아니에요." 
}
```

&ensp; &ensp; **반품을 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "구매자가 반품 요청한 상품이에요." 
}
```

&ensp; &ensp; **거래가 완료된 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래가 완료된 상품이에요." 
}
```

&ensp; &ensp; **상품 취소 거절 단계가 아닌 경우 (error code: 409)**
```javascript
{
  message: "상품 취소 거절 단계가 아닌 상품이에요." 
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 판매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 취소 요청 거절에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-26. 상품 반품 요청 확인

#### API
```javascript
PATCH /api/product/:productId/sales/return-confirmation
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 반품 요청 확인에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 판매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **구매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 구매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **취소 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "구매자가 취소 요청한 상품이에요." 
}
```

&ensp; &ensp; **반품을 요청한 상품이 아닌 경우 (error code: 409)**
```javascript
{
  message: "구매자가 반품 요청한 상품이 아니에요." 
}
```

&ensp; &ensp; **거래가 완료된 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래가 완료된 상품이에요." 
}
```

&ensp; &ensp; **이미 반품 요청을 확인한 상품인 경우 (error code: 409)**
```javascript
{
  message: "이미 반품 요청이 확인된 상품이에요." 
}
```

&ensp; &ensp; **상품 반품 요청 확인 단계가 아닌 경우 (error code: 409)**
```javascript
{
  message: "상품 반품 요청 확인 단계가 아니에요." 
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 판매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 반품 요청 확인에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 3-27. 상품 반품 요청 거절

#### API
```javascript
PATCH /api/product/:productId/sales/return-reject
```

<br>

#### Req
query
```javascript
{
 productId: String,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "상품 반품 요청 거절에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 판매자가 아닌 경우 (error code: 401)**
```javascript
{
  message: "잘못된 요청이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요."
}
```

&ensp; &ensp; **상품이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "상품이 존재하지 않아요." 
}
```

&ensp; &ensp; **상품 반품 거절 사유가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 반품 거절 사유가 존재하지 않아요."
}
```

&ensp; &ensp; **구매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 구매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **취소 요청한 상품인 경우 (error code: 409)**
```javascript
{
  message: "구매자가 취소 요청한 상품이에요." 
}
```

&ensp; &ensp; **반품을 요청한 상품이 아닌 경우 (error code: 409)**
```javascript
{
  message: "구매자가 반품 요청한 상품이 아니에요." 
}
```

&ensp; &ensp; **거래가 완료된 상품인 경우 (error code: 409)**
```javascript
{
  message: "거래가 완료된 상품이에요." 
}
```

&ensp; &ensp; **반품 거절 단계가 아닌 경우 (error code: 409)**
```javascript
{
  message: "반품 상품 확인 후 반품 거절이 가능해요." 
}
```

&ensp; &ensp; **판매 상품 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "거래중인 판매 상품 정보가 없어요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"상품 반품 요청 거절에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

## 4. 거래 정보
### 4-1. 판매 거래 정보 조회

#### API
```javascript
GET /api/trading/sales?cursor={cursor}&limit={limt}&status={status}&search={search}
```

<br>

#### Req
query
```javascript
{
 status: String, 
 search?: String, 
 cursor?: String, 
 limit?: Number,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "(거래중 or 거래완료 or 취소/반품 or 취소/반품 거절)목록 조회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **올바르지 않은 status 값인 경우 (error code: 422)**
```javascript
{
  message: "올바르지 않은 status이에요."
}
```

&ensp; &ensp; **상품 판매 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "(거래중 or 거래완료 or 취소/반품 or 취소/반품 거절)목록이 없어요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"(거래중 or 거래완료 or 취소/반품 or 취소/반품 거절) 목록 조회에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 4-2. 구매 거래 정보 조회

#### API
```javascript
GET /api/trading/purchase?cursor={cursor}&limit={limt}&status={status}&search={search}
```

<br>

#### Req
query
```javascript
{
 status: String, 
 search?: String, 
 cursor?: String, 
 limit?: Number,
}
```

<br>

#### Res
- **Success**
```javascript
{
  message: "(거래중 or 거래완료 or 취소/반품 or 취소/반품 거절)목록 조회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **올바르지 않은 status 값인 경우 (error code: 422)**
```javascript
{
  message: "올바르지 않은 status이에요."
}
```

&ensp; &ensp; **상품 구매 거래 정보가 없는 경우 (error code: 404)**
```javascript
{
  message: "(거래중 or 거래완료 or 취소/반품 or 취소/반품 거절)목록이 없어요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
 message:"(거래중 or 거래완료 or 취소/반품 or 취소/반품 거절) 목록 조회에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

## 5. 채팅
### 5-1. 채팅방 조회
#### API
```javascript
POST /api/chat
```

<br>

#### Req
body( json )
```javascript
{
  productId: String,
  userId: String,
}
```

<br>

#### Res
- **Success**

**채팅방이 이미 존재하는 경우**
```javascript
{
  message: "채팅방 조회에 성공했어요.",
  chatRoomId: String, 
}
```

**채팅방이 존재하지 않는 경우**
```javascript
{
  message: "채팅방 생성 및 조회에 성공했어요.",
  chatRoomId: String, 
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **상품 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "상품 ID가 없어요." 
}
```

&ensp; &ensp; **유저 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "유저 ID가 없어요." 
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "채팅방 생성/조회에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 5-2. 채팅방 삭제

#### API
```javascript
DELETE /api/chat/:chatRoomId
```

<br>

#### Req
query
```javascript
{
  chatRoomId: String,
}
```

<br>

#### Res
- **Success**

```javascript
{
  message: "채팅방 삭제에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **채팅방 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "채팅방 ID가 없어요." 
}
```

&ensp; &ensp; **채팅방이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "존재하지 않는 채팅방이에요."
}
```

&ensp; &ensp; **채팅방 인원이 존재하는 경우 (error code: 409)**
```javascript
{
  message: "채팅방 참여 인원이 있어 채팅방을 삭제할 수 없어요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "채팅방 삭제에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 5-3. 채팅방 입장

#### API
```javascript
PATCH /api/chat/:chatRoomId/join
```

<br>

#### Req
query
```javascript
{
  chatRoomId: String,
}
```

<br>

#### Res
- **Success**

```javascript
{
  message: "채팅방 입장에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **채팅방 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "채팅방 ID가 없어요." 
}
```

&ensp; &ensp; **채팅방이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "존재하지 않는 채팅방이에요."
}
```

&ensp; &ensp; **채팅방 권한이 없는 유저인 경우 (error code: 403)**
```javascript
{
  message: "잘못된 접근이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "채팅방 입장에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 5-4. 채팅방 퇴장

#### API
```javascript
PATCH /api/chat/:chatRoomId/exit
```

<br>

#### Req
query
```javascript
{
  chatRoomId: String,
}
```

<br>

#### Res
- **Success**

```javascript
{
  message: "채팅방 퇴장에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **채팅방 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "채팅방 ID가 없어요." 
}
```

&ensp; &ensp; **채팅방이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "존재하지 않는 채팅방이에요."
}
```

&ensp; &ensp; **채팅방 권한이 없는 유저인 경우 (error code: 403)**
```javascript
{
  message: "잘못된 접근이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "채팅방 퇴장에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 5-5. 채팅방 나가기

#### API
```javascript
PATCH /api/chat/:chatRoomId/leave
```

<br>

#### Req
query
```javascript
{
  chatRoomId: String,
}
```

<br>

#### Res
- **Success**

```javascript
{
  message: "채팅방 나가기에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **채팅방 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "채팅방 ID가 없어요." 
}
```

&ensp; &ensp; **채팅방이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "존재하지 않는 채팅방이에요."
}
```

&ensp; &ensp; **채팅방 권한이 없는 유저인 경우 (error code: 403)**
```javascript
{
  message: "잘못된 접근이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "채팅방 나가기에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 5-6. 채팅방 메세지 전송

#### API
```javascript
POST /api/chat/:chatRoomId/message
```

<br>

#### Req
query
```javascript
{
  chatRoomId: String,
}
```

<br>

#### Res
- **Success**

```javascript
{
  message: "메세지 전송에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **채팅방 ID가 없는 경우 (error code: 422)**
```javascript
{
  message: "채팅방 ID가 없어요." 
}
```

&ensp; &ensp; **채팅 메세지가 없는 경우 (error code: 422)**
```javascript
{
  message: "전송할 메세지가 없어요." 
}
```

&ensp; &ensp; **채팅방이 존재하지 않는 경우 (error code: 404)**
```javascript
{
  message: "존재하지 않는 채팅방이에요."
}
```

&ensp; &ensp; **채팅방 권한이 없는 유저인 경우 (error code: 403)**
```javascript
{
  message: "잘못된 접근이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "메세지 전송에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

## 6. 알림 메세지
### 6-1. 알림 메세지 조회

#### API
```javascript
GET /api/notification
```

<br>

#### Res
- **Success**

```javascript
{
  message: "알림 메세지 조회에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **접근 권한이 없는 유저인 경우 (error code: 403)**
```javascript
{
  message: "잘못된 접근이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "알림 메세지 조회에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 6-2. 알림 메세지 전체 삭제

#### API
```javascript
DELETE /api/notification
```

<br>

#### Res
body( json )
```javascript
{
  endKey: String, // 페이지네이션 범위 키
}
```

<br>

#### Res
- **Success**

```javascript
{
  message: "알림 메세지 삭제에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **endKey가 없는 경우 (error code: 422)**
```javascript
{
  message: "삭제 처리할 범위 키가 없어요."
}
```

&ensp; &ensp; **접근 권한이 없는 유저인 경우 (error code: 403)**
```javascript
{
  message: "잘못된 접근이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "알림 메세지 삭제에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 6-3. 알림 메세지 전체 읽음

#### API
```javascript
DELETE /api/notification
```

<br>

#### Res
body( json )
```javascript
{
  endKey: String, // 페이지네이션 범위 키
}
```

<br>

#### Res
- **Success**

```javascript
{
  message: "알림 메세지 삭제에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **endKey가 없는 경우 (error code: 422)**
```javascript
{
  message: "읽음 처리할 범위 키가 없어요."
}
```

&ensp; &ensp; **접근 권한이 없는 유저인 경우 (error code: 403)**
```javascript
{
  message: "잘못된 접근이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "알림 메세지 읽음 처리에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 6-4. 알림 메세지 삭제

#### API
```javascript
DELETE /api/notification/:messageId
```

<br>

#### Res
- **Success**

```javascript
{
  message: "알림 메세지 삭제에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **접근 권한이 없는 유저인 경우 (error code: 403)**
```javascript
{
  message: "잘못된 접근이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "알림 메세지 삭제에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>

### 6-5. 알림 메세지 읽음

#### API
```javascript
PATCH /api/notification/:messageId
```

<br>

#### Res
- **Success**

```javascript
{
  message: "알림 메세지 읽음 처리에 성공했어요.",
}
```

- **Fail**

&ensp; &ensp; **토큰이 만료된 경우 (error code: 401)**
```javascript
{
  message: "만료된 토큰이에요."
}
```

&ensp; &ensp; **접근 권한이 없는 유저인 경우 (error code: 403)**
```javascript
{
  message: "잘못된 접근이에요."
}
```

&ensp; &ensp; **기타 에러 발생 시 (error code: 500)**
```javascript
{
  message: "알림 메세지 읽음 처리에 실패했어요.\n잠시 후 다시 시도해주세요."
}
```

<br>






