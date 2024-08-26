`java.time.Month` 클래스는 월을 나타내는 클래스입니다.

이 페이지에서는 `java-time-extensions`에서 제공하는 `Month` 클래스의 확장 기능에 대해 설명합니다.

## instance 생성

### Int to Month

`Int`를 `Month`로 변환하려면 `toMonth()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toMonth
import java.time.Month

val month: Month = 1.toMonth()
println(month) // JANUARY
```

만약 `Int`가 `Month`의 범위를 벗어나면 `IllegalArgumentException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면 `toMonthOrNull()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toMonthOrNull
import java.time.Month

val month: Month? = 13.toMonthOrNull()
println(month) // null
```

### Long to Month

`Long`을 `Month`로 변환하려면 `toMonth()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toMonth
import java.time.Month

val month: Month = 1L.toMonth()
println(month) // JANUARY
```

만약 `Long`이 `Month`의 범위를 벗어나면 `IllegalArgumentException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면 `toMonthOrNull()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toMonthOrNull
import java.time.Month

val month: Month? = 13L.toMonthOrNull()
println(month) // null
```

## 연산

`Month` 인스턴스에 대해 다음 연산을 수행할 수 있습니다:

- `+`
- `-`

위 연산을 수행하기 위해 `TemporalAmount` 인스턴스가 필요하며, `Month` 인스턴스를 `Period`로 변환할 수 있습니다.

### Month to Period

`Month` 인스턴스를 `Period`로 변환하려면 `months` 확장 프로퍼티를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.months
import java.time.Month
import java.time.Period

val period: Period = Month.JANUARY.months
println(period) // P1M
```

### plus

`Temporal` 인스턴스에 `Period`를 더하려면 `+` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.months
import io.github.harryjhin.java.time.extension.toLocalDate
import java.time.LocalDate

val date: LocalDate = "2024-01-01".toLocalDate()
println(date + 1.months) // 2024-02-01
```

### minus

`Temporal` 인스턴스에서 `Period`를 빼려면 `-` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.months
import io.github.harryjhin.java.time.extension.toLocalDate
import java.time.LocalDate

val date: LocalDate = "2024-01-01".toLocalDate()
println(date - 1.months) // 2023-12-01
```

## 중위 연산자 at

`Month` 인스턴스에 `at` 연산자를 사용하여 다른 `java.time` 클래스로 변환할 수 있습니다.

### Month at Year = `YearMonth`

`Month`와 `Year`를 결합하여 `YearMonth`로 변환하려면 `at` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toMonth
import io.github.harryjhin.java.time.extension.toYear
import java.time.Month
import java.time.Year
import java.time.YearMonth

val year: Year = 2024.toYear()
val month: Month = 1.toMonth()

val yearMonth: YearMonth = year at month

println(yearMonth) // 2024-01
```

### Month at dayOfMonth = `MonthDay`

`Month`와 `dayOfMonth`를 결합하여 `MonthDay`로 변환하려면 `at` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toMonth
import java.time.Month
import java.time.MonthDay

val month: Month = 1.toMonth()
val dayOfMonth: Int = 1

val monthDay: MonthDay = month at dayOfMonth

println(monthDay) // --01-01
```
