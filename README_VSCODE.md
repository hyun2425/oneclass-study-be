# VS Code에서 Java 17 설정 가이드

## 문제 해결 단계

VS Code에서 여전히 Java 11 에러가 발생하는 경우, 다음 단계를 따라주세요:

### 1단계: Java Language Server 워크스페이스 정리

1. **Command Palette 열기**: `Cmd + Shift + P` (Mac) 또는 `Ctrl + Shift + P` (Windows)
2. `Java: Clean Java Language Server Workspace` 입력 후 선택
3. "Restart and delete" 클릭

### 2단계: VS Code 완전 재시작

1. VS Code를 완전히 종료 (모든 창 닫기)
2. 터미널에서 프로젝트 디렉토리로 이동:
   ```bash
   cd /Users/hyun2425/workspace/oneclass/oneclass-study-be
   export JAVA_HOME=$(/usr/libexec/java_home -v 17)
   code .
   ```

### 3단계: Java Runtime 확인

1. `Cmd + Shift + P` → `Java: Configure Java Runtime` 실행
2. Java 17이 기본값으로 선택되어 있는지 확인
3. 없다면 "+" 버튼을 눌러 다음 경로 추가:
   ```
   /Users/hyun2425/Library/Java/JavaVirtualMachines/ms-17.0.16/Contents/Home
   ```

### 4단계: Gradle 프로젝트 새로고침

1. `Cmd + Shift + P` → `Gradle: Refresh Gradle Project` 실행
2. 잠시 기다리면 프로젝트가 Java 17로 다시 빌드됩니다

### 5단계: 수동으로 Gradle 빌드 (선택사항)

터미널에서:
```bash
cd /Users/hyun2425/workspace/oneclass/oneclass-study-be
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
./gradlew clean build
```

## 설정 파일 확인

다음 파일들이 올바르게 설정되어 있는지 확인:

- `.vscode/settings.json` - Java 17 경로 설정
- `gradle.properties` - `org.gradle.java.home` 설정

## 여전히 문제가 있다면

1. **Java Extension Pack 재설치**:
   - 확장 프로그램에서 "Extension Pack for Java" 제거
   - VS Code 재시작
   - 다시 설치

2. **워크스페이스 설정 확인**:
   - `Cmd + Shift + P` → `Preferences: Open Workspace Settings (JSON)`
   - Java 17 경로가 올바른지 확인

3. **시스템 JAVA_HOME 설정**:
   ```bash
   echo 'export JAVA_HOME=$(/usr/libexec/java_home -v 17)' >> ~/.zshrc
   source ~/.zshrc
   ```


