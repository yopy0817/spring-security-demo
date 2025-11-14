# Spring Security Demo

Spring Boot 3.x 기반의 Spring Security 6 데모 프로젝트입니다.

## 📋 프로젝트 개요

이 프로젝트는 Spring Security 6의 주요 기능들을 학습하고 구현한 데모 애플리케이션입니다.

## 🛠 기술 스택

- **Spring Boot**: 3.5.7
- **Spring Security**: 6.x (Spring Boot 3 버전)
- **Java**: 17
- **MyBatis**: 3.0.3
- **Thymeleaf**: Spring Security 6 통합
- **MySQL**: 데이터베이스
- **Lombok**: 코드 간소화

## ✨ 주요 기능

### 1. 사용자 인증 및 인가
- 커스텀 로그인 페이지 (`/login`)
- 데이터베이스 기반 사용자 인증
- BCrypt를 이용한 비밀번호 암호화
- Remember Me 기능 (자동 로그인)

### 2. 권한 기반 접근 제어
- **인증 필요**: `/all` - 로그인한 사용자만 접근 가능
- **역할 기반 접근**:
  - `/user/**` - USER, ADMIN, TESTER 역할 필요
  - `/admin/**` - ADMIN 역할만 접근 가능
- **공개 접근**: 나머지 경로는 모두 허용

### 3. 커스텀 핸들러
- `CustomAuthenticationFailue`: 로그인 실패 처리
- `CustomAccessDenyHandler`: 권한 없음 처리

### 4. 회원가입
- `/join` - 회원가입 페이지
- 비밀번호 자동 암호화 저장

## 🚀 실행 방법

### 1. 데이터베이스 설정

`src/main/resources/application.properties` 파일에서 데이터베이스 정보를 설정하세요:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/spring?serverTimezone=Asia/Seoul
spring.datasource.username=spring
spring.datasource.password=spring
```

### 2. 데이터베이스 테이블 생성

사용자 테이블을 생성하세요:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL
);
```

### 3. 애플리케이션 실행

```bash
./gradlew bootRun
```

또는

```bash
./gradlew build
java -jar build/libs/spring-security-demo-0.0.1-SNAPSHOT.jar
```

애플리케이션은 `http://localhost:8383`에서 실행됩니다.

## 📁 프로젝트 구조

```
src/main/java/com/example/demo/
├── controller/
│   └── HomeController.java          # 메인 컨트롤러
├── security/config/
│   ├── SecurityConfig.java          # Spring Security 설정
│   ├── MyUserDetailService.java     # 사용자 인증 서비스
│   ├── MyUserDetails.java           # 사용자 정보 커스텀 클래스
│   ├── CustomAuthenticationFailue.java  # 로그인 실패 핸들러
│   └── CustomAccessDenyHandler.java     # 권한 거부 핸들러
├── user/
│   └── UserMapper.java              # MyBatis 매퍼 인터페이스
└── command/
    └── UserVO.java                  # 사용자 VO 클래스
```

## 🔐 보안 설정

### CSRF 보호
현재 프로젝트에서는 CSRF 보호가 비활성화되어 있습니다:
```java
http.csrf(csrf -> csrf.disable());
```

### 로그인 설정
- 로그인 페이지: `/login`
- 로그인 처리 URL: `/loginForm`
- 로그아웃 URL: `/logout`
- Remember Me 쿠키 수명: 3600초 (1시간)

## 📝 주요 엔드포인트

| 경로 | 설명 | 권한 |
|------|------|------|
| `/hello` | 인사 페이지 | 인증 필요 |
| `/all` | 전체 사용자 페이지 | 인증 필요 |
| `/user/**` | 일반 사용자 페이지 | USER, ADMIN, TESTER 역할 |
| `/admin/**` | 관리자 페이지 | ADMIN 역할 |
| `/join` | 회원가입 | 공개 |
| `/login` | 로그인 | 공개 |
| `/test` | REST API 테스트 | USER 역할 |

## ⚠️ 주의사항

- **Spring Security 버전**: Spring Boot 2.x는 Security 5.x를, Spring Boot 3.x는 Security 6.x를 사용합니다. 문법이 완전히 다르므로 주의하세요.
- **Thymeleaf Security**: Spring Security 6을 사용하므로 `thymeleaf-extras-springsecurity6`를 사용해야 합니다.

## 📚 학습 포인트

1. Spring Security 6의 새로운 설정 방식 (SecurityFilterChain)
2. 커스텀 UserDetailsService 구현
3. 데이터베이스 기반 인증
4. 역할(Role) 기반 접근 제어
5. Remember Me 기능 구현
6. 커스텀 인증/인가 핸들러 구현

## 📄 라이선스

이 프로젝트는 학습 목적으로 제작되었습니다.

