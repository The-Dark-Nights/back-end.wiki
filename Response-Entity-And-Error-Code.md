# Error Code
Devigation의 백엔드는 인증, 인가 처리를 위해 Spring Security를 사용합니다. 

이 파트는 Security와 Oauth2 그리고 JWT 토큰을 사용한 인증, 인가 처리에서 발생하는 에러 핸들링과 다른 API의 에러 처리에 대한 내용을 정리하였습니다.

### Spring Security와 `@ControllerAdvice`

`@ControllerAdvice`

``` JAVA
@Target(ElementType.TYPE) 
@Retention(RetentionPolicy.RUNTIME) 
@Documented 
@Component 
public @interface ControllerAdvice {
    ... 
}
```
ControllerAdvice는 여러 컨트롤러에 대해 전역적으로 ExceptionHandler를 적용해줍니다. ControllerAdvice 어노테이션에는 @Component 어노테이션이 있어서 ControllerAdvice가 선언된 클래스는 스프링 빈으로 등록됩니다.    
그러므로 우리는 다음과 같이 전역적으로 에러를 핸들링하는 클래스를 만들어 어노테이션을 붙여줌으로써 에러 처리를 위임할 수 있습니다.

> **ControllerAdvice와 RestControllerAdvice**    
> Spring은 전역적으로 예외를 처리할 수 있는 `@ControllerAdvice`와 `@RestControllerAdvice` 어노테이션을 각각 Spring3.2, Spring4.3부터 제공하고 있습니다.    
> 두 개의 차이는 `@Controller`와 `@RestController`와 같은데, `@RestControllerAdvice`는 `@ControllerAdvice`와 달리 `@ResponseBody`가 붙어 있어 응답을 Json으로 내려준다는 점에서 다릅니다.

우리는 이러한 `@ControllerAdvice` 를 이용함으로써 다음과 같은 이점을 누릴 수 있습니다.
- 하나의 클래스로 모든 컨트롤러에 대해 전역적으로 예외 처리가 가능
- 직접 정의한 에러 응답을 일관성있게 클라이언트에게 내려줄 수 있음
- 별도의 try-catch문이 없어 코드의 가독성이 높아짐

**`@ControllerAdvice` 를 사용할 때 주의사항**    
여러 `@ControllerAdvice` 가 있을 때 `@Order` 어노테이션으로 순서를 지정하지 않는다면 Spring은 `@ControllerAdvice` 를 임의의 순서로 에러를 처리할 수 있습니다.
- 한 프로젝트당 하나의 `@ControllerAdvice` 만 관리
- 만약 여러 `@ControllerAdvice` 가 필요하다면 basePackages나 annotations 등을 지정
- 직접 구현한 Exception 클래스들은 한 공간에서 관리
 
### Security에서 발생한 예외 처리
일반적으로 Spring에서는 `@ControllerAdvice` 어노테이션을 붙인 클래스 내부에 `@ExceptionHandler`을 붙인 핸들링 메서드를 여러개 추가하는 방식으로 전역범위의 Exception을 핸들링 할 수 있습니다.    
그러나 @ControllerAdvice는 기본적으로 모든 Controller에게 적용되는 Advice이므로 Filter단에서 발생한 예외를 핸들링 해주지 못합니다.   
하지만 Security에서 발생시키는 에러는 Filter 단에서 발생하는 에러입니다.
![image](https://github.com/The-Dark-Nights/back-end/assets/19159759/55c0ba93-9012-40a8-9f2a-51c11f7341ae)

Spring Security의 구조를 확인해보면 Filter에서 발생한 예외는 @ControllerAdvice의 적용범위 밖이란 점을 확인할 수 있습니다.
<img src="https://github.com/The-Dark-Nights/back-end/assets/19159759/a005a24b-d911-4a51-b997-f944ab2b8b54" width="500" height="500"/>

이러한 문제를 해결하기 위해 Security에 커스텀한 Filter 클래스에 @component 어노테이션을 추가한 후 HandlerExceptionResolver를 의존성을 추가하였습니다.

**HandlerExceptionResolver**     
HandlerExceptionResolver는 스프링 MVC에서 컨트롤러(핸들러) 밖으로 예외가 던져진 경우 예외를 해결하고, 동작을 새로 정의할 수 있는 방법입니다. 

``` java
// Security에서 인증 관련 에러를 처리하는 ExceptionFilter 클래스

@Component
public class AuthenticationExceptionFilter extends OncePerRequestFilter {

    private final HandlerExceptionResolver resolver;

    @Autowired
    public AuthenticationExceptionFilter(@Qualifier("handlerExceptionResolver")  HandlerExceptionResolver resolver) {
        this.resolver = resolver;
    }
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
        try {
            filterChain.doFilter(request, response); // TokenAuthenticationFilter 이동
        } catch (AuthenticationException ex) {
            // TokenAuthenticationFilter 예외 발생하면 바로 setErrorResponse 호출
            System.out.println("setErrorResponse 호출");
            setErrorResponse(request, response, ex);
        }
    }

    private void setErrorResponse(HttpServletRequest request, HttpServletResponse response, AuthenticationException ex) throws IOException {

        String requestUrl = null;
        if(ex.getClass() == UserNotFoundException.class) {
            requestUrl = "/oauth2/authorize/github";
        } else if (ex.getClass() == OAuth2AuthenticationProcessingException.class) {
            requestUrl = "추후 access token을 재발생하는 api url";
        }

        resolver.resolveException(request, response, null, ex);
    }
}
```

**AuthControllerAdvice**    

```java
// 인증에 관한 @RestControllerAdvice 클래스
public class AuthControllerAdvice extends ResponseEntityExceptionHandler {
    @ExceptionHandler({ AuthenticationException.class })
    public ResponseEntity<ErrorResponse> handleAuthenticationException(Exception ex) {

        ErrorResponseBody errorResponseBody = new ErrorResponseBody()
                .setCode(HttpStatus.UNAUTHORIZED.getReasonPhrase())
                .setClasses(ex.getClass().getSimpleName());

        ApiResponse apiResponse = new ApiResponse()
                .setStatus(HttpStatus.UNAUTHORIZED.value())
                .setMessage(ex.getLocalizedMessage())
                .setTimestamp(LocalDateTime.now());


        ErrorResponse errorResponse = new ErrorResponse()
                .setApiResponse(apiResponse)
                .setResult(errorResponseBody);

        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(errorResponse);
    }

    @ExceptionHandler({ AccessDeniedException.class })
    public ResponseEntity<ErrorResponse> handleAccessDeniedException(Exception ex) {

        ErrorResponseBody errorResponseBody = new ErrorResponseBody()
                .setCode(HttpStatus.FORBIDDEN.getReasonPhrase())
                .setClasses(ex.getClass().getSimpleName());

        ApiResponse apiResponse = new ApiResponse()
                .setStatus(HttpStatus.FORBIDDEN.value())
                .setMessage("API에 접근할 권한이 없습니다.")
                .setTimestamp(LocalDateTime.now());

        ErrorResponse errorResponse = new ErrorResponse()
                .setApiResponse(apiResponse)
                .setResult(errorResponseBody);
        return ResponseEntity.status(HttpStatus.FORBIDDEN).body(errorResponse);
    }
}
```


### Response Exception
``` JSON
{
    "status": <HTTP Status Code>,
    "message": "<Exception Message>",
    "timestamp": <Response LocalDateTime>,
    "result": {
        "code": "<HTTP Status Code Name>",
        "classes": "<Exception Class Name>"
    }
}
```

#### Exception Status Code
서버에서 예외가 발생하면 예외에 대한 내용을 클라이언트 측에 설명해주기 위해 응답 코드가 필요합니다.    
(응답 코드에 대한 자세한 설명은 아래 [# Response Entity](https://github.com/The-Dark-Nights/back-end/wiki/Response-Entity-And-Error-Code/_edit#response-entity)를 참고해주세요.)    
이번 파트에서는 예외 상황에 대한 응답 코드만을 설명합니다.    

**실패 응답은 4XX로 응답**
- 400 : [Bad Request]
    - 클라이언트 요청이 미리 정의된 파라미터 요구사항을 위반한 경우
    - 파라미터의 위치(`path`, `query`, `body`), 사용자 입력 값, 에러 이유 등을 **반드시** 알려야 합니다.
- 401 : [Unauthorized]
- 403 : [Forbidden]
    - 해당 요청은 유효하나 서버 작업 중 접근이 허용되지 않은 자원을 조회하려는 경우
    - 접근 권한이 전체가 아닌 일부만 허용되어 요청자의 접근이 불가한 자원에 접근 시도한 경우 응답합니다.
- 404 : [Not Found]
- 405 : [Method Not Allowed]
    - 405 code는 404 code와 혼동될 수 있기 때문에 룰을 잘 정하고 시작합니다.
    - `POST /users/1`의 경우 404로 응답한다고 생각할 수 있지만, 경우에 따라 **405**로 응답할 수 있다. `/users/:id` URL은 GET, PATCH, DELETE method는 허용되고 POST는 불가한 URL입니다.
        - 만약 id가 `1`인 사용자가 없는 경우엔 404로 응답하지만(GET, PATCH, DELETE의 경우), `POST /users/1`는 `/users/:id` URL이 POST method를 제공하지 않기 때문에 405로 응답하는 게 옳습니다.
    - `Allow: GET, PATCH, DELETE` HTTP header에 허용 가능한 method를 표시합니다.

**Response Body Example**

``` JSON
// 권한이 없는 API를 요청할 경우
{
    "status": 403,
    "message": "API에 접근할 권한이 없습니다.",
    "timestamp": "2023-08-18T16:23:39.601039",
    "result": {
        "code": "Forbidden",
        "classes": "AccessDeniedException"
    }
}
```

``` JSON
// 만료 시간이 지난 토큰을 요청한 경우
{
    "status": 401,
    "message": "토큰 기한 만료 (유효 시간 : Fri Aug 18 10:56:27 KST 2023)",
    "timestamp": "2023-08-18T16:23:39.601039",
    "result": {
        "code": "Unauthorized",
        "classes": "OAuth2AuthenticationProcessingException"
    }
}
```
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

# Response Entity
서버는 클라이언트의 요청에 대해 응답해야 합니다. 이때 응답을 어떤 구조로 할지 정하는 것은 RestAPI에서 매우 중요한 이슈 입니다. 예를 들어 위 인증, 인가의 예외 상황에 대한 응답 구조를 통해 클라이언트는 어떤 문제를 가지고 있는 자신의 요청에 대해 서버가 응답을 했다는 것을 확인하고 문제가 발생할 경우 어떤 부분을 고쳐야 하는지 알 수 있습니다.   
그리고 이러한 작업 위해서는 Controller 단에서 단순히 객체를 응답하는 경우 HTTP 응답을 제어할 수가 없습니다.    
Spring은 이러한 문제를 위해 기본적으로 `ResponseEntity`를 제공하고 있습니다.

``` java
// 접근 권한이 없는 API를 호출할 때 인가 예외 처리 handler 메소드

@ExceptionHandler({ AccessDeniedException.class })
    public ResponseEntity<ErrorResponse> handleAccessDeniedException(Exception ex) {

        ErrorResponseBody errorResponseBody = new ErrorResponseBody()
                .setCode(HttpStatus.FORBIDDEN.getReasonPhrase())
                .setClasses(ex.getClass().getSimpleName());

        ApiResponse apiResponse = new ApiResponse()
                .setStatus(HttpStatus.FORBIDDEN.value())
                .setMessage("API에 접근할 권한이 없습니다.")
                .setTimestamp(LocalDateTime.now());

        ErrorResponse errorResponse = new ErrorResponse()
                .setApiResponse(apiResponse)
                .setResult(errorResponseBody);
        return ResponseEntity.status(HttpStatus.FORBIDDEN).body(errorResponse);
    }
```

위 메소드는 접근 권한이 없는 API를 호출할 때 인가 예외 처리 handler 메소드 입니다.    
메소드 내용을 보면 이전에 정의한 `ErrorResponseBody` , `ApiResponse`를 통해 생성한 `ErrorResponse` 를 `ResponseEntity`의 body에 넣고 응답합니다.    
( `.status()` 메소드는 HTTP 메소드의 상태 코드입니다. )    
이렇게 응답한 body의 구조가 위에 있는 403 에러 응답 예시입니다.
```JSON
{
    "status": 403,
    "message": "API에 접근할 권한이 없습니다.",
    "timestamp": "2023-08-18T16:23:39.601039",
    "result": {
        "code": "Forbidden",
        "classes": "AccessDeniedException"
    }
}
```
**즉, ResponseEntity를 통해 응답 형태를 클래스로 정의하고 클래스를 상황에 따라 유연하고 재사용성 높게 처리할 수 있습니다.**   


### `{Domain}ResponseBody` 클래스
**아래 클래스는 에러 상황에서의 응답 JSON에서 `results` 부분을 정의한 `ErrorResponseBody` 클래스입니다.** 
**이 클래스를 활용하여 추후 정상 응답에서의 `results` 부분을 처리하면 됩니다.**
**정상 응답에서의 `results` 부분의 경우 API 마다 전부 다르기 때문에 각 API 마다 새롭게 정의해주어야 합니다.**   
``` java
@Getter
@ToString
@JsonPropertyOrder({ "code", "classes" })
public class ErrorResponseBody {
    private String classes;
    private String code;

    public ErrorResponseBody() {}

    public ErrorResponseBody(String classes, String code) {
        this.classes = classes;
        this.code = code;
    }

    public ErrorResponseBody setClasses(String classes) {
        this.classes = classes;
        return this;
    }

    public ErrorResponseBody setCode(String code) {
        this.code = code;
        return this;
    }
}
```
### `ApiResponse` 클래스
**아래 클래스는 모든 API에서 공통으로 사용되는 부분을 정의한 `ApiResponse` 클래스입니다.** 
 
**jackson 패키지의 `@JsonFormat(pattern="yyyy-MM-dd HH:mm:ss", timezone="Asia/Seoul")` 어노테이션을 통해 출력시간대를 서울로 고정하였습니다.**  

``` java
@Getter
@Setter
public class ApiResponse {
    public int status;
    public String message;

    @JsonFormat(pattern="yyyy-MM-dd HH:mm:ss", timezone="Asia/Seoul")
    public LocalDateTime timestamp = LocalDateTime.now();

    public ApiResponse() {}

    public ApiResponse(int status, String message, LocalDateTime timestamp) {
        this.status = status;
        this.message = message;
        this.timestamp = timestamp;
    }

    public ApiResponse setStatus(int status) {
        this.status = status;
        return this;
    }

    public ApiResponse setMessage(String message) {
        this.message = message;
        return this;
    }

    public ApiResponse setTimestamp(LocalDateTime timestamp) {
        this.timestamp = timestamp;
        return this;
    }
}
```
### `{Domain}Response` 클래스
**아래 클래스는 모든 ResponseEntity의 body에 직접 적용되는 `ErrorResponse` 클래스입니다.** 
- `@JsonPropertyOrder()` 어노테이션은 해당 클래스를 JSON으로 직렬화 시 JSON 키값을 정렬하는 어노테이션입니다.    
`result.*`의 경우 객체이기 때문에 다음과 같은 와일드카드 식으로 객체를 처리하였습니다.
- `ApiResponse` 는 클래스이기 때문에 그대로 사용할 경우 `ApiResponse: {...}` 형태의 객체가 응답 JSON에 적용됩니다. 하지만 클래스의 값들을 객체 형태로 표현하고 싶지 않은 경우 `@JsonUnwrapped` 어노테이션을 통해 평면화를 할 수 있습니다.

``` java
@Getter
@ToString
@JsonPropertyOrder({ "status", "message", "timestamp", result.* })
public class ErrorResponse {

    @JsonUnwrapped // 래핑 해제/평면화 되어야 하는 값을 정의
    private ApiResponse apiResponse;
    private ErrorResponseBody result;

    public ErrorResponse() {}

    public ErrorResponse(ApiResponse apiResponse, ErrorResponseBody errorResponseBody) {
        this.apiResponse = apiResponse;
        this.result = errorResponseBody;
    }

    public ErrorResponse setApiResponse(ApiResponse apiResponse) {
        this.apiResponse = apiResponse;
        return this;
    }

    public ErrorResponse setResult(ErrorResponseBody result) {
        this.result = result;
        return this;
    }
}
```

위 응답 클래스의 네이밍 규칙은 추후 [Code Naming Convention](https://github.com/The-Dark-Nights/back-end/wiki/Code-Naming-Convention)에 업데이트할 예정입니다.

### 참고자료
- https://bitgadak.tistory.com/10
- https://velog.io/@csh0034/Spring-Security-Config-Refactoring
- https://frogand.tistory.com/208
