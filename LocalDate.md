`java.time.LocalDate` 클래스는 연(Year), 월(Month), 일(Day)을 표현하는 클래스입니다.

이 페이지에서는 `java-time-extensions`에서 제공하는 `LocalDate` 클래스의 확장 기능에 대해 설명합니다.

## instance 생성

### String to LocalDate

`String`을 `LocalDate`로 변환하려면 `toLocalDate()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import java.time.LocalDate

val date: LocalDate = "2024-01-01".toLocalDate()
println(date) // 2024-01-01
```

만약 `String`이 올바른 형식이 아니라면 `DateTimeParseException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면 `toLocalDateOrNull()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDateOrNull
import java.time.LocalDate

val date: LocalDate? = "2024-01-01-01".toLocalDateOrNull()
println(date) // null
```

만약 `String`이 일반적인 `yyyy-MM-dd` 형식이 아니라면 `toLocalDate(String)` 또는 `toLocalDate(DateTimeFormatter)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import java.time.LocalDate

val date: LocalDate = "24/01/01".toLocalDate("yy/MM/dd")
println(date) // 2024-01-01
```

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import java.time.LocalDate
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yy/MM/dd")
val date: LocalDate = "24/01/01".toLocalDate(formatter)
println(date) // 2024-01-01
```

만약 `String`이 지정한 형식과 일치하지 않는 경우 `DateTimeParseException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면 `toLocalDateOrNull(String)` 또는 `toLocalDateOrNull(DateTimeFormatter)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDateOrNull
import java.time.LocalDate

val date: LocalDate? = "24/01/01".toLocalDateOrNull("yy/MM/dd")
println(date) // null
```

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDateOrNull
import java.time.LocalDate

val date: LocalDate? = "24/01/01".toLocalDateOrNull(DateTimeFormatter.ofPattern("yy/MM/dd"))
println(date) // null
```

## 연산

`LocalDate` 인스턴스에 대해 다음 연산을 수행할 수 있습니다:

- `+`
- `-`

위 연산을 수행하기 위해 `TemporalAmount` 인스턴스가 필요하며, `LocalDate` 인스턴스를 `Period`로 변환할 수 있습니다.

### LocalDate to Period

`LocalDate` 인스턴스를 `Period`로 변환할 수 있습니다.

#### LocalDate.years 확장 프로퍼티

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.years
import java.time.LocalDate
import java.time.Period

val date: LocalDate = "2024-01-01".toLocalDate()
val period: Period = date.years
println(period) // P2024Y
```

#### LocalDate.months 확장 프로퍼티

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.months
import java.time.LocalDate
import java.time.Period

val date: LocalDate = "2024-01-01".toLocalDate()
val period: Period = date.months
println(period) // P1M
```

#### LocalDate.days 확장 프로퍼티

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.days
import java.time.LocalDate
import java.time.Period

val date: LocalDate = "2024-01-01".toLocalDate()
val period: Period = date.days
println(period) // P1D
```

#### plus 연산

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.days
import java.time.LocalDate
import java.time.Period

val date: LocalDate = "2024-01-01".toLocalDate()
val period: Period = 1.days

println(date + period) // 2024-01-02
```

#### minus 연산

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.days
import java.time.LocalDate
import java.time.Period

val date: LocalDate = "2024-01-02".toLocalDate()
val period: Period = 1.days

println(date - period) // 2024-01-01
```

## 중위 연산자 at

`LocalDate` 인스턴스를 `at` 연산자를 사용하여 다른 java.time 클래스로 변환할 수 있습니다.

### LocalDate at LocalTime = `LocalDateTime`

`LocalDate`와 `LocalTime`을 `LocalDateTime`로 변환하려면 `at` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.toLocalTime
import java.time.LocalDate
import java.time.LocalTime
import java.time.LocalDateTime

val date: LocalDate = "2024-01-01".toLocalDate()
val time: LocalTime = "12:00".toLocalTime()

val dateTime: LocalDateTime = date at time

println(dateTime) // 2024-01-01T12:00
```
