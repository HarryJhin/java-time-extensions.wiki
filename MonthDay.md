`java.time.MonthDay` 클래스는 월(Month)과 일(Day)을 나타내는 클래스입니다.

이 페이지에서는 `java-time-extensions`에서 제공하는 `MonthDay` 클래스의 확장 기능에 대해 설명합니다.

## instance 생성

### String to MonthDay

`String`을 `MonthDay`로 변환하려면 `toMonthDay()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toMonthDay
import java.time.MonthDay

val monthDay: MonthDay = "01-01".toMonthDay()
println(monthDay) // --01-01
```

만약 `String`이 올바른 형식이 아니라면 `DateTimeParseException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면 `toMonthDayOrNull()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toMonthDayOrNull
import java.time.MonthDay

val monthDay: MonthDay? = "01-01-01".toMonthDayOrNull()
println(monthDay) // null
```

만약 `String`이 일반적인 `MM-dd` 형식이 아니라면 `toMonthDay(String)` 또는 `toMonthDay(DateTimeFormatter)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toMonthDay
import java.time.MonthDay

val monthDay: MonthDay = "01/01".toMonthDay("MM/dd")
println(monthDay) // --01-01
```

```kotlin
import io.github.harryjhin.java.time.extension.toMonthDay
import java.time.MonthDay
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("MM/dd")
val monthDay: MonthDay = "01/01".toMonthDay(formatter)
println(monthDay) // --01-01
```

만약 `String`이 지정한 형식과 일치하지 않는 경우 `DateTimeParseException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면 `toMonthDayOrNull(String)` 또는 `toMonthDayOrNull(DateTimeFormatter)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toMonthDayOrNull
import java.time.MonthDay

val monthDay: MonthDay? = "01/01".toMonthDayOrNull("MM-dd")
println(monthDay) // null
```

```kotlin
import io.github.harryjhin.java.time.extension.toMonthDayOrNull
import java.time.MonthDay
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("MM-dd")
val monthDay: MonthDay? = "01/01".toMonthDayOrNull(formatter)
println(monthDay) // null
```

## 연산

`MonthDay` 인스턴스에 대해 다음 연산을 수행할 수 있습니다:

- `+`
- `-`

위 연산을 수행하기 위해 `TemporalAmount` 인스턴스가 필요하며, `MonthDay` 인스턴스를 `Period`로 변환할 수 있습니다.

### MonthDay to Period

`MonthDay` 인스턴스를 `Period`로 변환할 수 있습니다.

#### MonthDay.days 확장 프로퍼티

```kotlin
import io.github.harryjhin.java.time.extension.toMonthDay
import io.github.harryjhin.java.time.extension.days
import java.time.MonthDay
import java.time.Period

val monthDay: MonthDay = "01-01".toMonthDay()
val period: Period = monthDay.days
println(period) // P1D
```

#### MonthDay.months 확장 프로퍼티

```kotlin
import io.github.harryjhin.java.time.extension.toMonthDay
import io.github.harryjhin.java.time.extension.months
import java.time.MonthDay
import java.time.Period

val monthDay: MonthDay = "01-01".toMonthDay()
val period: Period = monthDay.months
println(period) // P1M
```

### plus

`MonthDay` 인스턴스에 `Period`를 더하면 `MonthDay`가 반환됩니다.

```kotlin
import io.github.harryjhin.java.time.extension.toMonthDay
import io.github.harryjhin.java.time.extension.days
import java.time.MonthDay
import java.time.Period

val monthDay: MonthDay = "01-01".toMonthDay()

val period: Period = 1.days

println(monthDay + period) // --01-02
```

### minus

`MonthDay` 인스턴스에서 `Period`를 빼면 `MonthDay`가 반환됩니다.

```kotlin
import io.github.harryjhin.java.time.extension.toMonthDay
import io.github.harryjhin.java.time.extension.days

val monthDay: MonthDay = "01-02".toMonthDay()

val period: Period = 1.days

println(monthDay - period) // --01-01
```

## 중위 연산자 at

`MonthDay` 인스턴스를 `at` 연산자를 사용하여 다른 java.time 클래스로 변환할 수 있습니다.

### MonthDay at Year = `LocalDate`

`MonthDay`와 `Year`를 `LocalDate`로 변환하려면 `at` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toMonthDay
import io.github.harryjhin.java.time.extension.toYear
import java.time.MonthDay
import java.time.Year
import java.time.LocalDate

val monthDay: MonthDay = "01-01".toMonthDay()

val year: Year = 2024.toYear()

val date: LocalDate = monthDay at year

println(date) // 2024-01-01
```

### MonthDay at year = `LocalDate`

`MonthDay`와 `year`를 `LocalDate`로 변환하려면 `at` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toMonthDay
import java.time.MonthDay
import java.time.LocalDate

val monthDay: MonthDay = "01-01".toMonthDay()

val date: LocalDate = monthDay at 2024

println(date) // 2024-01-01
```
