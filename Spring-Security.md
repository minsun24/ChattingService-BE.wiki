## Security 필터
🔹 기존 요청 흐름 (Spring Security 적용 전)
사용자 요청 → Controller → Service → Repository
> 요청이 들어오면 곧바로 컨트롤러에 전달됨. 인증/인가 검증은 직접 코드로 처리해야 함.

🔹 Spring Security 적용 후
사용자 요청 → 🔐Security Filter Chain → Controller → Service → Repository

> 모든 요청은 먼저 Security Filter Chain을 통과
Authentication 객체를 검사하여 인증 여부를 판단


<br>

## Authentication 객체
- 인증이 성공하면 생성되는 객체.
- 로그인 성공 시 사용자 인증 정보(이메일, 역할, 이름 등)가 담긴다.
- 내부에는 Principal, Credentials, Authorities 등의 정보가 들어있다.
- Spring Security는 이 객체를 SecurityContextHolder 에 저장하여 인증 상태를 유지한다. 

<br>
## 요청별 필터 설정 필요

1. Security Filter 커스텀 필요
> 인증 처리 해야 하는 요청과 하지 말아야 하는 요청을 구분해서 설정해주어야 한다!
- 인증이 필요 없는 URL (예: 회원가입, 로그인)은 permitAll() 등을 통해 필터 예외 처리.
- 인증이 필요한 요청은 토큰 또는 세션을 통해 Authentication 객체 생성 및 검증을 거쳐야 함.

```
http
  .authorizeHttpRequests()
    .requestMatchers("/signup", "/login").permitAll() // 예외 처리
    .anyRequest().authenticated(); // 그 외는 인증 필요
```

<br> 

## 토큰 기반 인증 흐름 정리
1) 사용자가 로그인 요청 (/login)을 보냄 (예: 이메일/비밀번호)

2) 서버에서 로그인 정보를 검증 (DB 조회)

3) 검증 성공 시, JWT 토큰을 생성하여 응답으로 반환

4) 클라이언트는 이후 요청 시, Authorization 헤더에 토큰을 실어 전송

5) Security Filter (예: JwtAuthenticationFilter)가 요청에서 토큰을 추출

6) 토큰 유효성 검사 후, Authentication 객체를 생성

7) SecurityContextHolder에 Authentication 저장 → 인증 완료 상태로 간주


<br>

***


## ✅ 총정리

```
Spring Security는 모든 요청을 Filter를 통해 감시하며, 인증되지 않은 요청은 차단하고,
인증된 사용자만 Authentication 객체를 통해 인증 상태를 유지하며 접근을 허용
JWT를 사용하는 경우, 로그인 → 토큰 발급 → 토큰 포함 요청 → 필터가 토큰 검사 후 인증 처리 → 컨트롤러 진입 의 흐름으로 동작
```



