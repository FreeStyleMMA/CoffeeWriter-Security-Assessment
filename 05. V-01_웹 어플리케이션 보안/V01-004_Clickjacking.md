
# V01-004_Clickjacking

## 1. 테스트 정보
- 테스트 ID:  V01-004
- 취약점: Clickjacking
- 대상 AS: AS-002-02, AS-002-06, AS-002-09, AS-004-03
- 타겟: Frontend
- HTTP 메서드: GET
- URL: http://13.210.152.239/login/, http://13.210.152.239/recipe/, http://13.210.152.239/beans 
- 테스트 환경: kali linux, AWS 배포 환경
- 활용 도구: Burp Suite, Browser, Server Logs
- 테스트 상태: 완료/미완
- 취약점 상태: 통과/취약/재점검 필요

## 2. 테스트 목적
- 외부 출처에서 CoffeeWriter 웹페이지를 iframe으로 삽입할 수 있는지 확인하고, 
프레임 삽입 방어 정책 및 인증 상태에 따른 클릭재킹 공격 가능성을 평가한다. 


## 3. 테스트 조건
### 3.1 공격 시나리오
공격자가 Bean Search API의 keyword 파라미터에 악성 스크립트를 삽입하여 피해자가 해당 URL에 접근하도록 유도하는 상황을 가정한다

### 3.2 테스트 환경
- 어플리케이션
- AWS 배포 환경
- 타겟  API

### 3.3 테스트 목록
- X-Frame-Options 설정 확인
- Content-Security-Policy의 frameancestors 확인
- 외부 페이지에서 iframe 삽입이 차단되는지 확인

### 3.4 테스트 절차
1. 클릭 기능이 있는 페이지에 X-Frame-Options 헤더가 있는지 확인한다. 
2. iframe 테스트 페이지를 생성한다. 
3. coffeeWriter 페이지에 로그인을 하고 로그인 상태가 iframe 페이지로 전달되는지 확인한다. 
4. iframe 페이지에서 로그인이 필요한 /recipe/espresso 페이지로 접근을 시도한다.


## 4. 테스트 결과

 ### 4.1 테스트 항목

| 테스트 ID | 테스트 내용 |  테스트 목적 | 
|--|---|---|--|
|  V01-004-T01 | X-Frame-Options 확인 | HTTP 응답 헤더의 프레임 제어 정책 확인 | 
|  V01-004-T02 | 로그인 페이지 삽입 | 외부 페이지에서 로그인 화면 iframe 삽입 확인 | 
|  V01-004-T03 | 인증된 페이지 삽입 | 로그인 상태에서 중요 페이지 iframe 삽입 및 인증 유지 여부 확인 | 

 
### 4.2 V01-004-T01 - X-Frame-Options 확인

iframe 삽입 테스트 성공

<img src="./screenshots/V01-004/V01-004_test_01.png" width="700">

요청 및 응답
<img src="./screenshots/V01-004/V01-004_http_01.png" width="700">

#### 확인 결과
- iframe 삽입 테스트가 성공하여 외부에서 CoffeeWriter의 페이지확보하였다.
- 클릭이 존재하는 url의 http 응답 확인 결과 X-Frame-Options 헤더와 CSP frame-ancestors 헤더가 설정되지 않은 것을 확인하였다. 
- 프레임 삽입 방어에 대한 대응은 미흡한 상태이다. 

### 4.3 V01-004-T02 - 로그인 페이지 삽입

iframe 삽입 후 로그인 페이지 접근 테스트 성공

<img src="./screenshots/V01-004/V01-004_test_02.png" width="700">

요청 및 응답

<img src="./screenshots/V01-004/V01-004_http_02.png" width="700">

#### 확인 결과
- iframe 삽입 후 로그인 페이지까지 접근이 가능한 것이 확인 되었다. 
- 요청에 iframe 호출 페이지는 referer(127.0.0.1:8000) 으로 기록되었다. 

### 4.4 V01-004-T03 - 인증된 페이지 삽입
요청 및 응답
<img src="./screenshots/V01-004/V01-004_http_03.png" width="700">

서버 로그
<img src="./screenshots/V01-004/V01-004_log.png" width="700">

#### 확인 결과
- CoffeeWriter 페이지에서 로그인을 수행한 이후 iframe 페이지에서 인증이 필요한 url로 접근을 시도하였다. 
- /api/auth 계층에서 401 오류를 반환하는 것을 확인하였다. 
- 요청에 쿠키 정보를 전송하지 않는 것을 확인하였으며 samesite 정책에 의한 것으로 판단되었다. 
- 인증 정보가 존재하지 않아 요청하는 url에 접근하지 못한 것으로 판단되었다. 
- 다만 401 상태 코드의 반환과 서버 로그에서 에러 처리가 일어나지 않는 것으로 보아 해당 엔드포인트의 미흡한 에러 처리가 예상된다. 

## 5. 분석

### 5.1 기술 분석
- iframe 삽입이 확인한 모든 페이지에서 가능해  X-Frame-Options과 CSP frame-ancestors옵션에 대한 확인이 필요하다
- 인증된 정보는 iframe에서 접근할 수 없었으나 미흡한 헤더 처리로 인해 적절한 오류 페이지와 메세지를 반환하지 못하고 있었다. 

### 5.2 영향 분석
CoffeeWriter는 외부 페이지에 iframe을 허용할 이유가 없다. 하지만 이를 허용하고 있는 것을 확인할 수 있었다. 쿠키 정책으로 외부에서 인증 정보에 접근하지 못하는 것을 확인했지만 iframe 정책은 허용하지 않을 필요가 있다. 
/recipe/espresso 페이지의 비인증자에 대한 로직이나 에러 처리의 미흡한 점을 확인하였으며 추후 인증 관련 페이지에서 API 전반적인 에러 처리에 대한 확인이 요구된다. 

## 6. 결론

### 6.1 취약점 분석
- 발견 취약점 ID: VA-001
- 발견 취약점 이름: ClickJacking
- 테스트 실행: 완료
- 취약점 상태: 개선 필요
- 위험도: 낮음

## 7. 개선 및 검증 
- 개선 ID: RM-001
- 개선 상태: 개선 완료