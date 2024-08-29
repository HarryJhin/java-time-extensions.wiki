`java.time.Year` 클래스는 연도를 표현하는 불변 클래스입니다.

이 페이지에서는 `java-time-extensions` 라이브러리에서 어떻게 확장 프로퍼티, 확장 함수, 중위 함수를 사용할 수 있는지 설명합니다.

## 1 instance 생성

`Year` 인스턴스를 생성하는 방법은 다음과 같습니다:

- [1 instance 생성](#1-instance-생성)
  - [1.1 Int.toYear(): Year](#11-inttoyear-year)
  - [1.2 Int.toYearOrNull(): Year?](#12-inttoyearornull-year)
  - [1.3 Long.toYear(): Year](#13-longtoyear-year)
  - [1.4 Long.toYearOrNull(): Year?](#14-longtoyearornull-year)
  - [1.5 String.toYear(): Year](#15-stringtoyear-year)
  - [1.6 String.toYearOrNull(): Year?](#16-stringtoyearornull-year)
  - [1.7 String.toYear(String): Year](#17-stringtoyearstring-year)
  - [1.8 String.toYearOrNull(String): Year?](#18-stringtoyearornullstring-year)
  - [1.9 String.toYear(DateTimeFormatter): Year](#19-stringtoyeardatetimeformatter-year)
  - [1.10 String.toYearOrNull(DateTimeFormatter): Year?](#110-stringtoyearornulldatetimeformatter-year)
- [2 Year to TemporalAmount](#2-year-to-temporalamount)
  - [2.1 Year.years: Period](#21-yearyears-period)
- [3 연산](#3-연산)
  - [3.1 Year.plus(TemporalAmount): Year](#31-yearplustemporalamount-year)
  - [3.2 Year.minus(TemporalAmount): Year](#32-yearminustemporalamount-year)
- [4 중위 함수](#4-중위-함수)
  - [4.1 Year.at(Month): YearMonth](#41-yearatmonth-yearmonth)
  - [4.2 Year.at(MonthDay): LocalDate](#42-yearatmonthday-localdate)
  - [4.3 Year.at(Int): LocalDate](#43-yearatint-localdate)
  - [4.4 Year.between(Year): Period](#44-yearbetweenyear-period)
- [5 Year to String](#5-year-to-string)
  - [5.1 Year.toString(String): String](#51-yeartostringstring-string)
  - [5.2 Year.toString(DateTimeFormatter): String](#52-yeartostringdatetimeformatter-string)

### 1.1 Int.toYear(): Year

`Int`를 `Year`로 변환하려면 `toYear()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import java.time.Year

val year: Year = 2024.toYear()
```

`Int` 값이 유효한 연도가 아닌 경우 `DateTimeException`이 발생합니다.

예외를 던지지 않고 `null`을 반환하려면
[`toYearOrNull()`](#12-inttoyearornull-year) 확장 함수를 사용하십시오.

### 1.2 Int.toYearOrNull(): Year?

`Int`를 `Year`로 변환하면서
예외가 발생한 경우 `null`을 반환하려면 `toYearOrNull()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearOrNull
import java.time.Year

val year: Year? = (Year.MAX_VALUE + 1).toYearOrNull() // null
```

### 1.3 Long.toYear(): Year

`Long`을 `Year`로 변환하려면 `toYear()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import java.time.Year

val year: Year = 2024L.toYear()
```

`Long` 값이 유효한 연도가 아닌 경우 `DateTimeException`이 발생합니다.

예외를 던지지 않고 `null`을 반환하려면
[`toYearOrNull()`](#14-longtoyearornull-year) 확장 함수를 사용하십시오.

### 1.4 Long.toYearOrNull(): Year?

`Long`을 `Year`로 변환하면서
예외가 발생한 경우 `null`을 반환하려면 `toYearOrNull()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearOrNull
import java.time.Year

val year: Year? = (Year.MAX_VALUE + 1L).toYearOrNull() // null
```

### 1.5 String.toYear(): Year

`String`을 `Year`로 변환하려면 `toYear()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import java.time.Year

val year: Year = "2024".toYear()
```

`String` 값은 반드시 `yyyy` 형식이어야 합니다. 그렇지 않으면 `DateTimeParseException`이 발생합니다.

예외를 던지지 대신 `null`을 반환하려면
[`toYearOrNull()`](#16-stringtoyearornull-year) 확장 함수를 사용하십시오.

### 1.6 String.toYearOrNull(): Year?

`String`을 `Year`로 변환하면서
예외가 발생한 경우 `null`을 반환하려면 `toYearOrNull()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearOrNull
import java.time.Year

val year: Year? = "24".toYearOrNull() // null
```

`String` 값은 반드시 `yyyy` 형식이어야 합니다. 그렇지 않으면 `null`을 반환합니다.

`null`을 반환하는 대신 형식을 지정하려면
[`toYear(String)`](#17-stringtoyearstring-year) 확장 함수를 사용하십시오.

### 1.7 String.toYear(String): Year

`String`을 지정한 패턴을 사용하여 `Year`로 변환하려면 `toYear(String)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import java.time.Year

val year: Year = "24".toYear("yy") // 2024
```

`String` 값이 지정한 형식이 아니라면 `DateTimeParseException`이 발생합니다.

예외를 던지지 대신 `null`을 반환하려면
[`toYearOrNull(String)`](#18-stringtoyearornullstring-year) 확장 함수를 사용하십시오.

### 1.8 String.toYearOrNull(String): Year?

`String`을 지정한 패턴을 사용하여 `Year`로 변환하면서
예외가 발생한 경우 `null`을 반환하려면 `toYearOrNull(String)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearOrNull
import java.time.Year

val year: Year? = "24".toYearOrNull("yy") // 2024
```

`String` 값이 지정한 형식이 아니라면 `null`을 반환합니다.

형식을 지정할 때 `String` 대신 `DateTimeFormatter`를 사용하려면
[`toYear(DateTimeFormatter)`](#19-stringtoyeardatetimeformatter-year) 확장 함수를 사용하십시오.

### 1.9 String.toYear(DateTimeFormatter): Year

`String`을 `DateTimeFormatter`를 사용하여 `Year`로 변환하려면 `toYear(DateTimeFormatter)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import java.time.Year
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yy")
val year: Year = "24".toYear(formatter) // 2024
```

`String` 값이 지정한 형식과 일치하지 않는 경우 `DateTimeParseException`이 발생합니다.

예외를 던지지 대신 `null`을 반환하려면
[`toYearOrNull(DateTimeFormatter)`](#110-stringtoyearornulldatetimeformatter-year) 확장 함수를 사용하십시오.

### 1.10 String.toYearOrNull(DateTimeFormatter): Year?

`String`을 `DateTimeFormatter`를 사용하여 `Year`로 변환하면서
예외가 발생한 경우 `null`을 반환하려면 `toYearOrNull(DateTimeFormatter)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearOrNull
import java.time.Year
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yy")
val year: Year? = "24".toYearOrNull(formatter) // 2024
```

## 2 Year to TemporalAmount

`Year` 인스턴스는 연도 정보만 가지고 있습니다. 따라서 연도는 `Period`로 변환할 수 있습니다.

지원하는 확장 프로퍼티는 다음과 같습니다:

- [`Year.years: Period`](#21-yearyears-period)

### 2.1 Year.years: Period

`Year` 인스턴스에서 연도 값을 가져오려면 `years` 확장 프로퍼티를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import io.github.harryjhin.java.time.extension.years
import java.time.Period
import java.time.Year

val year: Year = 2024.toYear()
val period: Period = year.years // P2024Y
```

## 3 연산

`Year` 인스턴스에서 지원하는 연산은 다음과 같습니다:

- [`Year.plus(TemporalAmount): Year`](#31-yearplustemporalamount-year)
- [`Year.minus(TemporalAmount): Year`](#32-yearminustemporalamount-year)

### 3.1 Year.plus(TemporalAmount): Year

`Year` 인스턴스에 `TemporalAmount`를 더하려면 `plus` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import io.github.harryjhin.java.time.extension.years
import java.time.Year

var year: Year = 2024.toYear()
year += 1.years // 2025
```

### 3.2 Year.minus(TemporalAmount): Year

`Year` 인스턴스에서 `TemporalAmount`를 빼려면 `minus` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import io.github.harryjhin.java.time.extension.years
import java.time.Year

var year: Year = 2024.toYear()
year -= 1.years // 2023
```

## 4 중위 함수

`Year` 인스턴스에서 지원하는 중위 함수는 다음과 같습니다:

- [`Year.at(Month): YearMonth`](#41-yearatmonth-yearmonth)
- [`Year.at(MonthDay): LocalDate`](#42-yearatmonthday-localdate)
- [`Year.at(Int): LocalDate`](#43-yearatint-localdate)

### 4.1 Year.at(Month): YearMonth

`Year`와 `Month`를 결합하여 `YearMonth` 인스턴스를 생성하려면 `at` 중위 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toMonth
import io.github.harryjhin.java.time.extension.toYear
import java.time.Month
import java.time.Year
import java.time.YearMonth

val year: Year = 2024.toYear()
val month: Month = 1.toMonth()

val yearMonth: YearMonth = year at month // 2024-01
```

### 4.2 Year.at(MonthDay): LocalDate

`Year`와 `MonthDay`를 결합하여 `LocalDate` 인스턴스를 생성하려면 `at` 중위 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toYear
import java.time.MonthDay
import java.time.Year
import java.time.LocalDate

val year: Year = 2024.toYear()
val monthDay: MonthDay = MonthDay.of(1, 1)

val date: LocalDate = year at monthDay // 2024-01-01
```

### 4.3 Year.at(Int): LocalDate

`Year`와 `Int`(dayOfYear)를 결합하여 `LocalDate` 인스턴스를 생성하려면 `at` 중위 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toYear
import java.time.Year
import java.time.LocalDate

val year: Year = 2024.toYear()
val date: LocalDate = year at 32 // 2024-02-01
```

### 4.4 Year.between(Year): Period

두 `Year` 인스턴스 사이의 연도 차이를 계산하려면 `between` 중위 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.between
import io.github.harryjhin.java.time.extension.toYear
import java.time.Year
import java.time.Period

val startYear: Year = 2024.toYear()
val endYear: Year = 2025.toYear()

val period: Period = startYear between endYear // P1Y
```

## 5 Year to String

`Year` 인스턴스를 `String`으로 변환하려면 다음 확장 함수를 사용하십시오:

- [`Year.toString(String): String`](#51-yeartostringstring-string)
- [`Year.toString(DateTimeFormatter): String`](#52-yeartostringdatetimeformatter-string)

### 5.1 Year.toString(String): String

`Year` 인스턴스를 지정한 패턴을 사용하여 `String`으로 변환하려면 `toString(String)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toString
import io.github.harryjhin.java.time.extension.toYear
import java.time.Year

val year: Year = 2024.toYear()
val result: String = year.toString("yy") // 24
```

### 5.2 Year.toString(DateTimeFormatter): String

`Year` 인스턴스를 `DateTimeFormatter`를 사용하여 `String`으로 변환하려면 `toString(DateTimeFormatter)` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toString
import io.github.harryjhin.java.time.extension.toYear
import java.time.Year
import java.time.format.DateTimeFormatter

val year: Year = 2024.toYear()
val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yy")
val result: String = year.toString(formatter) // 24
```
