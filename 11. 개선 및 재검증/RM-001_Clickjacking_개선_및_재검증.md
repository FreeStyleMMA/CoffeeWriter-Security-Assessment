# RM-001. Clickjacking 개선 및 재검증

## 1. 문서 개요

| 항목 | 내용 |
|---|---|
| 개선 ID | RM-001 |
| 취약점 ID | VA-001 |
| 취약점명 | Clickjacking 방어 설정 미흡 |
| 문서 유형 | 개선 및 재검증 |
| 개선 대상 | CoffeeWriter 웹 애플리케이션 |
| 관련 테스트 | TEST-01, TEST-02, TEST-03 |
| 진행 상태 | 완료 |

### 1.1 개선 목적

외부 웹사이트에서 CoffeeWriter의 주요 페이지를 iframe으로 삽입할 수 있는 문제를 해결한다.

HTTP 응답 헤더에 프레임 삽입 제한 정책을 적용하여 외부 출처에서 서비스 페이지를 임의로 삽입하는 행위를 차단한다.

## 2. 개선 계획 (Remediation)

### 2.1 X-Frame-Options 적용

- 설정값: `DENY`
- 목적: 모든 출처에서 iframe을 통한 페이지 삽입 차단
- 적용 위치: Nginx 또는 Spring Security

### 2.2 CSP frame-ancestors 적용

- 설정값: `frame-ancestors 'none'`
- 목적: 모든 출처의 프레임 삽입 제한
- 적용 위치: Nginx 또는 Spring Security

### 2.3 적용 범위

- 모든 페이지

### 2.4 설정 예시

**Nginx**

```nginx
add_header X-Frame-Options "DENY" always;
add_header Content-Security-Policy "frame-ancestors 'none';" always;
```

**적용 시 고려사항**

- 기존 CSP 정책이 있다면 기존 정책에 `frame-ancestors 'none'`을 통합한다.
- Nginx와 Spring Security에서 동일한 헤더를 중복 설정하지 않도록 관리한다.
- 실제 HTML 응답에 정책이 적용되는지 확인한다.
- 오류 응답과 리다이렉트 응답에서도 설정이 누락되지 않는지 확인한다.

## 3. 개선 작업 내역

| 작업 ID | 개선 항목 | 작업 내용 | 상태 |
|---|---|---|---|
| REM-001 | X-Frame-Options | DENY 설정 | 완료 |
| REM-002 | CSP frame-ancestors | 'none' 설정 | 완료 |
| REM-004 | 배포 반영 | AWS 배포 환경에 설정 적용 | 완료 |

## 4. 개선 후 재검증 (Retest)

### 4.1 재검증 목적

보안 헤더 적용 이후 외부 출처에서 CoffeeWriter 페이지를 iframe으로 삽입할 수 없는지 확인한다.

### 4.2 재검증 항목

| 재검증 ID | 검증 항목 | 검증 방법 | 기대 결과 |
|---|---|---|---|
| RT-001 | X-Frame-Options | HTTP 응답 헤더 확인 | DENY 반환 |
| RT-002 | CSP frame-ancestors | HTTP 응답 헤더 확인 | 'none' 반환 |
| RT-003 | 외부 iframe 삽입 | 기존 Flask 테스트 페이지 이용 | 브라우저에서 삽입 차단 |


### 4.3 재검증 결과

#### 4.3.1 HTTP 헤더로 설정 적용 확인
- 대상 재검증 ID : RT-001, RT-002


인증 이전 요청과 응답
<img src="./screenshots/RM-001/RM-001_http_01.png" width="700">

인증 이후 요청과 응답
<img src="./screenshots/RM-001/RM-001_http_02.png" width="700">

#### 확인 결과
- 인증 전 후 http 응답에서 `X-Frame-Options : DENY` 와 `Content-Security-Policy: frame-ancestors 'none';` 헤더를 확인하였다.
- 적절한 옵션 제안으로 외부에서의 iframe이 차단될 것으로 보인다. 

#### 4.3.2 외부 iframe 삽입 차단 확인
- 대상 재검증 ID : RT-003

iframe 차단 확인
<img src="./screenshots/RM-001/RM-001_browser.png" width="700">

#### 확인 결과
- nginx 설정 이후 iframe 삽입이 효과적을 차단된 것을 확인하였다. 
- 외부 iframe 삽입에 따른 취약점은 제거되었다고 판단된다. 

## 5. 최종 조치 판정

| 판정 | 기준 |
|---|---|
| 조치 완료 | 보안 헤더 적용 및 외부 iframe 차단 확인 |

### 최종 결과

- 개선 상태: 조치 완료
- 재검증 상태: 완료
- 최종 판정: 통과

