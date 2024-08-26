`java.time.YearMonth` 클래스는 `Year`와 `Month`를 결합하여 연도와 월을 나타내는 클래스입니다.

이 페이지에서는 `java-time-extensios`에서 제공하는 `YearMonth` 클래스의 확장 기능에 대해 설명합니다.

## instance 생성

### String to YearMonth

`String`을 `YearMonth`로 변환하려면 `toYearMonth()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import java.time.YearMonth

val yearMonth: YearMonth = "2024-01".toYearMonth()
println(yearMonth) // 2024-01
```

만약 `String`이 올바른 형식이 아니라면 `DateTimeParseException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면 `toYearMonthOrNull()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonthOrNull
import java.time.YearMonth

val yearMonth: YearMonth? = "2024-01-01".toYearMonthOrNull()
println(yearMonth) // null
```

만약 `String`이 일반적인 `yyyy-MM` 형식이 아니라면 `toYearMonth(String)` 또는 `toYearMonth(DateTimeFormatter)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import java.time.YearMonth

val yearMonth: YearMonth = "24-01".toYearMonth("yy-MM")
println(yearMonth) // 2024-01
```

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import java.time.YearMonth
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yy-MM")
val yearMonth: YearMonth = "24-01".toYearMonth(formatter)
println(yearMonth) // 2024-01
```

만약 `String`이 지정한 형식과 일치하지 않는 경우 `DateTimeParseException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면 `toYearMonthOrNull(String)` 또는 `toYearMonthOrNull(DateTimeFormatter)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonthOrNull
import java.time.YearMonth

val yearMonth: YearMonth? = "24/01".toYearMonthOrNull("yy-MM")
println(yearMonth) // null
```

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonthOrNull
import java.time.YearMonth
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yy-MM")
val yearMonth: YearMonth? = "24/01".toYearMonthOrNull(formatter)
println(yearMonth) // null
```

## 연산

`YearMonth` 인스턴스에 대해 다음 연산을 수행할 수 있습니다:

- `+`
- `-`

위 연산을 수행하기 위해 `TemporalAmount` 인스턴스가 필요하며, `YearMonth` 인스턴스를 `Period`로 변환할 수 있습니다.

### YearMonth to Period

`YearMonth` 인스턴스를 `Period`로 변환하려면 `years`, `months` 확장 프로퍼티를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import io.github.harryjhin.java.time.extension.years
import java.time.YearMonth

val yearMonth: YearMonth = "2024-01".toYearMonth()

val period: Period = yearMonth.years
println(period) // P2024Y
```

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import io.github.harryjhin.java.time.extension.months
import java.time.YearMonth

val yearMonth: YearMonth = "2024-01".toYearMonth()

val period: Period = yearMonth.months
println(period) // P1M
```

### plus

`Temporal` 인스턴스에 `Period`를 더하려면 `+` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import io.github.harryjhin.java.time.extension.years
import java.time.YearMonth

val yearMonth: YearMonth = "2024-01".toYearMonth()

println(yearMonth + 1.years) // 2025-01
```

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import io.github.harryjhin.java.time.extension.months
import java.time.YearMonth

val yearMonth: YearMonth = "2024-01".toYearMonth()

println(yearMonth + 1.months) // 2024-02
```

### minus

`Temporal` 인스턴스에서 `Period`를 빼려면 `-` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import io.github.harryjhin.java.time.extension.years
import java.time.YearMonth

val yearMonth: YearMonth = "2024-01".toYearMonth()

println(yearMonth - 1.years) // 2023-01
```

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import io.github.harryjhin.java.time.extension.months
import java.time.YearMonth

val yearMonth: YearMonth = "2024-01".toYearMonth()

println(yearMonth - 1.months) // 2023-12
```

## 중위 연산자 at

`YearMonth` 인스턴스에 `at` 연산자를 사용하여 다른 `java.time` 클래스로 변환할 수 있습니다.

### YearMonth at dayOfMonth = `LocalDate`

`YearMonth`와 `dayOfMonth`를 `LocalDate`로 변환하려면 `at` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toYearMonth
import java.time.YearMonth
import java.time.LocalDate

val yearMonth: YearMonth = "2024-01".toYearMonth()

val date: LocalDate = yearMonth at 1
println(date) // 2024-01-01
```
