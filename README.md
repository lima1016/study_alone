# study_alone

혼자 공부한 내용을 코드로 남기는 저장소입니다.

**Stack** · Java 17 · Kotlin 2.1 · Spring Boot 3.2 · Spring AI 1.0 · Spark SQL 2.4 · JUnit 5 · Gradle

## 학습 내용

경로 기준: `src/main/java/com/lima/study_alone/`

### Java
- `inflearn/thejava`: 함수형 인터페이스, Stream, Optional, CompletableFuture, Date/Time, 애노테이션
- `inflearn/concurrency_programming`: 동시성 프로그래밍
- `inflearn/springwithkim/threadandsync`: 멀티스레드와 동기화

### Spring
- `inflearn/springwithkim/advance`: 로그 추적기, 템플릿 메서드, ThreadLocal, AOP
- `inflearn/springai`: Spring AI + OpenAI 연동

### 디자인 패턴
- `inflearn/designpatterns`: GoF 23개 패턴 (생성 / 구조 / 행위)

### 알고리즘
- `inflearn/ezalgorithm`: 알고리즘 기초
- `codingtest`: 코딩 테스트 풀이

### 테스트
- `src/test/java/.../springwithkim/advance`: 스프링 고급편 실습 테스트
- `src/test/java/.../thejavatest/junit01`: JUnit 5

## 실행

```bash
./gradlew build
./gradlew test
```

Spring AI 예제는 `src/main/resources/application.properties`의 `openai.api.key`에 OpenAI API 키가 필요합니다. 실제 키는 커밋하지 마세요.

## 공부 예정

- [ ] JPA
- [ ] Spring Batch
- [ ] Spring Boot Security / OAuth
- [ ] Kafka
- [ ] RxJava
- [ ] 자료구조
- [ ] Effective Java
- [ ] Spring Boot 개인 프로젝트
