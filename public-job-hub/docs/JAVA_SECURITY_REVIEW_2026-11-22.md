# Java 보안 점검 기록 (2026-11-22)

## 점검 결과

- 기존 런타임 이미지 `eclipse-temurin:17-jre-alpine`은 패치 버전이 고정되지 않아 빌드 시점에 따라 취약한 JDK가 포함될 수 있었다.
- 기존 Spring Boot 3.5.16은 Spring Security 6.5.11과 Spring Framework 6.2.19를 사용했다. 두 버전은 2026-11-19 공개 보안 공지의 영향 범위에 포함된다.
- 코드에서 `ELRequestMatcher`, 제한적 `DataBinder`, WebFlux, RSocket, OAuth2 ClientRegistration 사용은 발견되지 않았다. 따라서 확인된 취약점의 직접 악용 조건은 없었지만, 향후 코드 변경까지 안전하게 보호하도록 수정판으로 업그레이드했다.
- 로컬 H2 프로필에 하드코딩되어 있던 기본 관리자 자격 증명을 제거했다.

## 적용한 수정

- 빌드·런타임 이미지를 `eclipse-temurin:17.0.21.1_2`로 고정했다.
- JVM에 `-XX:-UseBASE64Intrinsics`를 추가해 취약 코드 경로를 방어적으로 비활성화했다.
- Spring Boot를 4.0.10으로 올렸다.
  - Spring Security 7.0.9
  - Spring Framework 7.0.11
- Boot 4 전환에 맞춰 MockMvc 테스트 모듈과 패키지를 갱신했다.
- 기존 JSON 코드는 호환 모듈 `spring-boot-jackson2`로 유지해 기능 변경 없이 전환했다.
- Docker 빌드는 시스템 Gradle 대신 저장소의 Gradle Wrapper를 사용하도록 변경했다.

## 검증

- Java 운영 코드와 테스트 코드 컴파일 성공
- `bootJar` 생성 성공
- Spring Boot 4.0.10, Tomcat 11.0.27, Hibernate 7.2.25 기반 애플리케이션 기동 성공
- 해석된 의존성 확인: Spring Security 7.0.9, Spring Framework 7.0.11
- Docker Desktop이 실행 중이 아니어서 로컬 컨테이너 빌드는 수행하지 못했다. 배포 서버에서 아래 절차로 새 이미지를 강제 빌드하고 Java 버전을 확인해야 한다.

## 배포 후 확인 기준

```bash
docker exec public-job-hub-app-1 java -version
docker inspect public-job-hub-app-1 --format '{{json .Config.Cmd}} {{json .Config.Entrypoint}}'
./scripts/check-production-health.sh
```

`java -version`에 `17.0.21.1`이 표시되고 상태 점검이 `HEALTHY`여야 한다.
