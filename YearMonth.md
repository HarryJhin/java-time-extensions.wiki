`java.time.YearMonth` 클래스는 연도와 월을 나타내는 클래스입니다.

이 페이지에서는 `java-time-extensions` 라이브러리에서 어떻게 확장 프로퍼티, 확장 함수, 중위 함수를 사용할 수 있는지 설명합니다.

## 1 instance 생성

`YearMonth` 인스턴스를 생성하는 방법은 다음과 같습니다:

- [`String.toYearMonth(): YearMonth`](#11-stringtoyearmonth-yearmonth)
- [`String.toYearMonthOrNull(): YearMonth?`](#12-stringtoyearmonthornull-yearmonth)
- [`String.toYearMonth(String): YearMonth`](#13-stringtoyearmonthstring-yearmonth)
- [`String.toYearMonthOrNull(String): YearMonth?`](#14-stringtoyearmonthornullstring-yearmonth)
- [`String.toYearMonth(DateTimeFormatter): YearMonth`](#15-stringtoyearmonthdatetimeformatter-yearmonth)
- [`String.toYearMonthOrNull(DateTimeFormatter): YearMonth?`](#16-stringtoyearmonthornulldatetimeformatter-yearmonth)

### 1.1 String.toYearMonth(): YearMonth

`String`을 `YearMonth`로 변환하려면 `toYearMonth()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import java.time.YearMonth

val yearMonth: YearMonth = "2024-01".toYearMonth()
```

`String` 값은 반드시 `yyyy-MM` 형식이어야 합니다. 그렇지 않으면 `DateTimeParseException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면
[`toYearMonthOrNull()`](#12-stringtoyearmonthornull-yearmonth) 확장 함수를 사용하십시오.

### 1.2 String.toYearMonthOrNull(): YearMonth?

`String`을 `YearMonth`로 변환하면서
예외가 발생한 경우 `null`을 반환하려면 `toYearMonthOrNull()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonthOrNull
import java.time.YearMonth

val yearMonth: YearMonth? = "2024-01-01".toYearMonthOrNull() // null
```

`String` 값이 `yyyy-MM` 형식이 아니라면 `null`을 반환합니다.

`null`을 반환하는 대신 형식을 지정하려면
[`toYearMonth(String)`](#13-stringtoyearmonthstring-yearmonth) 확장 함수를 사용하십시오.

### 1.3 String.toYearMonth(String): YearMonth

`String`을 지정한 패턴을 사용하여 `YearMonth`로 변환하려면 `toYearMonth(String)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import java.time.YearMonth

val yearMonth: YearMonth = "24-01".toYearMonth("yy-MM") // 2024-01
```

`String` 값이 지정한 형식이 아니라면 `DateTimeParseException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면
[`toYearMonthOrNull(String)`](#14-stringtoyearmonthornullstring-yearmonth) 확장 함수를 사용하십시오.

### 1.4 String.toYearMonthOrNull(String): YearMonth?

`String`을 지정한 패턴을 사용하여 `YearMonth`로 변환하면서
예외가 발생한 경우 `null`을 반환하려면 `toYearMonthOrNull(String)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonthOrNull
import java.time.YearMonth

val yearMonth: YearMonth? = "24/01".toYearMonthOrNull("yy-MM") // null
```

`String` 값이 지정한 형식이 아니라면 `null`을 반환합니다.

형식을 지정할 때 `String` 대신 `DateTimeFormatter`를 사용하려면
[`toYearMonth(DateTimeFormatter)`](#15-stringtoyearmonthdatetimeformatter-yearmonth) 확장 함수를 사용하십시오.

### 1.5 String.toYearMonth(DateTimeFormatter): YearMonth

`String`을 `DateTimeFormatter`를 사용하여 `YearMonth`로 변환하려면 `toYearMonth(DateTimeFormatter)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import java.time.YearMonth
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yy-MM")
val yearMonth: YearMonth = "24-01".toYearMonth(formatter) // 2024-01
```

`String`이 지정한 형식과 일치하지 않는 경우 `DateTimeParseException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면
[`toYearMonthOrNull(String)`](#16-stringtoyearmonthornulldatetimeformatter-yearmonth) 확장 함수를 사용하십시오.

### 1.6 String.toYearMonthOrNull(DateTimeFormatter): YearMonth?

`String`을 `DateTimeFormatter`를 사용하여 `YearMonth`로 변환하면서
예외가 발생한 경우 `null`을 반환하려면 `toYearMonthOrNull(DateTimeFormatter)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonthOrNull
import java.time.YearMonth
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yy-MM")
val yearMonth: YearMonth? = "24/01".toYearMonthOrNull(formatter) // null
```

`String`이 지정한 형식과 일치하지 않는 경우 `null`을 반환합니다.

## 2 YearMonth to TemporalAmount

`YearMonth` 인스턴스는 연도와 월 정보를 가지고 있습니다. 따라서 `YearMonth`는 `Period`로 변환할 수 있습니다.

지원하는 확장 프로퍼티는 다음과 같습니다:

- [`YearMonth.years: Period`](#21-yearmonthyears-period)
- [`YearMonth.months: Period`](#22-yearmonthmonths-period)

### 2.1 YearMonth.years: Period

`YearMonth` 인스턴스에서 연도 값을 가져오려면 `years` 확장 프로퍼티를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import io.github.harryjhin.java.time.extension.years
import java.time.YearMonth
import java.time.Period

val yearMonth: YearMonth = "2024-01".toYearMonth()
val period: Period = yearMonth.years // P2024Y
```

### 2.2 YearMonth.months: Period

`YearMonth` 인스턴스에서 월 값을 가져오려면 `months` 확장 프로퍼티를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import io.github.harryjhin.java.time.extension.months
import java.time.YearMonth
import java.time.Period

val yearMonth: YearMonth = "2024-01".toYearMonth()
val period: Period = yearMonth.months // P1M
```

## 3 연산

`YearMonth` 인스턴스에서 지원하는 연산은 다음과 같습니다:

- [`YearMonth.plus(TemporalAmount): YearMonth`](#31-yearmonthplustemporalamount-yearmonth)
- [`YearMonth.minus(TemporalAmount): YearMonth`](#32-yearmonthminustemporalamount-yearmonth)

### 3.1 YearMonth.plus(TemporalAmount): YearMonth

`YearMonth` 인스턴스에 `TemporalAmount`를 더하려면 `plus`(`+`) 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import io.github.harryjhin.java.time.extension.years
import java.time.YearMonth

var yearMonth: YearMonth = "2024-01".toYearMonth()
yearMonth += 1.years // 2025-01
```

### 3.2 YearMonth.minus(TemporalAmount): YearMonth

`YearMonth` 인스턴스에서 `TemporalAmount`를 빼려면 `minus`(`-`) 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import io.github.harryjhin.java.time.extension.months
import java.time.YearMonth

var yearMonth: YearMonth = "2024-01".toYearMonth()
yearMonth -= 1.months // 2023-12
```

## 4 중위 연산자

`YearMonth` 인스턴스에서 지원하는 중위 함수는 다음과 같습니다:

- [`YearMonth.at(dayOfMonth): LocalDate`](#41-yearmonthatdayofmonth-localdate)
- [`YearMonth.between(YearMonth): Period`](#42-yearmonthbetweenyearmonth-period)

### 4.1 YearMonth.at(dayOfMonth): LocalDate

`YearMonth`와 `dayOfMonth`를 결합하여 `LocalDate` 인스턴스를 생성하려면 `at` 중위 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toYearMonth
import java.time.YearMonth
import java.time.LocalDate

val yearMonth: YearMonth = "2024-01".toYearMonth()
val date: LocalDate = yearMonth at 1 // 2024-01-01
```

### 4.2 YearMonth.between(YearMonth): Period

두 `YearMonth` 인스턴스 사이의 차이를 `Period`로 가져오려면 `between` 중위 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.between
import io.github.harryjhin.java.time.extension.toYearMonth
import java.time.YearMonth
import java.time.Period

val start: YearMonth = "2024-01".toYearMonth()
val end: YearMonth = "2025-01".toYearMonth()
val period: Period = start between end // P1Y
```

## 5 YearMonth to String

`YearMonth` 인스턴스를 `String`으로 변환하려면 다음 확장 함수를 사용하십시오:

- [`YearMonth.toString(String): String`](#51-yearmonthtostringstring-string)
- [`YearMonth.toString(DateTimeFormatter): String`](#52-yearmonthtostringdatetimeformatter-string)

### 5.1 YearMonth.toString(String): String

`YearMonth` 인스턴스를 지정한 패턴을 사용하여 `String`으로 변환하려면 `toString(String)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toString
import io.github.harryjhin.java.time.extension.toYearMonth
import java.time.YearMonth

val yearMonth: YearMonth = "2024-01".toYearMonth()
val result: String = yearMonth.toString("yyMM") // 2401
```

### 5.2 YearMonth.toString(DateTimeFormatter): String

`YearMonth` 인스턴스를 `DateTimeFormatter`를 사용하여 `String`으로 변환하려면 `toString(DateTimeFormatter)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toString
import io.github.harryjhin.java.time.extension.toYearMonth
import java.time.YearMonth
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yyMM")
val yearMonth: YearMonth = "2024-01".toYearMonth()
val result: String = yearMonth.toString(formatter) // 2401
```
