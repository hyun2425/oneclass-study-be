# OneClass Study Backend

Spring Boot 3 기반 백엔드 프로젝트입니다.

## 기술 스택

- **Java 17**
- **Spring Boot 3.3.0**
- **Gradle**
- **Spring Data JPA**
- **Spring Security**
- **MySQL / H2 Database**

## 프로젝트 구조

```
src/
├── main/
│   ├── java/com/oneclass/study/
│   │   ├── config/          # 설정 클래스
│   │   ├── controller/      # REST 컨트롤러
│   │   ├── service/         # 비즈니스 로직
│   │   ├── repository/      # 데이터 접근 계층
│   │   ├── domain/          # 엔티티 클래스
│   │   ├── dto/             # 데이터 전송 객체
│   │   └── exception/       # 예외 처리
│   └── resources/
│       ├── application.yml          # 기본 설정
│       ├── application-dev.yml      # 개발 환경 설정
│       └── application-prod.yml     # 운영 환경 설정
└── test/
    └── java/com/oneclass/study/     # 테스트 코드
```

## 사전 요구사항

### Java 버전 설정

이 프로젝트는 **Java 17 이상**이 필요합니다. 시스템에 Java 17이 설치되어 있다면, 다음 명령어로 Java 17을 기본값으로 설정하세요:

```bash
# Java 17로 JAVA_HOME 설정 (현재 세션용)
export JAVA_HOME=$(/usr/libexec/java_home -v 17)

# 영구적으로 설정하려면 ~/.zshrc에 추가
echo 'export JAVA_HOME=$(/usr/libexec/java_home -v 17)' >> ~/.zshrc
source ~/.zshrc
```

설정 확인:
```bash
java -version  # Java 17 이상이어야 합니다
```

## 실행 방법

### 1. 프로젝트 빌드

```bash
./gradlew build
```

### 2. 애플리케이션 실행

```bash
./gradlew bootRun
```

또는 IDE에서 `OneclassStudyApplication` 클래스를 실행합니다.

### 3. 개발 환경으로 실행

```bash
./gradlew bootRun --args='--spring.profiles.active=dev'
```

## API 엔드포인트

### Health Check
- `GET /api/health` - 서버 상태 확인

## 데이터베이스 설정

### 개발 환경 (H2)
- 기본적으로 H2 인메모리 데이터베이스를 사용합니다.
- H2 콘솔: http://localhost:8080/h2-console
- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: (비어있음)

### 운영 환경 (MySQL)
환경 변수로 설정:
```bash
export DB_URL=jdbc:mysql://localhost:3306/oneclass_study
export DB_USERNAME=root
export DB_PASSWORD=your_password
```

또는 `application-prod.yml` 파일을 직접 수정합니다.

## CORS 설정

프론트엔드와의 통신을 위해 다음 주소들이 허용되어 있습니다:
- `http://localhost:5173` (Vite 기본 포트)
- `http://localhost:3000` (일반 React 개발 서버)

## 개발 가이드

### 새로운 엔티티 추가
1. `src/main/java/com/oneclass/study/domain/` 디렉토리에 엔티티 클래스 생성
2. `src/main/java/com/oneclass/study/repository/` 디렉토리에 Repository 인터페이스 생성
3. `src/main/java/com/oneclass/study/service/` 디렉토리에 Service 클래스 생성
4. `src/main/java/com/oneclass/study/controller/` 디렉토리에 Controller 클래스 생성

### 테스트 실행
```bash
./gradlew test
```

## 참고사항

- Java 17 이상이 필요합니다.
- Spring Boot 3.x는 Java 17 이상을 요구합니다.

# oneclass-study-be
