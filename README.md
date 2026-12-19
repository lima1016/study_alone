# study_alone

혼자 공부한 내용을 코드로 정리하는 저장소입니다. 강의 실습, 디자인 패턴, 자바 문법, 코딩 테스트 풀이를 한곳에 모아 둡니다.

## 기술 스택

- Java 17, Kotlin 2.1
- Spring Boot 3.2 (Web, AOP)
- Spring AI 1.0 (OpenAI)
- Apache Spark SQL 2.4
- Lombok, JUnit 5
- Gradle

## 디렉터리 구성

소스는 `src/main/java/com/lima/study_alone/` 아래에 있습니다.

| 경로 | 내용 |
| --- | --- |
| `inflearn/designpatterns` | GoF 디자인 패턴 (생성 / 구조 / 행위 패턴) |
| `inflearn/thejava` | 더 자바: 함수형 인터페이스, Stream, Optional, CompletableFuture, Date/Time, 애노테이션 등 |
| `inflearn/springwithkim/advance` | 스프링 핵심 원리 고급편: 로그 추적기, 템플릿 메서드, AOP |
| `inflearn/springwithkim/threadandsync` | 멀티스레드와 동기화 |
| `inflearn/concurrency_programming` | 동시성 프로그래밍 |
| `inflearn/ezalgorithm` | 알고리즘 기초 |
| `inflearn/springai` | Spring AI (OpenAI 연동 설정) |
| `codingtest` | 코딩 테스트 풀이 (flab, 기업 코딩 테스트 등) |

테스트 코드는 `src/test/java/com/lima/study_alone/` 아래에 있습니다.

- `springwithkim/advance`: 로그 추적기, 템플릿 메서드, ThreadLocal, AOP 테스트
- `thejavatest/junit01`: JUnit 5 학습

## 실행

```bash
./gradlew build
./gradlew test
```

Spring AI 예제를 실행하려면 `src/main/resources/application.properties`의 `openai.api.key`에 OpenAI API 키를 넣어야 합니다. 실제 키는 커밋하지 마세요.

## 공부 예정

- Kafka
- OAuth
- Spring Batch
- Data Structure
- Spring Boot Security
- JPA
- Effective Java
- RxJava
- Spring Boot 개인 프로젝트
