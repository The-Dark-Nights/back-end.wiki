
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

# 2023.08.19 Update 
위 방식으로 Spring Security의 Filter 예외처리를 하게 되면 문제점이 발생합니다.
``` java
.antMatchers("/", "/error","/favicon.ico", "/**/*.png", "/**/*.gif", "/**/*.svg", "/**/*.jpg", "/**/*.html", "/**/*.css", "/**/*.js")
    .permitAll()
.antMatchers("/swagger", "/swagger-ui.html", "/swagger-ui/**", "/api-docs", "/api-docs/**", "/v3/api-docs/**")
    .permitAll()
.antMatchers("/login/**","/auth/**", "/oauth2/**")
    .permitAll()
```
Spring Security의 `.permitAll()` 메소드는 모든 권한의 사용자들의 접근을 허용한다는 메소드입니다. 이 메소드가 동작하기 위해서는 사용자의 권한을 알아야 하고 JWT 토큰을 통해 사용자들의 권한을 얻을 수 있습니다. 하지만 `.permitAll()` 메소드가 들어간 url들은 JWT 토큰이 없어도 접근이 가능한 메소드들이어야 합니다. 이러한 문제점을 해결하기 위해서는 url들을 JWT 토큰이 없어도 접근이 가능하도록 하거나 모든 사용자들이 url 요청 시 방문자들 권한을 주는 JWT 토큰을 발급해주어야 합니다.     
저희는 두번째 방법을 사용할 경우 JWT 토큰 내부에 저장할 사용자 Id가 없을 때 처리, JWT 토큰을 통해 사용자들의 정보를 조회 기능등 많은 부분에서 수정을 해야하므로, 첫번째 방법인 url들을 JWT 토큰이 없어도 접근이 가능하도록 하였습니다.

url들을 JWT 토큰이 없어도 접근이 가능하도록 하는 방법은 아래와 같습니다.

``` java
// SecurityConfiguration
...
    @Bean
    public WebSecurityCustomizer webSecurityCustomizer(){
        return web -> {
            web.ignoring()
                    .antMatchers(
                            "/", "/error","/favicon.ico", "/**/*.png",
                            "/**/*.gif", "/**/*.svg", "/**/*.jpg",
                            "/**/*.html", "/**/*.css", "/**/*.js"
                            )
                    .antMatchers(
                            "/swagger", "/swagger-ui.html", "/swagger-ui/**",
                            "/api-docs", "/api-docs/**", "/v3/api-docs/**"
                    )
                    .antMatchers(
                            "/login/**","/auth/**"
                    );
        };
...
```
하지만 위와 같은 방식으로 접근 제한을 해제할 경우 아래와 같은 WARN 이 발생합니다.
```
You are asking Spring Security to ignore Ant [...]. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
```
이 로그는 Spring Security 5.5.x 에 추가되었으며 [Spring Security GitHub Issue](https://github.com/spring-projects/spring-security/issues/10938) 에서 그 이유에 대해 답변을 확인할 수 있습니다.

간단히 정리해보자면 다음과 같습니다.

> web.ignoring() 은 Spring Security 가 해당 엔드포인트에 보안 헤더 또는 기타 보호 조치를 제공할 수 없음을 의미한다.    
> 따라서 authorizeHttpRequests permitAll 을 사용 할 경우 권한은 검증하지 않으면서 요청을 보호 할수 있으므로 권장된다.

이러한 문제로 인해 ant pattern을 이용한 ignore 처리를 하지 않고 `.permitAll()` 메소드를 통해 구현하였습니다.
수정된 Security Configuration은 다음과 같습니다.

``` java
@RequiredArgsConstructor
@EnableWebSecurity
public class SecurityConfiguration {

    private final CustomOAuth2UserService customOAuth2UserService;
    private final CustomOAuth2SuccessHandler oAuth2AuthenticationSuccessHandler;
    private final CustomOAuth2FailHandler oAuth2AuthenticationFailureHandler;
    private final CustomAccessDeniedHandler customAccessDeniedHandler;

    @Autowired
    @Qualifier("RestAuthenticationEntryPoint")
    AuthenticationEntryPoint authEntryPoint;
    private CustomTokenService customTokenService;
    private CustomUserDetailService customUserDetailService;
    private HandlerExceptionResolver resolver;


    AuthenticationExceptionFilter authenticationExceptionFilter(@Qualifier("handlerExceptionResolver") HandlerExceptionResolver resolver) {
        return new AuthenticationExceptionFilter(resolver);
    }

    TokenAuthenticationFilter tokenAuthenticationFilter(CustomTokenService customTokenService, CustomUserDetailService customUserDetailService) {
        return new TokenAuthenticationFilter(customTokenService, customUserDetailService);
    }

    @Bean
    public BCryptPasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public HttpCookieOAuth2AuthorizationRequestRepository cookieAuthorizationRequestRepository() {
        return new HttpCookieOAuth2AuthorizationRequestRepository();
    }

    @Bean
    @Order(0)
    public SecurityFilterChain exceptionSecurityFilterChain(HttpSecurity http) throws Exception {
        http
                .requestMatchers((matchers) ->
                        matchers
                                .antMatchers(
                            "/", "/error","/favicon.ico", "/**/*.png",
                            "/**/*.gif", "/**/*.svg", "/**/*.jpg",
                            "/**/*.html", "/**/*.css", "/**/*.js"
                            )
                            .antMatchers(
                            "/swagger", "/swagger-ui.html", "/swagger-ui/**",
                            "/api-docs", "/api-docs/**", "/v3/api-docs/**"
                            )
                            .antMatchers(
                                "/login/**","/auth/**"
                            )
                )
                .authorizeHttpRequests((authorize) -> authorize.anyRequest().permitAll())
                .csrf().disable()
                .requestCache().disable()
                .securityContext().disable()
                .sessionManagement().disable();

        return http.build();
    }
    @Bean
    @Order(1)
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {

        http
                .cors()
                .and()
                .sessionManagement()
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
                .and()
                .csrf()
                .disable()
                .formLogin()
                .disable()
                .exceptionHandling()
                .authenticationEntryPoint(authEntryPoint)
                .and()

                .authorizeRequests()
                    .antMatchers("/oauth2/**")
                        .permitAll()
                    .antMatchers("/blog/**")
                        .permitAll()
                    .antMatchers("/admin/**")
                        .hasRole(Role.BAN.name())
                    .and()
                .oauth2Login()
                    .authorizationEndpoint()
                        .baseUri("/oauth2/authorize")
                    .authorizationRequestRepository(cookieAuthorizationRequestRepository())
                    .and()
                    .redirectionEndpoint()
                        .baseUri("/oauth2/callback/*")
                        .and()
                    .userInfoEndpoint()
                        .userService(customOAuth2UserService)
                        .and()
                    .successHandler(oAuth2AuthenticationSuccessHandler)
                    .failureHandler(oAuth2AuthenticationFailureHandler);

        http
                .exceptionHandling()
                .accessDeniedHandler(customAccessDeniedHandler);

        http
                .addFilterBefore(tokenAuthenticationFilter(customTokenService, customUserDetailService), UsernamePasswordAuthenticationFilter.class)
                .addFilterBefore(authenticationExceptionFilter(resolver), TokenAuthenticationFilter.class);

        return http.build();
    }

}
```
Filter Chain을 2개를 설정하여 하나는 JWT 토큰을 검증하지 않는 Filter와 JWT 토큰을 검증하는 Filter를 구분하였습니다. 그리고 `@Order()` 어노테이션을 통해 두 Filter 간의 순서를 정해주었습니다.

### Don't use @Component Annotation In Custom filter
위 Security Configuration에서 또 다른 부분은 `TokenAuthenticationFilter`와 `AuthenticationExceptionFilter` 를 생성자 방식을 통해 사용한다는 점입니다. 그 이유는 
`TokenAuthenticationFilter`와 `AuthenticationExceptionFilter`에 @Component 어노테이션을 삭제하였기 때문입니다. 커스텀한 필터에 @Component를 삭제한 이유는 다음과 같습니다.

**Spring Security 구조**

Spring Boot 에서 Spring Security 는 두개의 필터 체인을 생성합니다. FilterChain(ApplicationFilterChain)과 SecurityFilterChain 입니다.

<img src="https://github.com/The-Dark-Nights/back-end/assets/19159759/e995b74d-f9b6-43fc-9c1b-02dee2121fc0" width="500" height="500"/>

왼쪽에 FilterChain 은 기존의 WAS 의 필터체인(ApplicationFilterChain)입니다. 오른쪽의 SecurityFilterChain 은 Spring Security 에서 사용하는 필터체인이고 실제 인증 절차가 진행됩니다.

간단하게 요약을 하면, SecurityFilterChain 이라는 기존 필터체인과 분리된 필터체인이 존재하는데, HTTP 요청을 가져와야 하기 때문에 특별한 필터(DelegatinFilterProxy)를 기존 WAS의 FilterChain 에 추가하여 SecurityFilterChain 으로 연결시켜 주는 역할을 하도록 한 것입니다.

필터가 요청을 받는 순서는 화살표와 같습니다. 요청은 ApplicationFilterChain의 순서대로 전달되다가 DelegatinFilterProxy 에서 SecurityFilterChain 로 전달되어 그 내부 필터들을 순서대로 지납니다. 그리고 다시 ApplicationFilterChain의 나머지 필터들로 전달됩니다.

SecurityFilterChain 를 통해 WAS 의 필터체인에서 분리되어 좀 더 Spring 스러운 환경에서 복잡한 필터링 조건을 추가하거나 세세한 작업을 할 수 있게 되어있습니다.

이러한 구조에서 SecurityFilterChain을 여러 개 설정하면 다음과 같은 그림이 됩니다.

<img src="https://github.com/The-Dark-Nights/back-end/assets/19159759/8595155a-d837-4ed0-b843-8cb62dae141c" width="500" height="500"/>

이때 @Component를 통해 Filter를 추가하게 되면 어느 FilterChain에 추가가 될까요?
```java
@Component
public class MyCustomFilter implement Filter {
   ...
}
```
위와 같이 @Component 어노테이션과 Filter 인터페이스를 이용하면 필터체인에 추가되는데, 이 경우 WAS의 ApplicationFilterChain에 추가됩니다.

<img src="https://github.com/The-Dark-Nights/back-end/assets/19159759/211268a7-e400-40e0-b3b1-abfa8174a1e8" width="500" height="500"/>

> 1. FilterRegistrationBean 을 통해 추가하는 경우도 WAS의 ApplicationFilterChain에 추가됩니다.
> 2. @ServletComponentScan 어노테이션과 @WebFilter 어노테이션을 통해 추가하는 경우도 WAS의 ApplicationFilterChain에 추가됩니다.

즉, @Component로 등록한 MyCustomFilter는 WAS의 ApplicationFilterChain 에 등록되어 있기 때문에 요청이 어느 SecurityFilterChain을 타든지와 무관하게 지나게 됩니다.
아래는 /api/** 경로에 대한 요청이라도 MyCustomFilter를 포함한 ApplicationFilterChain 의 모든 필터를 지나는 것을 보여줍니다.

![image](https://github.com/The-Dark-Nights/back-end/assets/19159759/53e3d713-240f-49b6-b816-4bb9395cafca)

위와 같은 Custom Filter의 추가방식으로 인해 @Component 어노테이션을 통한 Custom Filter추가를 제거하였습니다.

이러한 문제점을 해결하기 위해서는 MyCustomFilter를 SecurityFilterChain 에 넣으려면 HttpSecurity를 설정하는 곳에서 필터를 추가하면 됩니다. 추가하고자 하는 필터가 Spring Security 에서 제공하는 필터거나 이를 상속했다면, http.addFilter(new 필터()) 로 추가할 수 있습니다. 그렇지 않다면 addFilterAfter(new 필터(), 기존필터.class) 형식이나 addFilterBefore(new 필터(), 기존필터.class) 형식으로 추가할 수 있습니다.

``` java
// SecurityConfiguration
... 

AuthenticationExceptionFilter authenticationExceptionFilter(@Qualifier("handlerExceptionResolver") HandlerExceptionResolver resolver) {
        return new AuthenticationExceptionFilter(resolver);
    }

    TokenAuthenticationFilter tokenAuthenticationFilter(CustomTokenService customTokenService, CustomUserDetailService customUserDetailService) {
        return new TokenAuthenticationFilter(customTokenService, customUserDetailService);
    }
...

public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {

...

        http
                .addFilterBefore(tokenAuthenticationFilter(customTokenService, customUserDetailService), UsernamePasswordAuthenticationFilter.class)
                .addFilterBefore(authenticationExceptionFilter(resolver), TokenAuthenticationFilter.class);

        return http.build();
```
### 참고자료
- https://bitgadak.tistory.com/10
- https://velog.io/@csh0034/Spring-Security-Config-Refactoring
- https://frogand.tistory.com/208