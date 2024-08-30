[java.time.OffsetDateTime]은 날짜, 시간, 시간대 정보를 포함하는 불변 클래스입니다.

## 1 instance 생성

`OffsetDateTime` 인스턴스를 생성하는 방법은 다음과 같습니다:

- [1.1 String.toOffsetDateTime(): OffsetDateTime](#11-stringtooffsetdatetime-offsetdatetime)
- [1.2 String.toOffsetDateTimeOrNull(): OffsetDateTime?](#12-stringtooffsetdatetimeornull-offsetdatetime)
- [1.3 String.toOffsetDateTime(String): OffsetDateTime](#13-stringtooffsetdatetimestring-offsetdatetime)
- [1.4 String.toOffsetDateTimeOrNull(String): OffsetDateTime?](#14-stringtooffsetdatetimeornullstring-offsetdatetime)
- [1.5 String.toOffsetDateTime(DateTimeFormatter): OffsetDateTime](#15-stringtooffsetdatetimedatetimeformatter-offsetdatetime)
- [1.6 String.toOffsetDateTimeOrNull(DateTimeFormatter): OffsetDateTime?](#16-stringtooffsetdatetimeornulldatetimeformatter-offsetdatetime)

### 1.1 String.toOffsetDateTime(): OffsetDateTime

주어진 `String`을 `OffsetDateTime`로 파싱합니다.
`String`은 라이브러리 [기본 구성][1]의 패턴을 따라야 합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toOffsetDateTime
import java.time.OffsetDateTime

val offsetDateTime: OffsetDateTime = "2024-01-01T00:00:00+09:00".toOffsetDateTime()
```

`String` 값이 지정한 형식이 아니라면 `DateTimeParseException`이 발생합니다.

### 1.2 String.toOffsetDateTimeOrNull(): OffsetDateTime?

주어진 `String`을 `OffsetDateTime`로 파싱하고 예외가 발생하면 `null`을 반환합니다.
`String`은 라이브러리 [기본 구성][1]의 패턴을 따라야 합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toOffsetDateTimeOrNull
import java.time.OffsetDateTime

val offsetDateTime: OffsetDateTime? = "2024-01-01T00:00:00+09:00".toOffsetDateTimeOrNull()
```

`String` 값이 지정한 형식이 아니라면 `null`을 반환합니다.

```kotlin
val offsetDateTime: OffsetDateTime? = "2024-01-01".toOffsetDateTimeOrNull() // null
```

### 1.3 String.toOffsetDateTime(String): OffsetDateTime

주어진 `String`을 지정한 패턴을 사용하여 `OffsetDateTime`로 파싱합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toOffsetDateTime
import java.time.OffsetDateTime

val offsetDateTime: OffsetDateTime = "24-01-01T00:00:00+09:00".toOffsetDateTime("yy-MM-dd'T'HH:mm:ssXXX")
```

패턴이 올바른 형식이 아니라면 `IllegalArgumentException`이 발생합니다.

```kotlin
val offsetDateTime: OffsetDateTime = "2024-01-01".toOffsetDateTime("ABC") // throw IllegalArgumentException
```

`String` 값이 지정한 형식이 아니라면 `DateTimeParseException`이 발생합니다.

```kotlin
val offsetDateTime: OffsetDateTime = "24-01-01".toOffsetDateTime("yy-MM-dd'T'HH:mm:ssXXX") // throw DateTimeParseException
```

### 1.4 String.toOffsetDateTimeOrNull(String): OffsetDateTime?

주어진 `String`을 지정한 패턴을 사용하여 `OffsetDateTime`로 파싱하고 예외가 발생하면 `null`을 반환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toOffsetDateTimeOrNull
import java.time.OffsetDateTime

val offsetDateTime: OffsetDateTime? = "24-01-01T00:00:00+09:00".toOffsetDateTimeOrNull("yy-MM-dd'T'HH:mm:ssXXX")
```

패턴이 올바른 형식이 아니라면 `null`을 반환합니다.

```kotlin
val offsetDateTime: OffsetDateTime? = "2024-01-01".toOffsetDateTimeOrNull("ABC") // null
```

`String` 값이 지정한 형식이 아니라면 `null`을 반환합니다.

```kotlin
val offsetDateTime: OffsetDateTime? = "24-01-01".toOffsetDateTimeOrNull("yy-MM-dd'T'HH:mm:ssXXX") // null
```

### 1.5 String.toOffsetDateTime(DateTimeFormatter): OffsetDateTime

주어진 `String`을 `DateTimeFormatter`를 사용하여 `OffsetDateTime`로 파싱합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toDateTimeFormatter
import io.github.harryjhin.java.time.extension.toOffsetDateTime
import java.time.OffsetDateTime
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = "yy-MM-dd'T'HH:mm:ssXXX".toDateTimeFormatter()

val offsetDateTime: OffsetDateTime = "24-01-01T00:00:00+09:00".toOffsetDateTime(formatter)
```

`String` 값이 지정한 형식이 아니라면 `DateTimeParseException`이 발생합니다.

```kotlin
val offsetDateTime: OffsetDateTime = "2024-01-01".toOffsetDateTime(formatter) // throw DateTimeParseException
```

### 1.6 String.toOffsetDateTimeOrNull(DateTimeFormatter): OffsetDateTime?

주어진 `String`을 `DateTimeFormatter`를 사용하여 `OffsetDateTime`로 파싱하고 예외가 발생하면 `null`을 반환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toDateTimeFormatter
import io.github.harryjhin.java.time.extension.toOffsetDateTimeOrNull
import java.time.OffsetDateTime
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = "yy-MM-dd'T'HH:mm:ssXXX".toDateTimeFormatter()

val offsetDateTime: OffsetDateTime? = "24-01-01T00:00:00+09:00".toOffsetDateTimeOrNull(formatter)
```

`String` 값이 지정한 형식이 아니라면 `null`을 반환합니다.

```kotlin
val offsetDateTime: OffsetDateTime? = "2024-01-01".toOffsetDateTimeOrNull(formatter) // null
```

## 2 OffsetDateTime to TemporalAmount

`OffsetDateTime` 인스턴스에서 `TemporalAmount`로 가져오는 방법은 다음과 같습니다:

- [2.1 OffsetDateTime.years: Period](#21-offsetdatetimeyears-period)
- [2.2 OffsetDateTime.months: Period](#22-offsetdatetimemonths-period)
- [2.3 OffsetDateTime.days: Period](#23-offsetdatetimedays-period)
- [2.4 OffsetDateTime.hours: Duration](#24-offsetdatetimehours-duration)
- [2.5 OffsetDateTime.minutes: Duration](#25-offsetdatetimeminutes-duration)
- [2.6 OffsetDateTime.seconds: Duration](#26-offsetdatetimeseconds-duration)
- [2.7 OffsetDateTime.milliseconds: Duration](#27-offsetdatetimemilliseconds-duration)
- [2.8 OffsetDateTime.microseconds: Duration](#28-offsetdatetimemicroseconds-duration)
- [2.9 OffsetDateTime.nanoseconds: Duration](#29-offsetdatetimenanoseconds-duration)

### 2.1 OffsetDateTime.years: Period

`OffsetDateTime` 인스턴스에서 연(`year`)을 `Period`로 가져옵니다.

```kotlin
import io.github.harryjhin.java.time.extension.years
import java.time.OffsetDateTime
import java.time.Period

val offsetDateTime: OffsetDateTime = "2024-01-01T00:00+09:00".toOffsetDateTime()
val period: Period = offsetDateTime.years // P2024Y
```

### 2.2 OffsetDateTime.months: Period

`OffsetDateTime` 인스턴스에서 월(`month`)을 `Period`로 가져옵니다.

```kotlin
import io.github.harryjhin.java.time.extension.months
import java.time.OffsetDateTime
import java.time.Period

val offsetDateTime: OffsetDateTime = "2024-01-01T00:00+09:00".toOffsetDateTime()
val period: Period = offsetDateTime.months // P1M
```

### 2.3 OffsetDateTime.days: Period

`OffsetDateTime` 인스턴스에서 일(`day`)을 `Period`로 가져옵니다.

```kotlin
import io.github.harryjhin.java.time.extension.days
import java.time.OffsetDateTime
import java.time.Period

val offsetDateTime: OffsetDateTime = "2024-01-01T00:00+09:00".toOffsetDateTime()
val period: Period = offsetDateTime.days // P1D
```

### 2.4 OffsetDateTime.hours: Duration

`OffsetDateTime` 인스턴스에서 시간(`hour`)을 `Duration`으로 가져옵니다.

```kotlin
import io.github.harryjhin.java.time.extension.hours
import java.time.OffsetDateTime
import java.time.Duration

val offsetDateTime: OffsetDateTime = "2024-01-01T12:34+09:00".toOffsetDateTime()
val duration: Duration = offsetDateTime.hours // PT12H
```

### 2.5 OffsetDateTime.minutes: Duration

`OffsetDateTime` 인스턴스에서 분(`minute`)을 `Duration`으로 가져옵니다.

```kotlin
import io.github.harryjhin.java.time.extension.minutes
import java.time.OffsetDateTime
import java.time.Duration

val offsetDateTime: OffsetDateTime = "2024-01-01T12:34+09:00".toOffsetDateTime()
val duration: Duration = offsetDateTime.minutes // PT34M
```

### 2.6 OffsetDateTime.seconds: Duration

`OffsetDateTime` 인스턴스에서 초(`second`)을 `Duration`으로 가져옵니다.

```kotlin
import io.github.harryjhin.java.time.extension.seconds
import java.time.OffsetDateTime
import java.time.Duration

val offsetDateTime: OffsetDateTime = "2024-01-01T12:34:56+09:00".toOffsetDateTime()
val duration: Duration = offsetDateTime.seconds // PT56S
```

### 2.7 OffsetDateTime.milliseconds: Duration

`OffsetDateTime` 인스턴스에서 나노초(`nano`)을 밀리초(`milli`)까지 절삭하여 `Duration`으로 가져옵니다.

```kotlin
import io.github.harryjhin.java.time.extension.milliseconds
import java.time.OffsetDateTime
import java.time.Duration

val offsetDateTime: OffsetDateTime = "2024-01-01T12:34:56.123+09:00".toOffsetDateTime()
val duration: Duration = offsetDateTime.milliseconds // PT0.123S
```

### 2.8 OffsetDateTime.microseconds: Duration

`OffsetDateTime` 인스턴스에서 나노초(`nano`)을 마이크로초(`micro`)까지 절삭하여 `Duration`으로 가져옵니다.

```kotlin
import io.github.harryjhin.java.time.extension.microseconds
import java.time.OffsetDateTime
import java.time.Duration

val offsetDateTime: OffsetDateTime = "2024-01-01T12:34:56.123456+09:00".toOffsetDateTime("yyyy-MM-dd'T'HH:mm:ss.SSSSSSXXX")
val duration: Duration = offsetDateTime.microseconds // PT0.123456S
```

### 2.9 OffsetDateTime.nanoseconds: Duration

`OffsetDateTime` 인스턴스에서 나노초(`nano`)을 `Duration`으로 가져옵니다.

```kotlin
import io.github.harryjhin.java.time.extension.nanoseconds
import java.time.OffsetDateTime
import java.time.Duration

val offsetDateTime: OffsetDateTime = "2024-01-01T12:34:56.123456789+09:00".toOffsetDateTime("yyyy-MM-dd'T'HH:mm:ss.SSSSSSSSSXXX")
val duration: Duration = offsetDateTime.nanoseconds // PT0.123456789S
```

## 3 연산

`OffsetDateTime` 인스턴스에서 지원하는 연산은 다음과 같습니다:

- [3.1 OffsetDateTime.plus(TemporalAmount): OffsetDateTime](#31-offsetdatetimeplustemporalamount-offsetdatetime)
- [3.2 OffsetDateTime.minus(TemporalAmount): OffsetDateTime](#32-offsetdatetimeminustemporalamount-offsetdatetime)

### 3.1 OffsetDateTime.plus(TemporalAmount): OffsetDateTime

`OffsetDateTime` 인스턴스에 `TemporalAmount`를 더합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toOffsetDateTime
import io.github.harryjhin.java.time.extension.years
import java.time.OffsetDateTime

var offsetDateTime: OffsetDateTime = "2024-01-01T00:00+09:00".toOffsetDateTime()
offsetDateTime += 1.years // 2025-01-01T00:00+09:00
```

### 3.2 OffsetDateTime.minus(TemporalAmount): OffsetDateTime

`OffsetDateTime` 인스턴스에서 `TemporalAmount`를 뺍니다.

```kotlin
import io.github.harryjhin.java.time.extension.toOffsetDateTime
import io.github.harryjhin.java.time.extension.years
import java.time.OffsetDateTime

var offsetDateTime: OffsetDateTime = "2024-01-01T00:00+09:00".toOffsetDateTime()
offsetDateTime -= 1.years // 2023-01-01T00:00+09:00
```

## 4 중위 함수

`OffsetDateTime` 인스턴스에서 지원하는 중위 함수는 다음과 같습니다:

- [4.1 OffsetDateTime.between(OffsetDateTime): Duration](#41-offsetdatetimebetweenoffsetdatetime-duration)

### 4.1 OffsetDateTime.between(OffsetDateTime): Duration

두 `OffsetDateTime` 인스턴스 사이의 시간 간격을 계산하여 `Duration`으로 반환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.between
import java.time.OffsetDateTime
import java.time.Duration

val start: OffsetDateTime = "2024-01-01T00:00+09:00".toOffsetDateTime()
val end: OffsetDateTime = "2024-01-02T00:00+09:00".toOffsetDateTime()
val duration: Duration = start between end // PT24H
```

## 5 toString

`OffsetDateTime` 인스턴스를 `String`으로 변환하는 방법은 다음과 같습니다:

### 5.1 OffsetDateTime.toString(String): String

`OffsetDateTime` 인스턴스를 지정한 패턴을 사용하여 `String`으로 변환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toString
import java.time.OffsetDateTime

val offsetDateTime: OffsetDateTime = "2024-01-01T00:00:00+09:00".toOffsetDateTime()
val string: String = offsetDateTime.toString("yy-MM-dd'T'HH:mm:ssXXX") // 24-01-01T00:00:00+09:00
```

### 5.2 OffsetDateTime.toString(DateTimeFormatter): String

`OffsetDateTime` 인스턴스를 `DateTimeFormatter`를 사용하여 `String`으로 변환합니다.

```kotlin
import io.github.harryjhin.java.time.extension.toString
import io.github.harryjhin.java.time.extension.toDateTimeFormatter
import java.time.OffsetDateTime
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = "yy-MM-dd'T'HH:mm:ssXXX".toDateTimeFormatter()
val offsetDateTime: OffsetDateTime = "2024-01-01T00:00:00+09:00".toOffsetDateTime()
val string: String = offsetDateTime.toString(formatter) // 24-01-01T00:00:00+09:00
```

[1]: https://github.com/HarryJhin/java-time-extensions/wiki/Configuration#patternoffset-date-time
