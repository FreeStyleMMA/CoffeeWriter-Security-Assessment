# AS-011 Docker 보안

## 1. 분석 정보

| 항목 | 내용 |
|--|--|
| ID | AS-011 |
| 제목 | Docker 보안 |
| 대상 | Docker Engine / Docker Compose |
| 분석 환경 | Kali Linux, AWS 서버 |
| 사용 도구 | Docker CLI, Docker Compose, Nmap |
| 분석 방법 | Docker 설정 및 컨테이너 구성 분석 |
| 진행 상황 | 진행 중 |

## 2. 분석 목적

Docker 기반 서비스 운영 환경의 보안 설정을 점검하여 컨테이너 접근 통제, 서비스 격리, 환경변수 및 민감정보 보호, 컨테이너 권한 설정 등의 보안 문제를 확인한다.

## 3. 분석 범위

- Docker Engine
- Docker Compose
- MySQL 컨테이너
- Spring Boot Backend 컨테이너
- React / Nginx 컨테이너
- Docker Network
- Docker Volume
- 환경변수 및 민감정보 관리
- 컨테이너 권한 및 이미지 관리

## 4. 분석 절차

1. Docker Compose 서비스 구성 및 실행 상태를 확인한다.
2. 컨테이너별 포트 공개 설정을 확인한다.
3. 컨테이너 간 네트워크 분리 및 접근 구조를 확인한다.
4. 환경변수 및 민감정보 저장 방식을 확인한다.
5. 컨테이너 실행 권한 및 사용자 설정을 확인한다.
6. Docker Volume 및 데이터 저장 경로를 확인한다.
7. 이미지 버전 및 취약한 구성 요소 사용 여부를 확인한다.
8. 컨테이너 로그 및 운영 정보 노출 여부를 확인한다.

## 5. 분석 결과

### 5.1 Docker 서비스 구성

- Docker Compose 기반 서비스 구성 확인
- MySQL, Backend, Frontend 컨테이너 운영
- 서비스 간 Docker Network 연결
- Docker Compose를 통해 서비스 실행 및 관리

### 5.2 컨테이너 포트 공개

- Frontend: 80:80 포트 매핑
- Backend: 8080 내부 포트 사용
- MySQL: 3306:3306 포트 매핑
- Backend의 외부 포트 공개 여부 및 실제 접근 가능 여부 추가 확인 필요

### 5.3 Docker Network

- `coffeewriter-network` Bridge 네트워크 사용
- Frontend에서 Backend 서비스로 접근
- Backend에서 MySQL 서비스로 접근
- 컨테이너 간 통신 및 네트워크 접근 통제 확인 필요

### 5.4 환경변수 및 민감정보 관리

- `.env` 파일을 통해 DB 비밀번호 및 JWT Secret 관리
- Docker Compose의 `env_file` 설정 확인
- 환경변수의 외부 노출 및 로그 기록 여부 확인
- `.env` 파일의 접근 권한 및 Git 추적 여부 확인

### 5.5 Docker Volume

- MySQL 데이터 저장을 위한 `mysql_data` Volume 사용
- 컨테이너 재생성 이후 데이터 유지 구조 확인
- Volume 접근 권한 및 백업 관리 확인 필요

## 6. 증거 자료

- Docker Compose 파일
- `docker ps -a` 실행 결과
- `docker network inspect` 결과
- `docker inspect` 결과
- `docker volume inspect` 결과
- `.env` 파일 관리 정책
- Docker 이미지 및 버전 정보
- 컨테이너 로그

## 7. 분석 및 평가

### 7.1 컨테이너 접근 통제

외부에 공개할 필요가 없는 Backend 및 DB 포트가 호스트 외부 인터페이스에 바인딩되어 있는지 확인한다.

서비스별 접근 범위를 제한하여 불필요한 외부 접근을 방지해야 한다.

### 7.2 컨테이너 권한 관리

컨테이너가 Root 권한으로 실행되는지 확인하고, 서비스 운영에 필요한 최소 권한만 부여하는지 점검한다.

### 7.3 민감정보 관리

환경변수 및 `.env` 파일에 저장된 DB 비밀번호와 JWT Secret의 접근 통제 및 노출 가능성을 확인한다.

### 7.4 컨테이너 격리

Docker Network를 통한 서비스 간 통신 범위를 확인하고, 불필요한 컨테이너 간 접근을 제한해야 한다.

### 7.5 이미지 및 업데이트 관리

사용 중인 Docker 이미지의 버전과 보안 업데이트 상태를 확인하고, 취약한 이미지 및 불필요한 패키지 사용 여부를 점검한다.

## 8. 공격 표면 도출

| 공격 표면 ID | 대상 | 도출 근거 | 후속 분석 및 테스트 |
|--|--|--|--|
| AS-011-01 | Docker Container | 서비스별 포트 공개 설정 | 불필요한 외부 포트 노출 |
| AS-011-02 | Docker Network | Bridge 네트워크 사용 | 컨테이너 간 비인가 접근 |
| AS-011-03 | Docker Environment | `.env` 및 환경변수 사용 | 민감정보 노출 및 Git 추적 |
| AS-011-04 | Docker Container | 컨테이너 실행 권한 | Root 권한 및 과도한 권한 |
| AS-011-05 | Docker Volume | DB 데이터 Volume 사용 | 데이터 접근 권한 및 백업 노출 |
| AS-011-06 | Docker Image | 이미지 및 버전 관리 | 취약한 이미지 및 패키지 |
| AS-011-07 | Docker Engine | Docker 운영 환경 | Docker 소켓 및 관리 권한 노출 |
| AS-011-08 | Docker Container | 컨테이너 로그 | 내부 정보 및 민감정보 노출 |
