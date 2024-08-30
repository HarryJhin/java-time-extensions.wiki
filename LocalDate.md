`java.time.LocalDate` 클래스는 연도(Year), 월(Month), 일(Day)을 표현하는 불변 클래스입니다.

## 1. instance 생성

`LocalDate` 인스턴스를 생성하는 여러 가지 방법이 있습니다:

- [`String.toLocalDate(): LocalDate`](#11-stringtolocaldate-localdate)
- [`String.toLocalDateOrNull(): LocalDate?`](#12-stringtolocaldateornull-localdate)
- [`String.toLocalDate(String): LocalDate`](#13-stringtolocaldatestring-localdate)
- [`String.toLocalDateOrNull(String): LocalDate?`](#14-stringtolocaldateornullstring-localdate)
- [`String.toLocalDate(DateTimeFormatter): LocalDate`](#15-stringtolocaldatedatetimeformatter-localdate)
- [`String.toLocalDateOrNull(DateTimeFormatter): LocalDate?`](#16-stringtolocaldateornulldatetimeformatter-localdate)

### 1.1 String.toLocalDate(): LocalDate

주어진 `String`을 `LocalDate`로 파싱합니다.
`String`은 라이브러리 [기본 구성][1]의 패턴을 따라야 합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import java.time.LocalDate

val date: LocalDate = "2024-01-01".toLocalDate()
```

`String` 값이 지정한 형식이 아니라면 `DateTimeParseException`이 발생합니다.

```kotlin
val date: LocalDate = "20240101".toLocalDate() // throw DateTimeParseException
```

### 1.2 String.toLocalDateOrNull(): LocalDate?

주어진 `String`을 `LocalDate`로 파싱하고 예외가 발생하면 `null`을 반환합니다.
`String`은 라이브러리 [기본 구성][1]의 패턴을 따라야 합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDateOrNull
import java.time.LocalDate

val date: LocalDate? = "2024-01-01".toLocalDateOrNull()
```

`String` 값이 지정한 형식이 아니라면 `null`을 반환합니다.

```kotlin
val date: LocalDate? = "20240101".toLocalDateOrNull() // null
```

### 1.3 String.toLocalDate(String): LocalDate

주어진 `String`을 지정한 패턴을 사용하여 `LocalDate`로 파싱합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import java.time.LocalDate

val date: LocalDate = "20240101".toLocalDate("yyyyMMdd")
```

패턴이 올바른 형식이 아니라면 `IllegalArgumentException`이 발생합니다.

```kotlin
val date: LocalDate = "20240101".toLocalDate("ABC") // throw IllegalArgumentException
```

`String` 값이 지정한 형식이 아니라면 `DateTimeParseException`이 발생합니다.

```kotlin
val date: LocalDate = "2024-01-01".toLocalDate("yyyyMMdd") // throw DateTimeParseException
```

### 1.4 String.toLocalDateOrNull(String): LocalDate?

주어진 `String`을 지정한 패턴을 사용하여 `LocalDate`로 파싱하고 예외가 발생하면 `null`을 반환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDateOrNull
import java.time.LocalDate

val date: LocalDate? = "20240101".toLocalDateOrNull("yyyyMMdd")
```

패턴이 올바른 형식이 아니라면 `null`을 반환합니다.

```kotlin
val date: LocalDate? = "20240101".toLocalDateOrNull("ABC") // null
```

`String` 값이 지정한 형식이 아니라면 `null`을 반환합니다.

```kotlin
val date: LocalDate? = "2024-01-01".toLocalDateOrNull("yyyyMMdd") // null
```

### 1.5 String.toLocalDate(DateTimeFormatter): LocalDate

주어진 `String`을 `DateTimeFormatter`를 사용하여 `LocalDate`로 파싱합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toDateTimeFormatter
import io.github.harryjhin.java.time.extension.toLocalDate
import java.time.LocalDate
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = "yyyyMMdd".toDateTimeFormatter()
val date: LocalDate = "20240101".toLocalDate(formatter)
```

`String` 값이 지정한 형식이 아니라면 `DateTimeParseException`이 발생합니다.

```kotlin
val date: LocalDate = "2024-01-01".toLocalDate(formatter) // throw DateTimeParseException
```

### 1.6 String.toLocalDateOrNull(DateTimeFormatter): LocalDate?

주어진 `String`을 `DateTimeFormatter`를 사용하여 `LocalDate`로 파싱하고 예외가 발생하면 `null`을 반환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toDateTimeFormatter
import io.github.harryjhin.java.time.extension.toLocalDateOrNull
import java.time.LocalDate
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = "yyyyMMdd".toDateTimeFormatter()
val date: LocalDate? = "20240101".toLocalDateOrNull(formatter)
```

`String` 값이 지정한 형식이 아니라면 `null`을 반환합니다.

```kotlin
val date: LocalDate? = "2024-01-01".toLocalDateOrNull(formatter) // null
```

## 2 LocalDate to TemporalAmount

`LocalDate` 인스턴스는 연도, 월, 일 정보를 가지고 있으므로, `Period` 인스턴스를 만들 수 있습니다.

지원하는 확장 프로퍼티는 다음과 같습니다:

- [`LocalDate.years: Period`](#21-localdateyears-period)
- [`LocalDate.months: Period`](#22-localdatemonths-period)
- [`LocalDate.days: Period`](#23-localdatedays-period)

### 2.1 LocalDate.years: Period

`LocalDate` 인스턴스에서 연(`year`)을 `Period`로 가져옵니다.

```kotlin
import io.github.harryjhin.java.time.extension.years
import java.time.LocalDate
import java.time.Period

val date: LocalDate = "2024-01-01".toLocalDate()
val period: Period = date.years // P2024Y
```

### 2.2 LocalDate.months: Period

`LocalDate` 인스턴스에서 월(`month`)을 `Period`로 가져옵니다.

```kotlin
import io.github.harryjhin.java.time.extension.months
import java.time.LocalDate
import java.time.Period

val date: LocalDate = "2024-01-01".toLocalDate()
val period: Period = date.months // P1M
```

### 2.3 LocalDate.days: Period

`LocalDate` 인스턴스에서 일(`day`)을 `Period`로 가져옵니다.

```kotlin
import io.github.harryjhin.java.time.extension.days
import java.time.LocalDate
import java.time.Period

val date: LocalDate = "2024-01-01".toLocalDate()
val period: Period = date.days // P1D
```

## 3 연산

`LocalDate` 인스턴스에서 지원하는 연산자는 다음과 같습니다.

- [`LocalDate.plus(TemporalAmount): LocalDate`](#31-localdateplustemporalamount-localdate)
- [`LocalDate.minus(TemporalAmount): LocalDate`](#32-localdateminustemporalamount-localdate)

### 3.1 LocalDate.plus(TemporalAmount): LocalDate

`LocalDate` 인스턴스에 `Period`를 더하려면 `plus`(`+`) 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDateTime
import io.github.harryjhin.java.time.extension.days
import java.time.LocalDate

var date: LocalDate = "2024-01-01".toLocalDate()
date += 1.days // 2024-01-02
```

### 3.2 LocalDate.minus(TemporalAmount): LocalDate

`LocalDate` 인스턴스에서 `Period`를 빼려면 `minus`(`-`) 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDateTime
import io.github.harryjhin.java.time.extension.months
import java.time.LocalDate

var date: LocalDate = "2024-01-01".toLocalDate()
date -= 1.months // 2023-12-01
```

## 4 Top Down

`LocalDate` 인스턴스를 다른 `java.time.*` 패키지의 하위 개념 인스턴스로 변환하는 확장 함수는 다음과 같습니다:

- [`LocalDate.toYear(): Year`](#41-localdatetoyear-year)
- [`LocalDate.toMonth(): Month`](#42-localdatetomonth-month)
- [`LocalDate.toYearMonth(): YearMonth`](#43-localdatetoyearmonth-yearmonth)
- [`LocalDate.toMonthDay(): MonthDay`](#44-localdatetomonthday-monthday)

### 4.1 LocalDate.toYear(): Year

`LocalDate` 인스턴스에서 연(`year`)을 `Year` 인스턴스로 변환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.toYear
import java.time.LocalDate
import java.time.Year

val date: LocalDate = "2024-01-01".toLocalDate()
val year: Year = date.toYear() // 2024
```

### 4.2 LocalDate.toMonth(): Month

`LocalDate` 인스턴스에서 월(`month`)을 `Month` 인스턴스로 변환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.toMonth
import java.time.LocalDate
import java.time.Month

val date: LocalDate = "2024-01-01".toLocalDate()
val month: Month = date.toMonth() // JANUARY
```

### 4.3 LocalDate.toYearMonth(): YearMonth

`LocalDate` 인스턴스에서 연(`year`)과 월(`month`)을 `YearMonth` 인스턴스로 변환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.toYearMonth
import java.time.LocalDate
import java.time.YearMonth

val date: LocalDate = "2024-01-01".toLocalDate()
val yearMonth: YearMonth = date.toYearMonth() // 2024-01
```

### 4.4 LocalDate.toMonthDay(): MonthDay

`LocalDate` 인스턴스에서 월(`month`)과 일(`day`)을 `MonthDay` 인스턴스로 변환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.toMonthDay
import java.time.LocalDate
import java.time.MonthDay

val date: LocalDate = "2024-01-01".toLocalDate()
val monthDay: MonthDay = date.toMonthDay() // --01-01
```

### 4.5 LocalDate.toDayOfWeek(): DayOfWeek

`LocalDate` 인스턴스에서 요일(`dayOfWeek`)을 `DayOfWeek` 인스턴스로 변환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.toDayOfWeek
import java.time.LocalDate
import java.time.DayOfWeek

val date: LocalDate = "2024-01-01".toLocalDate()
val dayOfWeek: DayOfWeek = date.toDayOfWeek() // TUESDAY
```

## 5 중위 함수

`LocalDate` 인스턴스에서 지원하는 중위 함수는 다음과 같습니다:

- [`LocalDate.at(LocalTime): LocalDateTime`](#51-localdateatlocaltime-localdatetime)
- [`LocalDate.between(LocalDate): Period`](#52-localdatebetweenlocaldate-period)

### 5.1 LocalDate.at(LocalTime): LocalDateTime

`LocalDate` 인스턴스와 `LocalTime` 인스턴스를 결합하여 `LocalDateTime` 인스턴스를 생성합니다.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.toLocalTime
import java.time.LocalDate
import java.time.LocalDateTime
import java.time.LocalTime

val date: LocalDate = "2024-01-01".toLocalDate()
val time: LocalTime = "12:00".toLocalTime()

val dateTime: LocalDateTime = date at time // 2024-01-01T12:00
```

### 5.2 LocalDate.between(LocalDate): Period

두 `LocalDate` 인스턴스의 날짜 차이를 계산합니다.

```kotlin
import io.github.harryjhin.java.time.extension.between
import io.github.harryjhin.java.time.extension.toLocalDate
import java.time.LocalDate
import java.time.Period

val start: LocalDate = "2024-01-01".toLocalDate()
val end: LocalDate = "2024-01-10".toLocalDate()

val period: Period = start between end // P9D
```

## 6 toString

`LocalDate` 인스턴스를 `String`으로 변환하는 확장 함수는 다음과 같습니다:

- [`LocalDate.toString(String): String`](#61-localdatetostringstring-string)
- [`LocalDate.toString(DateTimeFormatter): String`](#62-localdatetostringdatetimeformatter-string)

### 6.1 LocalDate.toString(String): String

`LocalDate` 인스턴스를 지정한 패턴을 사용하여 `String`으로 변환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.toString
import java.time.LocalDate

val date: LocalDate = "2024-01-01".toLocalDate()
val string: String = date.toString("yyyyMMdd") // 20240101
```

### 6.2 LocalDate.toString(DateTimeFormatter): String

`LocalDate` 인스턴스를 `DateTimeFormatter`를 사용하여 `String`으로 변환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.toString
import java.time.LocalDate
import java.time.format.DateTimeFormatter

val date: LocalDate = "2024-01-01".toLocalDate()
val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("yyyyMMdd")

val string: String = date.toString(formatter) // 20240101
```

[1]: https://github.com/HarryJhin/java-time-extensions/wiki/Configuration#patternlocal-date
