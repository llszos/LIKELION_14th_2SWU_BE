# 개발 환경 안내

[README로 돌아가기](../README.md)

로컬에서 서버를 실행하고 테스트하기 위한 상세 안내입니다. 명령은 저장소 최상위 폴더에서 실행합니다.

## 목차

- [개발 환경 준비](#개발-환경-준비)
- [로컬 실행](#로컬-실행)
- [환경변수와 프로필](#환경변수와-프로필)
- [DB 스키마와 마이그레이션 (Flyway)](#db-스키마와-마이그레이션-flyway)
- [빌드와 테스트](#빌드와-테스트)
- [인증 연동](#인증-연동)
- [협업 규칙](#협업-규칙)

---

## 개발 환경 준비

- JDK 21을 설치하고 IntelliJ의 **Project SDK와 Gradle JVM을 모두 JDK 21**로 설정합니다.
- 저장소를 Clone한 뒤 Gradle을 동기화합니다. 개인 PC의 Gradle 대신 저장소의 Wrapper(`gradlew`)를 사용합니다.
- Docker Desktop을 설치하고 실행합니다. 로컬 DB와 테스트(Testcontainers)에 모두 필요합니다.
- Lombok 오류가 있으면 Gradle 동기화와 IDE의 Annotation Processing 설정을 확인합니다.

```text
java -version
javac -version
docker version
```

`java`, `javac`가 21인지, Docker가 서버에 연결되는지 확인합니다.

---

## 로컬 실행

아래 순서는 같은 터미널에서 진행합니다. 환경변수는 현재 터미널과 여기서 실행한 프로세스에만 적용됩니다. IntelliJ 실행 버튼을 쓸 때는 Run Configuration의 Environment variables에 같은 값을 넣습니다.

### 1. 로컬 DB 비밀번호 설정

로컬 MySQL 컨테이너에 쓸 비밀번호를 정해 `DB_PASSWORD`에 넣습니다. 화면에 표시되지 않게 입력합니다.

**Windows PowerShell**

```powershell
$localDbPassword = Read-Host '로컬 DB 비밀번호' -AsSecureString
$env:DB_PASSWORD = [System.Net.NetworkCredential]::new('', $localDbPassword).Password
```

**macOS / Linux**

```bash
printf '로컬 DB 비밀번호: '
IFS= read -r -s DB_PASSWORD
printf '\n'
export DB_PASSWORD
```

이미 컨테이너를 만들었다면 그때 넣은 비밀번호를 입력합니다. 환경변수를 바꿔도 기존 DB의 비밀번호는 바뀌지 않습니다.

### 2. 로컬 DB 생성 (최초 1회)

**Windows PowerShell**

```powershell
docker run --name gyeot-mysql --env "MYSQL_ROOT_PASSWORD=$env:DB_PASSWORD" --env MYSQL_DATABASE=gyeot --env TZ=Asia/Seoul -p 127.0.0.1:3307:3306 -v gyeot-mysql-data:/var/lib/mysql -d mysql:8.4
```

**macOS / Linux**

```bash
docker run --name gyeot-mysql --env "MYSQL_ROOT_PASSWORD=$DB_PASSWORD" --env MYSQL_DATABASE=gyeot --env TZ=Asia/Seoul -p 127.0.0.1:3307:3306 -v gyeot-mysql-data:/var/lib/mysql -d mysql:8.4
```

- 호스트 포트는 `3307`, 데이터는 `gyeot-mysql-data` 볼륨에 보관합니다.
- 이미 만든 컨테이너는 다시 만들지 않고, 재부팅 후에는 `docker start gyeot-mysql`로 시작합니다.
- 테이블은 서버를 처음 실행할 때 Flyway가 만듭니다.

처음 만든 직후에는 MySQL 초기화가 끝나지 않았을 수 있습니다. 서버를 실행하기 전에 로그에 `ready for connections`가 나왔는지 확인합니다.

```text
docker logs gyeot-mysql
```

### 3. 필수 키 설정

`JWT_SECRET`과 `SAFETY_INFO_ENCRYPTION_KEY`는 로컬에서도 필수입니다. Base64로 인코딩한 난수 키로, `JWT_SECRET`은 32바이트 이상, `SAFETY_INFO_ENCRYPTION_KEY`는 정확히 32바이트여야 합니다. 없거나 형식이 틀리면 서버가 시작되지 않습니다. 아래 명령은 두 키를 각각 32바이트로 생성하고, 화면에 출력하지 않은 채 현재 터미널에 설정합니다.

**Windows PowerShell**

```powershell
function New-Base64Key {
    $bytes = New-Object byte[] 32
    $rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
    try { $rng.GetBytes($bytes); [Convert]::ToBase64String($bytes) }
    finally { $rng.Dispose(); [Array]::Clear($bytes, 0, $bytes.Length) }
}
$env:JWT_SECRET = New-Base64Key
$env:SAFETY_INFO_ENCRYPTION_KEY = New-Base64Key
```

**macOS / Linux (OpenSSL 필요)**

```bash
export JWT_SECRET="$(openssl rand -base64 32)"
export SAFETY_INFO_ENCRYPTION_KEY="$(openssl rand -base64 32)"
```

- 키는 팀원별로 각자 만들고 공유하지 않습니다.
- 한 번 만든 키는 IntelliJ Run Configuration이나 개인 Secret 저장소에 보관해 계속 씁니다. `JWT_SECRET`을 바꾸면 기존 토큰을, `SAFETY_INFO_ENCRYPTION_KEY`를 바꾸면 이미 암호화해 저장한 안심카드 정보를 읽을 수 없습니다.

### 4. 서버 실행

```powershell
# Windows PowerShell
.\gradlew.bat bootRun
```

```bash
# macOS / Linux
./gradlew bootRun
```

- IntelliJ에서는 `GyeotApplication` 실행 버튼으로 시작할 수 있습니다.
- 실행 후 [Swagger UI](http://localhost:8080/swagger-ui/index.html)에서 API를 확인합니다.
- macOS / Linux에서 Wrapper 실행 권한 오류가 나면 `chmod +x gradlew`를 실행한 뒤 다시 시도합니다.

---

## 환경변수와 프로필

변수 이름은 [.env.example](../.env.example)을 참고합니다. `.env` 파일은 자동으로 읽지 않으므로 터미널 환경변수나 IntelliJ Run Configuration으로 주입합니다. 실제 비밀번호, 키, 운영 접속값은 README, GitHub, Notion에 기록하지 않습니다.

| 변수 | local | prod | 설명 |
| --- | --- | --- | --- |
| `DB_PASSWORD` | 직접 설정 권장 (위 실행 절차에서는 필수) | 필수 | 로컬은 컨테이너를 만들 때 넣은 비밀번호 |
| `JWT_SECRET` | 필수 | 필수 | JWT 서명 키 |
| `SAFETY_INFO_ENCRYPTION_KEY` | 필수 | 필수 | 안심카드 민감정보 암호화 키 (AES-256) |
| `DB_URL`, `DB_USERNAME` | 기본값 사용 | 필수 | 로컬 기본값은 `localhost:3307`, `root` |
| `INVITATION_BASE_URL` | `http://localhost:5173/invitations` | 필수 | 초대 링크의 프론트 경로 |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173` | 필수 | 허용할 프론트 origin |
| `COOKIE_SECURE` | `false` | `true` | HTTPS 환경에서는 `true` |
| `COOKIE_SAME_SITE` | `Lax` | `Lax` | `None`으로 바꾸려면 `Secure`가 필요 |
| `COOKIE_DOMAIN` | 비움 | 배포 도메인 기준 | 비우면 host-only 쿠키 |
| `JWT_ISSUER`, `JWT_ACCESS_TTL`, `JWT_REFRESH_TTL` | `gyeot`, `PT15M`, `P30D` | 같음 | 토큰 발급자와 유효기간 |
| `REFRESH_COOKIE_NAME`, `REFRESH_COOKIE_PATH` | `refresh_token`, `/api/auth` | 같음 | Refresh 쿠키 이름과 경로 |

`.env.example`의 `COOKIE_SECURE=false`는 로컬용이므로 운영에 그대로 쓰지 않습니다. 환경변수로 `false`를 넣으면 prod 기본값 `true`를 덮어씁니다.

| 설정 파일 | 용도 |
| --- | --- |
| [application.yaml](../src/main/resources/application.yaml) | 공통 설정, 기본 프로필 `local` |
| [application-local.yaml](../src/main/resources/application-local.yaml) | 로컬 개발 |
| [application-test.yaml](../src/main/resources/application-test.yaml) | 자동 테스트 (DB는 Testcontainers) |
| [application-prod.yaml](../src/main/resources/application-prod.yaml) | 개발 서버(운영) |

모든 프로필에서 테이블은 Flyway가 만들고, Hibernate는 엔티티와 테이블이 맞는지만 확인합니다(`ddl-auto: validate`). 시각 기준은 `Asia/Seoul`이며, 날짜는 `DATE`, 시각은 `DATETIME(6)`을 사용합니다.

---

## DB 스키마와 마이그레이션 (Flyway)

로컬, 테스트, 운영이 같은 스키마(생성 컬럼, UNIQUE, CHECK 포함)를 쓰도록 DB 테이블은 Flyway 마이그레이션 파일로 관리합니다.

- 마이그레이션 위치: [src/main/resources/db/migration](../src/main/resources/db/migration)
- 서버가 시작될 때 Flyway가 아직 적용하지 않은 파일만 버전 순서대로 실행하고, 적용 기록을 `flyway_schema_history`에 남깁니다.
- 그다음 Hibernate가 엔티티와 테이블이 맞는지 확인합니다. 맞지 않으면 서버가 시작되지 않습니다.
- `validate`는 테이블, 컬럼, 타입만 확인합니다. 생성 컬럼, UNIQUE, CHECK, 인덱스는 잡지 못하므로 제약 동작은 테스트로 확인합니다. (예: `SchemaConstraintTest`)

### 마이그레이션 작성 규칙

1. **엔티티를 바꾸면 마이그레이션도 같은 PR에 넣습니다.** 컬럼 추가, 타입이나 NULL 여부 변경, 인덱스, 제약 모두 해당합니다.
2. **develop에 병합된 마이그레이션 파일은 수정하지 않습니다.** 고칠 내용은 새 버전 파일로 추가합니다. 적용된 파일이 바뀌면 체크섬 불일치로 서버가 시작되지 않습니다.
3. **파일 이름**은 `V{번호}__{영문_snake_case_설명}.sql`입니다. 밑줄은 두 개입니다. (예: `V2__add_request_response_deadline_hours.sql`)
4. **버전 번호**는 최신 develop의 가장 큰 번호 + 1로 정하고 PR 본문에 적습니다. 병합 직전에 다른 PR이 같은 번호를 먼저 썼으면 번호를 올립니다.
   - 번호를 바꾼 마이그레이션을 로컬 DB에 이미 적용했다면 해당 DB를 새로 만들어 검증합니다.
   - 개발 서버 DB에 이미 적용한 파일은 번호나 내용을 바꾸지 않습니다.
5. **엔티티에 매핑하지 않는 제약**(생성 컬럼 + UNIQUE, CHECK)은 마이그레이션에만 있으므로, 이 제약이 막는 경우를 테스트로 확인합니다.
6. **데이터가 있는 테이블**에 NOT NULL 컬럼을 추가하거나 값을 바꿀 때는 기존 행을 채우는 SQL을 같은 파일에 넣습니다.

### Flyway 오류로 로컬 서버가 시작되지 않을 때

Flyway 도입 전에 만든 로컬 DB이거나, 로컬에만 적용한 마이그레이션이 develop과 달라진 경우입니다. 로컬 데이터가 필요 없으면 컨테이너와 볼륨을 지우고 [2. 로컬 DB 생성](#2-로컬-db-생성-최초-1회)부터 다시 진행합니다.

```text
docker rm -f gyeot-mysql
docker volume rm gyeot-mysql-data
```

볼륨을 지우면 로컬 데이터는 복구할 수 없습니다. 보존할 데이터가 있으면 먼저 팀장과 방법을 정합니다.

---

## 빌드와 테스트

| 목적 | Windows PowerShell | macOS / Linux |
| --- | --- | --- |
| 테스트 실행 | `.\gradlew.bat test` | `./gradlew test` |
| 테스트 포함 전체 빌드 | `.\gradlew.bat build` | `./gradlew build` |
| 테스트 제외 빌드 | `.\gradlew.bat build -x test` | `./gradlew build -x test` |

- 통합 테스트는 Testcontainers로 MySQL 8.4를 따로 띄우므로 **Docker가 실행 중이어야 합니다.** 개발용 MySQL 컨테이너와는 별개입니다.
- `Could not find a valid Docker environment`가 나오면 Docker Desktop 실행과 연결 상태를 확인합니다.
- `build -x test`는 컴파일과 JAR 생성만 확인합니다. 테스트 통과를 뜻하지 않으므로 PR에는 실제로 확인한 결과만 적습니다.
- CI([ci.yaml](../.github/workflows/ci.yaml))는 `develop`, `main` 대상 PR과 `develop` Push에서 `./gradlew build`를 실행합니다.

---

## 인증 연동

로그인 사용자 ID, Bearer 토큰, CSRF 토큰, Refresh 쿠키, 재발급과 로그아웃 흐름은 [인증 연동 안내](authentication.md)를 참고합니다.

- Access Token은 프론트 메모리에 보관하고, Refresh Token은 HttpOnly 쿠키로만 주고받습니다.
- 쿠키를 주고받는 요청은 브라우저에서 `credentials: "include"`로 보냅니다.
- Refresh 쿠키가 포함된 POST · PUT · PATCH · DELETE 등의 요청에는 CSRF 토큰이 필요합니다. GET 등 안전한 메서드는 제외합니다.

---

## 협업 규칙

1. **Issue 생성 → develop 최신화 → 작업 브랜치 → 개발 · Commit → PR → 리뷰 → develop 병합** 순서로 진행합니다. 기본 단위는 **1 Issue → 1 Branch → 1 PR**입니다.
2. 브랜치는 `{type}/{issue-number}-{description}` 형식이며, 설명은 영문 소문자 kebab-case입니다. type은 `feat`, `fix`, `refactor`, `test`, `docs`, `chore`를 사용합니다.
3. 커밋은 `type: 작업 내용 (#이슈번호)` 형식으로, 의미 있는 변경 단위로 나눕니다.
4. PR은 작업 브랜치에서 `develop`으로 만들고 [PR 템플릿](../.github/pull_request_template.md)을 사용합니다. 제목은 `[Type] 작업 내용`, 본문에 `Closes #번호` 또는 `Related to #번호`를 적습니다.
5. CI 통과와 1명 이상의 Approve를 원칙으로 합니다. 관련 영역 담당자를 리뷰어로 지정하고, 공통 코드나 다른 영역을 바꿀 때는 먼저 팀에 공유합니다.
6. 병합 전에 수정이 필요한 리뷰 의견은 반영하거나 리뷰어와 논의해 해결합니다. 충돌은 다른 팀원의 코드를 임의로 지우지 않고 해결합니다.
7. 주요 Entity와 연관관계, DB 스키마, 인증 · 인가, 권한 공통 로직, 공통 응답 · 예외 처리를 바꾸는 PR은 병합 전에 Approve를 받습니다.
8. 병합은 GitHub의 **Create a merge commit**으로 합니다. `main`, `develop`에 직접 Push하거나 로컬에서 직접 Merge하지 않습니다.
9. 작업 브랜치 최신화는 최신 `develop`을 Merge하는 방식으로 하고, 공용 브랜치 force push는 하지 않습니다.
10. `develop → main` 배포 PR은 백엔드 팀장이 만들고 병합합니다.
