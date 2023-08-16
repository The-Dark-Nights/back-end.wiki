
![image](https://github.com/The-Dark-Nights/back-end/assets/19159759/88ae9ec6-d619-4098-8909-dcb7d6be760e)

# Devigation의 인증 인가 과정

### OAuth2 and JWT

**전체 과정**

![image](https://github.com/The-Dark-Nights/back-end/assets/19159759/a0af54cc-1721-480d-93f5-fab7836ef56d)
![image](https://github.com/The-Dark-Nights/back-end/assets/19159759/17322fa4-3f8d-4cd4-b15a-b05edc0186df)

1. OAuth2 로그인 흐름은 사용자를 엔드포인트 `{server host}/oauth2/authorize/{provider}?redirect_uri=<redirect_uri_after_login>`로 전송하여 프런트엔드 클라이언트에서 시작됩니다.

<img width="1509" alt="CleanShot 2023-08-15 at 18 50 31@2x" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/0dc51452-4cec-456d-9886-7a1985370f3b">

2. 제공자 경로 매개변수는 github 하나입니다. (추후 추가될 수 있습니다.) redirect_uri는 OAuth2 공급자와의 인증이 성공하면 사용자가 리디렉션되는 URI입니다. 이는 OAuth2 redirectUri와 다릅니다.

3. 인증 요청을 수신하면 Spring Security의 OAuth2 클라이언트는 사용자를 제공된 공급자의 AuthorizationUrl로 리디렉션합니다.

<img width="1511" alt="CleanShot 2023-08-15 at 18 51 20@2x" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/719d0b5a-1364-4ed0-8053-1a696df91cb7">

4. 인증 요청과 관련된 모든 상태는 SecurityConfig에 지정된 authorizationRequestRepository를 사용하여 저장됩니다.
5. 이제 사용자는 공급자 페이지에서 앱에 대한 권한을 허용/거부합니다. 사용자가 앱에 대한 권한을 허용하면 공급자는 인증 코드와 함께 사용자를 콜백 URL `{server host}/oauth2/callback/{provider}`로 리디렉션합니다. 사용자가 권한을 거부하면 동일한 callbackUrl로 리디렉션되지만 오류가 발생합니다.

> 오류에 대한 자세한 설명은 아래 **JWT 토큰 유효성 검증**을 참고해주세요.


<img width="1510" alt="CleanShot 2023-08-15 at 18 53 12@2x" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/d04a16aa-74c9-4865-a871-9c6dc60c959d">


6. OAuth2 콜백에서 오류가 발생하면 Spring 보안은 위의 SecurityConfig에 지정된 oAuth2AuthenticationFailureHandler를 호출합니다.
7. OAuth2 콜백이 성공하고 인증 코드가 포함되어 있으면 Spring Security는 authorization_code를 access_token으로 교환하고 위의 SecurityConfig에 지정된 customOAuth2UserService를 호출합니다.
8. customOAuth2UserService는 인증된 사용자의 세부 정보를 검색하고 데이터베이스에 새 항목을 생성하거나 동일한 id로 기존 항목을 업데이트합니다.
9. 마지막으로 oAuth2AuthenticationSuccessHandler가 호출됩니다. 사용자에 대한 JWT 인증 토큰을 생성하고 쿼리 문자열의 JWT 토큰과 함께 사용자를 redirect_uri로 보냅니다.
<img width="1512" alt="CleanShot 2023-08-15 at 18 53 52@2x" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/50341cb9-2d5b-48ff-b283-d62b96377012">

❗️ 발행한 JWT access token의 유효 시간은 2시간입니다. 2시간이 지났을 경우 재로그인을 해야 합니다.    
❗️ 현재 refresh token은 발급하지 않습니다. 추후 작업 내용에 따라 추가할 예정입니다.

**JWT 토큰**
아래 이미지는 JWT 토큰의 예시입니다. ( [jwt.io](https://jwt.io) )
![image](https://github.com/The-Dark-Nights/back-end/assets/19159759/51d9fd5d-06fa-41e0-a916-bac86f829576)
JWT 에는 아래와 같은 정보가 담겨져 있습니다.

``` json
{
"sub" : "<사용자의 id>",
"role" : "<사용자의 role>",
"iat" : "토큰의 발급 날짜,시간",
"exp" : "토큰의 만료 날짜,시간"
}
```

![image](https://github.com/The-Dark-Nights/back-end/assets/19159759/463a7fec-266d-4013-bfca-c81e91cac0f4)

* 위 access token을 로컬 스토리지에 저장하는 것은 클라이언트에서 처리한 것입니다.

**JWT 토큰 유효성 검증**

JWT 토큰을 검증하여 유효하지 않을 경우 `401 Unauthorized` 상태 코드를 응답합니다. 그리고 상세한 에러 내용은 body의 message에 출력됩니다.

``` json
//error code 예시
{
"error" : "Unauthorized",
"message" : "<JWT 토큰의 유효성 검증에 실패한 이유>",
"path" : "<클라이언트에서 호출한 path>",
"status" : "401",
"get_new_token_url" "<access token을 재발급받을 수 있는 api url>" // (추가 예정)
}
```

- JWT 토큰의 유효시간이 만료될 때
<img width="758" alt="CleanShot 2023-08-15 at 18 11 28@2x" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/44fc7358-f665-4325-945d-a0a6a6892ea0">

- JWT 서명이 로컬로 계산된 서명과 일치하지 않을 경우
<img width="1509" alt="CleanShot 2023-08-15 at 18 11 55@2x" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/35ab576d-e640-4afe-bcd0-1898f5cec21b">

- JWT 토큰의 서명 값이 잘못 입력 될때
<img width="1511" alt="CleanShot 2023-08-15 at 18 13 08@2x" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/31990eae-ed89-40ad-9bd4-9efd334c93b6">

# 추후 추가 작업 내용
1. (back-end) 클라이언트에서 헤더에 담아 보낸 access token이 만료될 경우 에러 응답 body에 access token을 재발급받을 수 있는 api를 같이 담아 전송합니다.
2. (back-end) access token을 재발급받을 수 있는 api를 개발합니다. (Spring Security에서 처리하지 않고 Auth Controller 단에서 새로운 API를 생성합니다.)
3. (front-end) access token이 만료될 경우 access token을 재발급받을 수 있는 api를 호출한 후 access token을 업데이트합니다.