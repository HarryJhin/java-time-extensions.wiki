**Kotlin 사용자**를 위한 `java.time` 패키지 확장 라이브러리입니다.

## 시작하기

### mavenCentral 저장소 추가

`java-time-extensions`를 사용하려면 `mavenCentral()` 저장소를 추가해야 합니다.

`settings.gradle` 또는 `settings.gradle.kts` 다음 내용을 추가합니다.

Gradle:

```gradle
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenCentral()
    }
}
```

Kotlin DSL:

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenCentral()
    }
}
```

또는 `build.gradle` 또는 `build.gradle.kts`에 저장소를 추가할 수도 있습니다.

Gradle:

```gradle
repositories {
    mavenCentral()
}
```

Kotlin DSL:

```kotlin
repositories {
    mavenCentral()
}
```

### 라이브러리 추가

`build.gradle` 또는 `build.gradle.kts` 다음 내용을 추가합니다.

Gradle:

```gradle
dependencies {
    implementation 'io.github.harryjhin:java-time-extensions:x.y.z' // x.y.z는 최신 버전으로 대체
}
```

Kotlin DSL:

```kotlin
dependencies {
    implementation("io.github.harryjhin:java-time-extensions:x.y.z") // x.y.z는 최신 버전으로 대체
}
```

## 라이브러리 구성

`java-time-extensions`는 `String` 인스턴스를 `java.time` 패키지의 클래스로 파싱하는 기본 확장 함수를 제공하는데 사용되는 패턴을 사용자가 지정할 수 있습니다.

기본 구성을 변경하려면 [Configuration](https://github.com/HarryJhin/java-time-extensions/wiki/Configuration)을 참조하세요.

## 라이브러리 지원 범위

`java-time-extensions`는 다음 클래스들에 대해 확장 기능을 제공합니다:

1. [`java.time.Year`](https://github.com/HarryJhin/java-time-extensions/wiki/Year)
2. [`java.time.Month`](https://github.com/HarryJhin/java-time-extensions/wiki/Month)
3. [`java.time.YearMonth`](https://github.com/HarryJhin/java-time-extensions/wiki/YearMonth)
4. [`java.time.MonthDay`](https://github.com/HarryJhin/java-time-extensions/wiki/MonthDay)
5. [`java.time.LocalDate`](https://github.com/HarryJhin/java-time-extensions/wiki/LocalDate)
6. [`java.time.LocalTime`](https://github.com/HarryJhin/java-time-extensions/wiki/LocalTime)
7. [`java.time.LocalDateTime`](https://github.com/HarryJhin/java-time-extensions/wiki/LocalDateTime)
8. [`java.time.OffsetTime`](https://github.com/HarryJhin/java-time-extensions/wiki/OffsetTime)
9. [`java.time.OffsetDateTime`](https://github.com/HarryJhin/java-time-extensions/wiki/OffsetDateTime)
10. [`java.time.Period`](https://github.com/HarryJhin/java-time-extensions/wiki/Period)
11. [`java.time.Duration`](https://github.com/HarryJhin/java-time-extensions/wiki/Duration)
