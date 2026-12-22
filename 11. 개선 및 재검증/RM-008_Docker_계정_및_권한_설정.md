# RM-008. Docker 계정 및 권한 설정

## 1. 문서 개요

| 항목 | 내용 |
|---|---|
| 개선 ID | RM-008 |
| 취약점 ID | VA-008 |
| 취약점명 | Docker 계정 및 권한 설정 |
| 문서 유형 | 개선 및 재검증 |
| 개선 대상 | CoffeeWriter 웹 애플리케이션 |
| 관련 테스트 | TEST-01, TEST-02, TEST-03 |
| 진행 상태 | 완료 |

### 1.1 개선 목적

Docker root 계정 접속의 필수성을 점검하고 최소 권한 부여 및 사용자 설정 계정 접속을 설정한다. 
권한 상승 제어를 위해 no-new-privileges 옵션을 설정한다. 

## 2. 개선 계획 (Remediation)

### 2.1 appuser id 부여

- 설정값:`User appuser`
- 목적: docker 컨테이너에 최소권한 부여
- 적용 위치: coffeewriter-backend 컨테이너의 Dockerfile

적용 결과
<img src="./screenshots/RM-008/RM-008_appuser.png" width="700">


### 2.2 no-new-privileges 옵션 설정

- 설정값: `no-new-privileges:true`
- 목적: 컨테이너의 새로운 권한 부여 방지
- 적용 위치: docker-compose.yml

적용 결과
<img src="./screenshots/RM-008/RM-008_container.png" width="700">



## 3. 개선 작업 내역

| 작업 ID | 개선 항목 | 작업 내용 | 상태 |
|---|---|---|---|
| REM-001 | 사용자 설정 계정 | backend에 appuser 계정 추가 및 접속 설정 | 완료 |
| REM-002 | 권한 상승 방지 | docker-compose.yml에 컨테이너 별 no-new-privileges 옵션 설정 | 완료 |


## 4. 개선 후 재검증 (Retest)

### 4.1 재검증 항목

| 재검증 ID | 검증 항목 | 검증 방법 | 기대 결과 |
|---|---|---|---|
| RT-001 | 사용자 설정 계정 | backend 컨테이너의 user 확인 | appuser |
| RT-002 | 권한 상승 방지 | docker container의 no-new-privileges 옵션 확인 | `false` |


### 4.3 재검증 결과

#### 4.3.1 사용자 설정 계정
- 대상 재검증 ID : RT-001

<img src="./screenshots/RM-008/RM-008_whoami.png" width="700">


#### 확인 결과
- 현재 coffeewriter-backend 컨테이너에서 whoami 명령을 수행한 결과 appuser라는 사용자 계정으로의 접속을 확인할 수 있다. 

#### 4.3.2 권한 상승 방지

- 대상 재검증 ID : RT-002

<img src="./screenshots/RM-008/RM-008_privil.png" width="700">


#### 확인 결과
- 현재 container들의 securityopt 설정을 확인했을 때 no-new-privileges:true 옵션을 확인할 수 있다. 

## 5. 최종 조치 판정

| 판정 | 기준 |
|---|---|
| 조치 완료 | 사용자 계정 추가 확인 |
| 조치 완료 | 권한 상승 방지 옵션 추가 확인 |

### 최종 결과

- 개선 상태: 조치 완료
- 재검증 상태: 완료
- 최종 판정: 통과

