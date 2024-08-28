`java.time.LocalDate` 클래스는 연도(Year), 월(Month), 일(Day)을 표현하는 불변 클래스입니다.

이 페이지에서는 `java-time-extensions` 라이브러리에서 어떻게 확장 프로퍼티, 확장 함수, 중위 함수를 사용할 수 있는지 설명합니다.

## 1. instance 생성

`LocalDate` 인스턴스를 생성하는 방법은 다음과 같습니다:

- [`String.toLocalDate()`](#11-stringtolocaldate)
- [`String.toLocalDateOrNull()`](#12-stringtolocaldateornull)
- [`String.toLocalDate(String)`](#13-stringtolocaldatestring)
- [`String.toLocalDateOrNull(String)`](#14-stringtolocaldateornullstring)
- [`String.toLocalDate(DateTimeFormatter)`](#15-stringtolocaldatedatetimeformatter)
- [`String.toLocalDateOrNull(DateTimeFormatter)`](#16-stringtolocaldateornulldatetimeformatter)

### 1.1 String.toLocalDate()

`String`을 `LocalDate`로 변환하려면 `toLocalDate()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import java.time.LocalDate

val date: LocalDate = "2024-01-01".toLocalDate()
```

`String` 값은 반드시 `yyyy-MM-dd` 형식이어야 합니다. 그렇지 않으면 `DateTimeParseException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면 [`toLocalDateOrNull()`](#12-stringtolocaldateornull) 확장 함수를 사용하십시오.

### 1.2 String.toLocalDateOrNull()

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDateOrNull
import java.time.LocalDate

val date: LocalDate? = "20240101".toLocalDateOrNull() // null
```

`String` 값이 `yyyy-MM-dd` 형식이 아니라면 `null`을 반환합니다.

`null`을 반환하는 대신 형식을 지정하려면 [`toLocalDate(String)`](#13-stringtolocaldatestring) 확장 함수를 사용하십시오.

### 1.3 String.toLocalDate(String)

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import java.time.LocalDate

val date: LocalDate = "20240101".toLocalDate("yyyyMMdd")
```

`String` 값이 지정한 형식이 아니라면 `DateTimeParseException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면 [`toLocalDateOrNull(String)`](#14-stringtolocaldateornullstring) 확장 함수를 사용하십시오.

### 1.4 String.toLocalDateOrNull(String)

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDateOrNull
import java.time.LocalDate

val date: LocalDate? = "2024-01-01".toLocalDateOrNull("yyyyMMdd") // null
```

`String` 값이 지정한 형식이 아니라면 `null`을 반환합니다.

형식을 지정할 때 `String` 대신 `DateTimeFormatter`를 사용하려면 [
`toLocalDate(DateTimeFormatter)`](#15-stringtolocaldatedatetimeformatter) 확장 함수를 사용하십시오.

### 1.5 String.toLocalDate(DateTimeFormatter)

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import java.time.LocalDate
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yyyyMMdd")
val date: LocalDate = "20240101".toLocalDate(formatter)
```

`String` 값이 지정한 형식이 아니라면 `DateTimeParseException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면 [`toLocalDateOrNull(DateTimeFormatter)`](#16-stringtolocaldateornulldatetimeformatter) 확장 함수를
사용하십시오.

### 1.6 String.toLocalDateOrNull(DateTimeFormatter)

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDateOrNull
import java.time.LocalDate
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yyyyMMdd")
val date: LocalDate? = "2024-01-01".toLocalDateOrNull(formatter) // null
```

`String` 값이 지정한 형식이 아니라면 `null`을 반환합니다.

## 2. LocalDate to TemporalAmount

`LocalDate` 인스턴스는 연도, 월, 일 정보를 가지고 있습니다. 따라서 날짜는 `Period`로 변환할 수 있습니다.

지원하는 확장 프로퍼티는 다음과 같습니다:

- [`LocalDate.years`](#21-localdateyears)
- [`LocalDate.months`](#22-localdatemonths)
- [`LocalDate.days`](#23-localdatedays)

### 2.1 LocalDate.years

`LocalDate` 인스턴스에서 연도 값을 가져오려면 `years` 확장 프로퍼티를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.years
import java.time.LocalDate
import java.time.Period

val date: LocalDate = "2024-01-01".toLocalDate()
val period: Period = date.years // P2024Y
```

### 2.2 LocalDate.months

`LocalDate` 인스턴스에서 월 값을 가져오려면 `months` 확장 프로퍼티를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.months
import java.time.LocalDate
import java.time.Period

val date: LocalDate = "2024-01-01".toLocalDate()
val period: Period = date.months // P1M
```

### 2.3 LocalDate.days

`LocalDate` 인스턴스에서 일 값을 가져오려면 `days` 확장 프로퍼티를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.days
import java.time.LocalDate
import java.time.Period

val date: LocalDate = "2024-01-01".toLocalDate()
val period: Period = date.days // P1D
```

## 3. 연산

`LocalDate` 인스턴스에서 지원하는 연산자는 다음과 같습니다.

- [`LocalDate.plus(TemporalAmount)`](#31-localdateplustemporalamount)
- [`LocalDate.minus(TemporalAmount)`](#32-localdateminustemporalamount)

### 3.1 LocalDate.plus(TemporalAmount)

`LocalDate` 인스턴스에 `Period`를 더하려면 `plus`(`+`) 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDateTime
import io.github.harryjhin.java.time.extension.days
import java.time.LocalDate

var date: LocalDate = "2024-01-01".toLocalDate()
date += 1.days // 2024-01-02
```

### 3.2 LocalDate.minus(TemporalAmount)

`LocalDate` 인스턴스에서 `Period`를 빼려면 `minus`(`-`) 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDateTime
import io.github.harryjhin.java.time.extension.months
import java.time.LocalDate

var date: LocalDate = "2024-01-01".toLocalDate()
date -= 1.months // 2023-12-01
```

## 4. LocalDate to java.time.*

`LocalDate` 인스턴스를 다른 `java.time.*` 클래스로 변환합니다. 지원하는 타입은 다음과 같습니다:

- [`LocalDate.toYear()`](#41-localdatetoyear)
- [`LocalDate.toMonth()`](#42-localdatetomonth)
- [`LocalDate.toYearMonth()`](#43-localdatetoyearmonth)
- [`LocalDate.toMonthDay()`](#44-localdatetomonthday)
- [`LocalDate.toDayOfWeek()`](#45-localdatetodayofweek)

### 4.1 LocalDate.toYear()

`LocalDate` 인스턴스에서 연도 값만 가져와서 `Year` 인스턴스로 변환하려면 `toYear()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYear
import java.time.LocalDate
import java.time.Year

val date: LocalDate = "2024-01-01".toLocalDate()
val year: Year = date.toYear() // 2024
```

### 4.2 LocalDate.toMonth()

`LocalDate` 인스턴스에서 월 값만 가져와서 `Month` 인스턴스로 변환하려면 `toMonth()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toMonth
import java.time.LocalDate
import java.time.Month

val date: LocalDate = "2024-01-01".toLocalDate()
val month: Month = date.toMonth() // JANUARY
```

### 4.3 LocalDate.toYearMonth()

`LocalDate` 인스턴스에서 연도와 월 값을 가져와서 `YearMonth` 인스턴스로 변환하려면 `toYearMonth()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toYearMonth
import java.time.LocalDate
import java.time.YearMonth

val date: LocalDate = "2024-01-01".toLocalDate()
val yearMonth: YearMonth = date.toYearMonth() // 2024-01
```

### 4.4 LocalDate.toMonthDay()

`LocalDate` 인스턴스에서 월과 일 값을 가져와서 `MonthDay` 인스턴스로 변환하려면 `toMonthDay()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toMonthDay
import java.time.LocalDate
import java.time.MonthDay

val date: LocalDate = "2024-01-01".toLocalDate()
val monthDay: MonthDay = date.toMonthDay() // --01-01
```

### 4.5 LocalDate.toDayOfWeek()

`LocalDate` 인스턴스에서 요일 값을 가져와서 `DayOfWeek` 인스턴스로 변환하려면 `toDayOfWeek()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toDayOfWeek
import java.time.LocalDate
import java.time.DayOfWeek

val date: LocalDate = "2024-01-01".toLocalDate()
val dayOfWeek: DayOfWeek = date.toDayOfWeek() // TUESDAY
```

## 5. 중위 함수

`LocalDate` 인스턴스에서 지원하는 중위 함수는 다음과 같습니다:

- [`LocalDate.at(LocalTime)`](#51-localdateatlocaltime)
- [`LocalDate.between(LocalDate)`](#52-localdatebetweenlocaldate)

### 5.1 LocalDate.at(LocalTime)

`LocalDate` 인스턴스와 `LocalTime` 인스턴스를 결합하여 `LocalDateTime` 인스턴스를 만들려면 `at` 중위 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import java.time.LocalDate
import java.time.LocalDateTime
import java.time.LocalTime

val date: LocalDate = "2024-01-01".toLocalDate()
val time: LocalTime = LocalTime.of(12, 0)

val dateTime: LocalDateTime = date at time // 2024-01-01T12:00
```

### 5.2 LocalDate.between(LocalDate)

두 `LocalDate` 인스턴스 사이의 차이를 `Period`로 계산하려면 `between` 중위 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.between
import java.time.LocalDate
import java.time.Period

val startDate: LocalDate = "2024-01-01".toLocalDate()
val endDate: LocalDate = "2024-01-10".toLocalDate()

val period: Period = startDate between endDate // P9D
```

## 6. LocalDate to String

`LocalDate` 인스턴스를 `String`으로 변환합니다. 지원하는 확장 함수는 다음과 같습니다:

- [`LocalDate.toString(String)`](#61-localdatetostringstring)
- [`LocalDate.toString(DateTimeFormatter)`](#62-localdatetostringdatetimeformatter)

### 6.1 LocalDate.toString(String)

`LocalDate` 인스턴스를 지정한 형식의 `String`으로 변환하려면 `toString` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toString
import java.time.LocalDate

val date: LocalDate = "2024-01-01".toLocalDate()
val str: String = date.toString("yyyyMMdd") // 20240101
```

### 6.2 LocalDate.toString(DateTimeFormatter)

`LocalDate` 인스턴스를 `DateTimeFormatter`로 변환하려면 `toString` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toString
import java.time.LocalDate
import java.time.format.DateTimeFormatter

val date: LocalDate = "2024-01-01".toLocalDate()
val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yyyyMMdd")

val str: String = date.toString(formatter) // 20240101
```
