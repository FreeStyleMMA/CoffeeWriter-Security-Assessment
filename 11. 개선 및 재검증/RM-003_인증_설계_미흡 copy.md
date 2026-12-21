# RM-003. 인증 설계 미흡

## 1. 문서 개요

| 항목 | 내용 |
|---|---|
| 개선 ID | RM-003 |
| 취약점 ID | VA-003 |
| 취약점명 | 인증 설계 미흡 |
| 문서 유형 | 개선 및 재검증 |
| 개선 대상 | CoffeeWriter 웹 애플리케이션 |
| 관련 테스트 | TEST-01 |
| 진행 상태 | 완료 |

### 1.1 개선 목적

브라우저 단계에서 전송하는 인자를 통해 서버에서 인증 단계가 바로 이루어지고 있다. 
브라우저에서 전송하는 memberId라는 인자는 변조되기 쉬우며 최종 인증의 도구로 사용되어서는 안된다. 
서버 단계에서 최종적인 인증과 인가를 확인하기 위해 기존 설계되었던 JWT , SpringSecurityFilterchain를 활용해 인증 및 인가 단계를 진행할 수 있도록
Controller와 Service 계층의 설계를 보완한다. 


## 2. 개선 계획 (Remediation)

### 2.1 서버 단계에서의 인증 및 인가 설계

- 목적: JWT를 활용해 SpringFilterChain 단계에서 주요 정보를 추출한 뒤 인증 및 인가에 사용할 수 있도록 재설계
- 적용 위치: Spring Boot

## 3. 개선 작업 내역

| 작업 ID | 개선 항목 | 작업 내용 | 상태 |
|---|---|---|---|
| REM-001 | Controller 계층 재설계 | SecurityContextHolder에 authentication 객체를 등록해 JWT에서 추출한 정보를 인증에 활용 | 완료 |
| REM-002 | Service 계층 재설계 | Controller에서 받은 memberPk값을 인증에 활용  | 완료 |


<img src="./screenshots/RM-003/RM-003_controller.png" width="500">


<img src="./screenshots/RM-003/RM-003_service.png" width="500">

#### 3.1 개선 작업
SpringFilterchain 작업 중 SecurityContextHolder에 Authentication 객체를 저장한다. 
Authentication 객체는 브라우저에서 받은 JwtCookie에서 토큰을 추출해 정보를 저장한 인증 객체이다. 
Controller에서는 이 객체를 활용해 미리 저장해 두었던 memberPk 값을 인증에 활용한다. 
memberPk값은 member 테이블의 식별자이다. 
service에서는 Controller에서 인자로 전달받은 memberPk값을 활용해 데이터베이스 조회 및 저장에 활용한다. 

## 4. 개선 후 재검증 (Retest)

### 4.1 재검증 목적

재설계한 구조에서 원하는 값을 추출하고 정상적인 로직이 수행하는지 검증. 

### 4.2 재검증 항목

| 재검증 ID | 검증 항목 | 검증 방법 | 기대 결과 |
|---|---|---|---|
| RT-001 | 레시피 등록 검증 | memberId 등록 여부 확인 | 브라우저에서 전달하지 않아도 memberId 값이 자동 등록되는지 확인. |
| RT-002 | 레시피 조회 | 브라우저 요청 및 응답 확인 | 브라우저에서 보안에 위배되는 파라미터를 보내지 않아도 정상적인 조회가 되는지 확인. |


### 4.3 재검증 결과

- 개선 이후 POST 요청과 응답: 요청 바디에 memberId 정보 없음. 

<img src="./screenshots/RM-003/RM-003_post.png" width="500">

- 개선 이후 GET 요청과 응답: 요청부에 memberId등 불필요한 인자 없음. 
<img src="./screenshots/RM-003/RM-003_get.png" width="500">

#### 4.3.1 레시피 등록 검증

- 대상 재검증 ID : RT-001

#### 확인 결과
- 개선 결과 레시피 등록 요청에 memberId를 보내지 않았지만 정상적으로 등록이 진행된 것을 확인할 수 있다. 
- 이후 조회에서는 memberId 정보가 조회되는 것을 확인할 수 있다. 

#### 4.3.2 레시피 조회
- 대상 재검증 ID : RT-002

### 확인 결과 
- 요청부에 memberId 등의 불필요한 정보가 사라진 것을 확인할 수 있다. 
- 이는 첨부된 accessToken안에 JWT 안에서 필요 정보들을 추출한 결과이다. 

#### 4.3.3 nginx 서버 버전 노출

개선 코드(nginx의 defult.config) : server_tokens off ;

## 5. 최종 조치 판정

| 판정 | 기준 |
|---|---|
| 조치 완료 | 불필요한 요청 인자 제거 |

### 최종 결과

- 개선 상태: 조치 완료
- 재검증 상태: 완료
- 최종 판정: 통과

