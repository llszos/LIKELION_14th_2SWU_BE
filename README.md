<div align="center">

# 🤝 곁 — LIKELION_14th_2SWU_BE

<a href="docs/images/gyeot-banner.png"><img src="docs/images/gyeot-banner.png" alt="곁" width="700"></a>

### "가족이 아니어도, 서로를 의지하는 사람들이 아플 때를 함께 준비하는 생활 안전망 서비스"

멋쟁이사자처럼 대학 14기 슈멋사 프로젝트 2팀(2SWU) **곁**의 백엔드 저장소입니다.

![Java 21](https://img.shields.io/badge/Java-21-437291?logo=openjdk&logoColor=white)
![Spring Boot 4.1.3](https://img.shields.io/badge/Spring_Boot-4.1.3-6DB33F?logo=springboot&logoColor=white)
![MySQL 8.4](https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white)
![Gradle 9.7.1](https://img.shields.io/badge/Gradle-9.7.1-02303A?logo=gradle&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonec2&logoColor=white)
![AWS RDS](https://img.shields.io/badge/AWS-RDS-527FFF?logo=amazonrds&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

[![CI](https://github.com/llszos/LIKELION_14th_2SWU_BE/actions/workflows/ci.yaml/badge.svg?branch=develop)](https://github.com/llszos/LIKELION_14th_2SWU_BE/actions/workflows/ci.yaml)
[![Deploy](https://github.com/llszos/LIKELION_14th_2SWU_BE/actions/workflows/deploy.yaml/badge.svg)](https://github.com/llszos/LIKELION_14th_2SWU_BE/actions/workflows/deploy.yaml)

**📅 프로젝트 기간:** 2026.09.10 ~ 2026.12.03  
**🔗 서비스 바로가기:** [gyeot.shop](https://gyeot.shop)  
⚠️ 2026.12 서비스 운영을 종료해 접속되지 않거나 일부 기능이 동작하지 않을 수 있습니다.  
**💻 프론트엔드 레포지토리:** [LIKELION_14th_2SWU_FE](https://github.com/LEle-donut91/LIKELION_14th_2SWU_FE)

</div>

---

## 📑 목차

- [👥 팀원](#-팀원)
- [💡 서비스 소개](#-서비스-소개)
- [✨ 주요 기능](#-주요-기능)
- [🧰 기술 스택](#-기술-스택)
- [🧱 시스템 구조](#-시스템-구조)
- [💎 핵심 설계](#-핵심-설계)
- [📊 ERD](#-erd)
- [🔌 주요 API](#-주요-api)
- [📦 API 공통 응답 형식](#-api-공통-응답-형식)
- [📁 프로젝트 구조](#-프로젝트-구조)
- [🚀 로컬 실행 방법](#-로컬-실행-방법)
- [✅ 테스트](#-테스트)
- [🚢 배포 (CI/CD)](#-배포-cicd)
- [🌿 브랜치 전략과 협업 규칙](#-브랜치-전략과-협업-규칙)
- [🔒 보안](#-보안)

---

## 👥 팀원

| <a href="https://github.com/llszos"><img src="https://github.com/llszos.png" width="100"></a> | <a href="https://github.com/choiha522-wq"><img src="https://github.com/choiha522-wq.png" width="100"></a> | <a href="https://github.com/ryumijin"><img src="https://github.com/ryumijin.png" width="100"></a> | <a href="https://github.com/kimybin"><img src="https://github.com/kimybin.png" width="100"></a> |
| :---: | :---: | :---: | :---: |
| [김민주](https://github.com/llszos) 👑 | [최현아](https://github.com/choiha522-wq) | [유미진](https://github.com/ryumijin) | [김유빈](https://github.com/kimybin) |
| **BE 팀장** | BE | BE | BE |
| **안심카드 · 정보 공유** | **회원 · 인증 · 관계** | **상황 · 알림** | **도움 요청** |
| **[담당 기능]**<br>안심카드 작성 · 공개 설정<br>접근 권한 자동 부여 · 회수<br>접근 이력 기록, 공유 관리<br>전달받은 정보 조회<br>이력 보존 기간 정리 스케줄러<br>민감정보 암호화 저장 | **[담당 기능]**<br>회원가입 · 로그인, JWT 인증<br>나의 사람 초대 · 보호자 관계<br>보호자 인원 제한 · 관계 전환<br>개인정보 동의 기록<br>비상연락망, 관계 해제<br>회원 탈퇴 | **[담당 기능]**<br>상황 생성 · 참여자 관리 · 종료<br>상황 자동 종료 · 이벤트 발행<br>관계 해제 · 탈퇴 시 참여자 정리<br>지난 상황 · 도움 기록<br>홈 | **[담당 기능]**<br>요청 작성 · 대상 후보 조회<br>응답 · 중복 수락 방지<br>요청 상태 관리 · 자동 처리 스케줄러<br>요청 수정 · 재확인<br>다시 부탁하기, 담당자 없음 안내<br>상황 · 관계 · 탈퇴 이벤트 수신 처리 |
| **[공통 · 협업]**<br>ERD · API 명세서 · QA 총괄<br>공통 Entity · 이벤트 규칙<br>DB 스키마 관리(Flyway)<br>CI/CD · 인프라 · 배포, HTTPS | **[공통 · 협업]**<br>인증 연동 문서<br>사용자 · 관계 조회 계약 제공<br>관계 해제 · 탈퇴 연쇄 흐름 · 통합 테스트 | **[공통 · 협업]**<br>공통 응답 · 전역 예외 처리<br>상황 참여자 조회 계약 제공<br>개발 환경 문서 | **[공통 · 협업]**<br>상황 · 안심카드 연동용 요청 조회 계약 제공<br>요청 · 안심카드 연동 롤백 통합 테스트 |

모든 팀원이 담당 영역의 단위 · 통합 테스트와 QA 시트 항목을 작성했습니다.

---

## 💡 서비스 소개

기존 보호자 · 돌봄 체계는 주로 가족을 중심으로 구성되지만, 친구 · 연인 · 동거인 · 이웃이 더 가까운 지원망이 되기도 합니다.<br>
곁은 이런 관계에서 필요한 정보와 도움, 연락 방법을 미리 맞춰 두고, 도움이 필요한 순간 바로 부탁하고 응답할 수 있게 합니다.

- **필요한 만큼만 공유:** 담당자는 요청할 때 고른 안심카드 항목만, 수락한 요청이 끝날 때까지만 볼 수 있습니다.
- **끝나면 자동 회수:** 요청이 완료 · 취소 · 만료되거나 관계가 해제되면 공유가 자동으로 회수됩니다.
- **열람 이력 보존:** 누가 언제 정보를 봤는지 접근 이력으로 남기고, 원본을 삭제해도 이력은 보존합니다.

---

## ✨ 주요 기능

**🫂 회원 · 관계**
- 이메일 회원가입 · 로그인 (JWT, Refresh Token 회전)
- 초대 링크로 나의 사람 · 보호자 연결, 비상연락 순서 설정
- 관계 해제, 회원 탈퇴 시 영역별 데이터 정리

**🗓️ 상황**
- 기간과 참여자를 묶는 상황 생성, 참여자 추가 · 제외 · 나가기
- 직접 종료, 종료 시각 도달 시 자동 종료
- 홈, 지난 상황, 도움 기록 조회

**🙋 도움 요청**
- 상황 안에서 한 명에게 요청, 가능 · 어려움 · 확인 후 답변으로 응답
- 수락과 수락 철회, 담당자가 없을 때 다시 부탁하기
- 일정 · 장소 변경 시 담당자 재확인, 시작 · 완료 · 취소 · 만료

**🔐 안심카드 · 정보 공유**
- 기본정보 · 건강 · 생활 · 미리 남기는 말 11개 항목 관리 (민감정보 암호화 저장)
- 요청별 공개 항목 선택, 수락 시 권한 활성화
- 직접 철회 · 다시 허용, 요청 종료 시 자동 회수, 접근 이력 기록

> 급한 도움 요청, 알림, 감사 메시지는 SHOULD 범위로, ERD에 설계만 반영되어 있습니다.

---

## 🧰 기술 스택

| 구분 | 기술 |
| --- | --- |
| 언어 · 프레임워크 | ![Java](https://img.shields.io/badge/Java_21-437291?logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1.3-6DB33F?logo=springboot&logoColor=white) ![Lombok](https://img.shields.io/badge/Lombok-BC4521?logo=lombok&logoColor=white) ![Spring Web MVC](https://img.shields.io/badge/Spring_Web_MVC-6DB33F?logo=spring&logoColor=white) |
| 빌드 | ![Gradle](https://img.shields.io/badge/Gradle_9.7.1-02303A?logo=gradle&logoColor=white) |
| 데이터 | ![MySQL](https://img.shields.io/badge/MySQL_8.4-4479A1?logo=mysql&logoColor=white) ![Flyway](https://img.shields.io/badge/Flyway-CC0200?logo=flyway&logoColor=white) ![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?logo=spring&logoColor=white) |
| 인증 · 보안 | ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?logo=springsecurity&logoColor=white) ![JWT](https://img.shields.io/badge/JJWT_0.13.0-000000?logo=jsonwebtokens&logoColor=white) |
| API 문서 · 테스트 | ![Swagger](https://img.shields.io/badge/springdoc_OpenAPI_3.1.1-85EA2D?logo=swagger&logoColor=black) ![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white) |
| 테스트 | ![JUnit](https://img.shields.io/badge/JUnit_6.0.3-25A162?logo=junit5&logoColor=white) ![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?logo=docker&logoColor=white) |
| 배포 · 운영 | ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![GHCR](https://img.shields.io/badge/GHCR-181717?logo=github&logoColor=white) ![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?logo=amazonec2&logoColor=white) ![AWS RDS](https://img.shields.io/badge/AWS_RDS-527FFF?logo=amazonrds&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white) ![Spring Boot Actuator](https://img.shields.io/badge/Spring_Boot_Actuator-6DB33F?logo=springboot&logoColor=white) |
| CI/CD · 협업 | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) ![Notion](https://img.shields.io/badge/Notion-000000?logo=notion&logoColor=white) ![Discord](https://img.shields.io/badge/Discord-5865F2?logo=discord&logoColor=white) |

버전과 의존성의 기준은 [build.gradle](build.gradle), [Gradle Wrapper](gradle/wrapper/gradle-wrapper.properties)입니다.

---

## 🧱 시스템 구조

아래 구조도와 배포 흐름은 서비스 운영 당시 구성을 나타냅니다.

<img src="docs/images/gyeot-architecture.png" alt="곁 시스템 구조" width="900">

- **요청 흐름:** 프론트엔드의 HTTPS 요청을 Nginx가 받아 Spring Boot로 전달하고, 데이터는 AWS RDS(MySQL)에 저장합니다.
- **배포 흐름:** `develop`에 병합되면 GitHub Actions가 빌드 · 테스트 후 이미지를 GHCR에 올리고, OIDC 임시 자격 증명으로 배포 중에만 SSH 접근을 열어 EC2에 배포합니다.

---

## 💎 핵심 설계

- **영역 분리:** 다른 영역의 테이블은 직접 바꾸지 않고, 조회 계약(Reader)과 도메인 이벤트로 연결합니다.
- **처리 순서 고정:** 회원 탈퇴 리스너를 상황 → 요청 → 안심카드 순서로 고정해, 안심카드 원본 정리가 요청 정리보다 먼저 실행되는 것을 방지했습니다.
- **중복 방지는 DB에서:** 요청당 현재 지정 1건, 활성 관계 · 참여 중복을 생성 컬럼과 UNIQUE 제약으로 막습니다.
- **권한 자동 회수:** 요청 종료, 관계 해제, 회원 탈퇴 시 공유 권한을 자동으로 회수하고, 권한 처리가 실패하면 요청 처리까지 함께 롤백합니다.
- **민감정보 보호:** 안심카드 항목은 암호화해 저장하고, 접근 이력은 원본을 삭제해도 보존합니다.

---

## 📊 ERD

[![ERD](docs/images/gyeot-erd.png)](docs/images/gyeot-erd.png)

- **테이블:** 핵심 17개 테이블(MUST 15개 + SHOULD 1차 2개)입니다. 테이블 색은 담당 영역과 SHOULD 1차를 구분합니다.
- **관계:** 사용자 한 명이 상황 · 요청 · 안심카드를 여럿 가지며(1:N), 요청 하나에 대상자 지정 이력과 공유 권한이 쌓입니다.
- **물리 FK:** 실제 DB의 물리 FK는 7개이며, 나머지는 서비스에서 확인하는 논리적 ID 참조입니다.
- **스키마:** Flyway 마이그레이션([V1~V4](src/main/resources/db/migration))으로 관리합니다.

---

## 🔌 주요 API

- 📄 [API 명세서](https://like-atlasaurus-184.notion.site/API-8e9098617aed837681c8012baef98eef)
- 📏 [API 공통규칙](https://like-atlasaurus-184.notion.site/API-429098617aed80abb21cc1bed62c1ba8)
- 🧪 Swagger UI: 운영 종료로 접속 불가, 로컬 실행 후 [localhost](http://localhost:8080/swagger-ui/index.html)에서 확인

각 영역을 펼치면 엔드포인트 목록을 볼 수 있습니다.

<details>
<summary><b>🫂 회원 · 인증 · 관계</b></summary>

| 기능 | Method | URI |
| --- | :---: | --- |
| 회원가입 | `POST` | `/api/auth/signup` |
| 로그인 | `POST` | `/api/auth/login` |
| 토큰 재발급 | `POST` | `/api/auth/refresh` |
| 로그아웃 | `POST` | `/api/auth/logout` |
| 회원 탈퇴 | `DELETE` | `/api/auth/withdraw` |
| CSRF 토큰 발급 | `GET` | `/api/auth/csrf` |
| 초대 링크 생성 | `POST` | `/api/invitations` |
| 보낸 초대 목록 | `GET` | `/api/invitations/sent` |
| 초대 링크 조회 | `GET` | `/api/invitations/{token}` |
| 초대 수락 / 거절 | `POST` | `/api/invitations/{token}/accept`, `/reject` |
| 반대 방향 나의 사람 추가 | `POST` | `/api/invitations/{token}/reciprocal` |
| 대기 중인 초대 취소 | `DELETE` | `/api/invitations/{invitationId}` |
| 관계 목록 | `GET` | `/api/relationships` |
| 나를 나의 사람으로 등록한 사람 | `GET` | `/api/relationships/registered-by-others` |
| 관계 해제 | `DELETE` | `/api/relationships/{relationshipId}` |
| 비상연락망 조회 / 순서 변경 | `GET` / `PATCH` | `/api/emergency-contacts`, `/order` |

</details>

<details>
<summary><b>🗓️ 상황 · 홈</b></summary>

| 기능 | Method | URI |
| --- | :---: | --- |
| 상황 생성 | `POST` | `/api/situations` |
| 진행 중 상황 목록 / 상세 | `GET` | `/api/situations`, `/{situationId}` |
| 참여자 목록 / 추가 | `GET` / `POST` | `/api/situations/{situationId}/participants` |
| 참여자 제외 | `DELETE` | `/api/situations/{situationId}/participants/{participantId}` |
| 상황 나가기 | `POST` | `/api/situations/{situationId}/leave` |
| 상황 종료 | `POST` | `/api/situations/{situationId}/end` |
| 지난 상황 목록 / 상세 | `GET` | `/api/situations/history`, `/{situationId}/history` |
| 지난 상황 사람 선택 목록 | `GET` | `/api/situations/history/people` |
| 도움 기록 | `GET` | `/api/help-records` |
| 홈 | `GET` | `/api/home` |

</details>

<details>
<summary><b>🙋 도움 요청</b></summary>

| 기능 | Method | URI |
| --- | :---: | --- |
| 요청 보내기 | `POST` | `/api/care-requests` |
| 요청 상세 | `GET` | `/api/care-requests/{requestId}` |
| 대상 후보 조회 | `GET` | `/api/care-requests/target-candidates` |
| 응답 (가능 · 어려움 · 확인 후 답변) | `POST` | `/api/care-requests/{requestId}/respond` |
| 수락 철회 | `POST` | `/api/care-requests/{requestId}/withdraw` |
| 다시 부탁하기 | `POST` | `/api/care-requests/{requestId}/assignments` |
| 요청 수정 | `PATCH` | `/api/care-requests/{requestId}` |
| 수정안 철회 / 재확인 수락 / 거절 | `POST` | `/api/care-requests/{requestId}/change-proposals/{proposalId}/withdraw`, `/accept`, `/reject` |
| 시작 / 완료 / 취소 | `POST` | `/api/care-requests/{requestId}/start`, `/complete`, `/cancel` |
| 담당자 없음 안내 목록 / 닫기 | `GET` / `POST` | `/api/care-requests/no-assignee-notices`, `/{requestId}/no-assignee-notice/dismiss` |

</details>

<details>
<summary><b>🔐 안심카드 · 정보 공유</b></summary>

| 기능 | Method | URI |
| --- | :---: | --- |
| 안심카드 메인 | `GET` | `/api/safety-information/summary` |
| 분류별 항목 조회 | `GET` | `/api/safety-information` |
| 항목 작성 | `POST` | `/api/safety-information` |
| 항목 수정 / 삭제 | `PATCH` / `DELETE` | `/api/safety-information/{informationId}` |
| 공개 항목 선택지 | `GET` | `/api/safety-information/sharing-options` |
| 공유 중 목록 | `GET` | `/api/sharings` |
| 받은 정보 목록 | `GET` | `/api/sharings/received` |
| 공유 직접 철회 / 다시 허용 | `POST` | `/api/sharings/{assignmentId}/revoke`, `/reallow` |
| 전달받은 정보 조회 | `GET` | `/api/care-requests/{requestId}/shared-information` |

</details>

---

## 📦 API 공통 응답 형식

```json
// 성공
{ "status": "success", "code": null, "message": null, "data": { "items": [] } }

// 실패
{ "status": "error", "code": "INVALID_INPUT", "message": "입력값이 올바르지 않습니다.", "data": null }
```

- `status`: `success` 또는 `error`
- `code`: 실패 시 오류 코드, 성공 시 null
- `message`: 화면에 보여줄 안내 문구, 없으면 null
- `data`: 응답 데이터. 목록은 `data.items`로 감싸고 빈 목록은 빈 배열, 실패 시 null

네 필드는 null이어도 항상 포함하며, 실패 시 실제 HTTP 오류 상태를 사용합니다.<br>
JSON key는 camelCase입니다.

---

## 📁 프로젝트 구조

```
src/main/java/com/gyeot
├── global
│   ├── common        공통 응답, 공통 Entity
│   ├── config        JPA Auditing, Swagger 등 설정
│   ├── exception     공통 오류 코드, 전역 예외 처리
│   └── security      인증 · 인가, JWT, Refresh Token, CORS, CSRF
└── domain
    ├── user          회원 · 인증
    ├── relation      초대 · 관계 · 비상연락망
    ├── situation     상황 · 참여자
    ├── home          홈
    ├── carerequest   도움 요청 · 대상 지정 · 응답 · 변경
    ├── safetycard    안심카드 원본
    └── access        접근 권한 · 접근 이력
```

각 도메인은 `entity`, `repository`, `service`, `controller`, `dto`, `query`, `event`로 책임을 나눕니다.

---

## 🚀 로컬 실행 방법

**1. 준비**

JDK 21과 Docker Desktop을 설치합니다.

**2. MySQL 실행**

로컬 DB 비밀번호를 `DB_PASSWORD` 환경변수에 먼저 넣고, 처음 한 번만 컨테이너를 만듭니다.

```bash
# macOS / Linux
docker run --name gyeot-mysql --env "MYSQL_ROOT_PASSWORD=$DB_PASSWORD" --env MYSQL_DATABASE=gyeot --env TZ=Asia/Seoul -p 127.0.0.1:3307:3306 -v gyeot-mysql-data:/var/lib/mysql -d mysql:8.4

# Windows PowerShell
docker run --name gyeot-mysql --env "MYSQL_ROOT_PASSWORD=$env:DB_PASSWORD" --env MYSQL_DATABASE=gyeot --env TZ=Asia/Seoul -p 127.0.0.1:3307:3306 -v gyeot-mysql-data:/var/lib/mysql -d mysql:8.4
```

이후에는 `docker start gyeot-mysql`로 시작합니다. 테이블은 서버를 시작할 때 Flyway가 만듭니다.

**3. 환경변수 설정**

| 변수 | 필수 | 설명 |
| --- | :---: | --- |
| `DB_PASSWORD` | ✅ | MySQL 컨테이너를 만들 때 넣은 비밀번호 |
| `JWT_SECRET` | ✅ | JWT 서명 키 |
| `SAFETY_INFO_ENCRYPTION_KEY` | ✅ | 안심카드 민감정보 암호화 키 |
| `DB_URL`, `DB_USERNAME` | | local은 기본값 사용 |
| `INVITATION_BASE_URL` | | 초대 링크의 프론트 주소. local 기본값 `http://localhost:5173/invitations` |
| `CORS_ALLOWED_ORIGINS` | | 허용할 프론트 origin. local 기본값 `http://localhost:5173` |

두 키는 Base64로 인코딩한 난수 키로, `openssl rand -base64 32`로 만듭니다(PowerShell 명령은 [.env.example](.env.example) 참고). <br>
키가 없으면 서버가 시작되지 않고, 바꾸면 기존 토큰과 암호화한 데이터를 읽을 수 없으니 한 번 만든 키를 계속 씁니다.<br>
`.env` 파일은 자동으로 읽지 않으니, 터미널 또는 IntelliJ Run Configuration에 주입합니다.

**4. 서버 실행**

```bash
# macOS / Linux
./gradlew bootRun

# Windows PowerShell
.\gradlew.bat bootRun
```

실행 후 [Swagger UI](http://localhost:8080/swagger-ui/index.html)에서 API를 확인할 수 있습니다.<br>
환경변수 전체 목록, Flyway 마이그레이션 규칙, 문제 해결은 [개발 환경 안내](docs/development.md)를 참고합니다.

---

## ✅ 테스트

```bash
# macOS / Linux
./gradlew test

# Windows PowerShell
.\gradlew.bat test
```

- 단위 테스트와 Testcontainers(MySQL) 기반 통합 테스트로 구성됩니다. 테스트 실행에는 Docker가 필요합니다.
- 관계 해제 · 회원 탈퇴처럼 여러 영역에 걸친 흐름은 연쇄 통합 테스트로 검증합니다.

---

## 🚢 배포 (CI/CD)

> 2026.12 서비스 운영을 종료해 AWS 리소스를 정리했고, Deploy 워크플로는 비활성화했습니다. 아래는 운영 당시 구성입니다.

| 워크플로 | 실행 조건 | 하는 일 |
| --- | --- | --- |
| [CI](.github/workflows/ci.yaml) | `develop` · `main` 대상 PR, `develop` Push | 전체 빌드와 테스트 |
| [Deploy](.github/workflows/deploy.yaml) | `develop` CI 성공 | jar 빌드 → GHCR 이미지 푸시 → EC2 배포 → 헬스 체크 |

- **서버:** AWS EC2에서 Docker Compose로 Nginx와 Spring Boot를 실행하고, DB는 AWS RDS(MySQL)를 사용합니다. Nginx가 HTTPS 요청을 받아 Spring Boot로 전달합니다.
- **권한:** 배포는 GitHub OIDC로 AWS 임시 권한을 받고, 배포하는 동안에만 SSH를 임시로 허용합니다.
- **순서:** 최신 커밋만 배포하며, 배포는 한 번에 하나씩 순서대로 실행합니다.

---

## 🌿 브랜치 전략과 협업 규칙

**브랜치 전략: Git Flow 기반**

```
feat/{이슈번호}-{기능} ──PR──▶ develop ──(개발 서버 자동 배포)──▶ PR ──▶ main (최종 제출 기준)
```

| 브랜치 | 용도 |
| --- | --- |
| `main` | 최종 제출 기준 |
| `develop` | 기능 통합, 개발 서버 자동 배포 |
| `type/이슈번호-영문-kebab-case` | 이슈 단위 작업 브랜치 (예: `feat/69-create-and-detail-request`) |

**Git 컨벤션**

| 항목 | 규칙 | 예시 |
| --- | --- | --- |
| 커밋 | `type: 한글 작업 내용 (#이슈번호)` | `feat: responseDeadlineHours 필드 추가 (#69)` |
| PR 제목 | `[Type] 작업 내용` | `[Feat] 도움 요청 생성·상세 조회 API 구현` |
| type | `feat` 기능, `fix` 버그 수정, `refactor` 리팩터링, `test` 테스트, `docs` 문서, `chore` 설정 · 빌드 | |

**협업 규칙**

1. Issue → 작업 브랜치 → PR → 리뷰 → `develop` 병합 순서로 진행하며, 1 Issue · 1 Branch · 1 PR을 기본으로 합니다.
2. [Issue 템플릿](.github/ISSUE_TEMPLATE)과 [PR 템플릿](.github/pull_request_template.md)을 사용합니다.
3. CI 통과와 1명 이상의 Approve 후 Create a merge commit으로 병합합니다.
4. `main` · `develop` 직접 Push와 공유 브랜치 force push는 금지합니다. 주요 Entity · 스키마 · 인증 · 권한 · 공통 응답은 사전 Approve가 필요합니다.

---

## 🔒 보안

- 비밀번호 · JWT 키 · 토큰 · 운영 접속값은 코드 · 문서 · GitHub · Notion에 기록하지 않습니다.
- Refresh Token은 HttpOnly 쿠키로 전달하고, Access Token은 프론트 메모리에만 보관합니다. <br> Refresh 쿠키가 포함된 상태 변경 요청에는 CSRF 토큰을 검증합니다.
- 안심카드 정보는 암호화해 저장하고, 민감정보 원문을 로그 · 증빙에 남기지 않습니다.
