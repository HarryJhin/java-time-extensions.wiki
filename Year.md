`java.time.Year` 클래스는 연도를 표현합니다.

이 페이지에서는 `java-time-extensions`에서 제공하는 `Year` 클래스의 확장 기능에 대해 설명합니다.

## instance 생성

### Int to Year

`Int`를 `Year`로 변환하려면 `toYear()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import java.time.Year

val year: Year = 2024.toYear()
println(year) // 2024
```

만약 `Int`가 유효한 연도가 아닌 경우 `DateTimeException`이 발생합니다.

예외를 던지지 않고 `null`을 반환하려면 `toYearOrNull()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearOrNull
import java.time.Year

val year: Year? = (Year.MAX_VALUE + 1).toYearOrNull()
println(year) // null
```

### Long to Year

`Long`을 `Year`로 변환하려면 `toYear()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import java.time.Year

val year: Year = 2024L.toYear()
println(year) // 2024
```

만약 `Long`이 유효한 연도가 아닌 경우 `DateTimeException`이 발생합니다.

예외를 던지지 않고 `null`을 반환하려면 `toYearOrNull()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearOrNull
import java.time.Year

val year: Year? = (Year.MAX_VALUE + 1L).toYearOrNull()
println(year) // null
```

### String to Year

`String`을 `Year`로 변환하려면 `toYear()` 확장 함수를 사용하십시오.

```kotlin
val year: Year = "2024".toYear()
println(year) // 2024
```

만약 `String`이 유효한 연도가 아닌 경우 `DateTimeException`이 발생합니다.

예외를 던지지 않고 `null`을 반환하려면 `toYearOrNull()` 확장 함수를 사용하십시오.

```kotlin
val year: Year? = "24".toYearOrNull()
println(year) // null
```

문자열이 일반적인 연도 형식 `yyyy`가 아닌 경우 `toYear(String)` 또는 `toYear(DateTimeFormatter)`를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYear

println("24".toYear("yy")) // 2024
```

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yy")
println("24".toYear(formatter)) // 2024
```

## Year to Period

`Year` 인스턴스를 `Period`로 변환할 수 있습니다.

### Year.years 확장 프로퍼티

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import io.github.harryjhin.java.time.extension.years
import java.time.Period
import java.time.Year

val year: Year = 2024.toYear()
val period: Period = year.years
println(period) // P2024Y
```

### plus 연산

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import io.github.harryjhin.java.time.extension.years

println(2024.toYear() + 1.years) // 2025
```

### minus 연산

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import io.github.harryjhin.java.time.extension.years

println(2024.toYear() - 1.years) // 2023
```

## 중위 연산자 at

`Year` 인스턴스를 `at` 연산자를 사용하여 다른 java.time 클래스로 변환할 수 있습니다.

### Year at Month = `YearMonth`

`Year`와 `Month`를 `YearMonth`로 변환하려면 `at` 연산자를 사용하십시오.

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

### Year at MonthDay = `LocalDate`

`Year`와 `MonthDay`를 `LocalDate`로 변환하려면 `at` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toYear
import java.time.MonthDay
import java.time.Year
import java.time.LocalDate

val year: Year = 2024.toYear()
val monthDay: MonthDay = MonthDay.of(1, 1)

val date: LocalDate = year at monthDay

println(date) // 2024-01-01
```

### Year at dayOfYear = `LocalDate`

`Year`와 `Int`(dayOfYear)를 `LocalDate`로 변환하려면 `at` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toYear
import java.time.Year
import java.time.LocalDate

val year: Year = 2024.toYear()

val date: LocalDate = year at 1

println(date) // 2024-01-01
```
