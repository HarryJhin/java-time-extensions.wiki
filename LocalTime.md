`java.time.LocalTime` 클래스는 시간을 표현합니다.

## instance 생성

### String to LocalTime

`String`을 `LocalTime`으로 변환하려면 `toLocalTime()` 확장 함수를 사용하십시오.

#### toLocalTime()

```kotlin
import io.github.harryjhin.java.time.extension.toLocalTime
import java.time.LocalTime

val time: LocalTime = "12:34:56".toLocalTime()
println(time) // 12:34:56
```

만약 `String`이 유효한 시간이 아닌 경우 `DateTimeParseException`이 발생합니다.

예외를 던지지 않고 `null`을 반환하려면 `toLocalTimeOrNull()` 확장 함수를 사용하십시오.

#### toLocalTimeOrNull()

```kotlin
import io.github.harryjhin.java.time.extension.toLocalTimeOrNull
import java.time.LocalTime

val time: LocalTime? = "0123456789".toLocalTimeOrNull()
println(time) // null
```

문자열이 일반적인 시간 형식 `HH:mm:ss`이 아닌 경우 `toLocalTime(String)` 또는 `toLocalTime(DateTimeFormatter)` 확장 함수를 사용하십시오.

#### toLocalTime(String)

```kotlin
import io.github.harryjhin.java.time.extension.toLocalTime
import java.time.LocalTime

val time: LocalTime = "123456".toLocalTime("HHmmss")
println(time) // 12:34:56
```

#### toLocalTime(DateTimeFormatter)

```kotlin
import io.github.harryjhin.java.time.extension.toLocalTime
import java.time.LocalTime
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("HHmmss")
val time: LocalTime = "123456".toLocalTime(formatter)
println(time) // 12:34:56
```

만약 문자열이 지정한 형식과 일치하지 않는 경우 `DateTimeParseException`이 발생합니다.

예외를 던지지 않고 `null`을 반환하려면 `toLocalTimeOrNull(String)` 또는 `toLocalTimeOrNull(DateTimeFormatter)` 확장 함수를 사용하십시오.

#### toLocalTimeOrNull(String)

```kotlin
import io.github.harryjhin.java.time.extension.toLocalTimeOrNull
import java.time.LocalTime

val time: LocalTime? = "123456".toLocalTimeOrNull("HH:mm:ss")
println(time) // null
```

#### toLocalTimeOrNull(DateTimeFormatter)

```kotlin
import io.github.harryjhin.java.time.extension.toLocalTimeOrNull
import java.time.LocalTime
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = DateTimeFormatter.ofPattern("HH:mm:ss")
val time: LocalTime? = "123456".toLocalTimeOrNull(formatter)
println(time) // null
```

## 연산

`LocalTime` 인스턴스에 대해 다음과 같은 연산을 수행할 수 있습니다:

- `+`
- `-`

위 연산을 수행하기 위해 `TemporalAmount` 인스턴스가 필요하며, `LocalTime` 인스턴스를 `Duration`으로 변환할 수 있습니다.

### LocalTime to Duration

#### LocalTime.hours

`LocalTime` 인스턴스에서 시간 정보를 가져오는 `hours` 확장 프로퍼티가 제공됩니다.

```kotlin
import io.github.harryjhin.java.time.extension.hours
import java.time.LocalTime

val time: LocalTime = LocalTime.of(12, 34, 56, 123_456_789)
val hours: Duration = time.hours
println(hours) // PT12H
```

#### LocalTime.minutes

`LocalTime` 인스턴스에서 분 정보를 가져오는 `minutes` 확장 프로퍼티가 제공됩니다.

```kotlin
import io.github.harryjhin.java.time.extension.minutes
import java.time.LocalTime

val time: LocalTime = LocalTime.of(12, 34, 56, 123_456_789)
val minutes: Duration = time.minutes
println(minutes) // PT34M
```

#### LocalTime.seconds

`LocalTime` 인스턴스에서 초 정보를 가져오는 `seconds` 확장 프로퍼티가 제공됩니다.

```kotlin
import io.github.harryjhin.java.time.extension.seconds
import java.time.LocalTime

val time: LocalTime = LocalTime.of(12, 34, 56, 123_456_789)
val seconds: Duration = time.seconds
println(seconds) // PT56S
```

#### LocalTime.milliseconds

`LocalTime` 인스턴스에서 밀리초 정보를 가져오는 `milliseconds` 확장 프로퍼티가 제공됩니다.

```kotlin
import io.github.harryjhin.java.time.extension.milliseconds
import java.time.LocalTime

val time: LocalTime = LocalTime.of(12, 34, 56, 123_456_789)
val milliseconds: Duration = time.milliseconds
println(milliseconds) // PT0.123S
```

#### LocalTime.microseconds

`LocalTime` 인스턴스에서 마이크로초 정보를 가져오는 `microseconds` 확장 프로퍼티가 제공됩니다.

```kotlin
import io.github.harryjhin.java.time.extension.microseconds
import java.time.LocalTime

val time: LocalTime = LocalTime.of(12, 34, 56, 123_456_789)
val microseconds: Duration = time.microseconds
println(microseconds) // PT0.123456S
```

#### LocalTime.nanoseconds

`LocalTime` 인스턴스에서 나노초 정보를 가져오는 `nanoseconds` 확장 프로퍼티가 제공됩니다.

```kotlin
import io.github.harryjhin.java.time.extension.nanoseconds
import java.time.LocalTime

val time: LocalTime = LocalTime.of(12, 34, 56, 123_456_789)
val nanoseconds: Duration = time.nanoseconds
println(nanoseconds) // PT0.123456789S
```

### plus

`LocalTime` 인스턴스에 `Duration`을 더하려면 `+` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.hours
import io.github.harryjhin.java.time.extension.minutes
import io.github.harryjhin.java.time.extension.seconds
import java.time.LocalTime

val time: LocalTime = LocalTime.of(12, 34, 56, 123_456_789)
val duration: Duration = 1.hours + 2.minutes + 3.seconds
val result: LocalTime = time + duration
println(result) // 13:37:59.123456789
```

### minus

`LocalTime` 인스턴스에서 `Duration`을 빼려면 `-` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.hours
import io.github.harryjhin.java.time.extension.minutes
import io.github.harryjhin.java.time.extension.seconds
import java.time.LocalTime

val time: LocalTime = LocalTime.of(12, 34, 56, 123_456_789)
val duration: Duration = 1.hours + 2.minutes + 3.seconds
val result: LocalTime = time - duration
println(result) // 11:31:53.123456789
```

## 중위 연산자 at

`LocalTime` 인스턴스를 `at` 연산자를 사용하여 다른 `java.time` 클래스로 변환할 수 있습니다.

### LocalTime at LocalDate = `LocalDateTime`

`LocalTime`과 `LocalDate`를 결합하여 `LocalDateTime`으로 변환하려면 `at` 연산자를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.at
import io.github.harryjhin.java.time.extension.toLocalDate
import io.github.harryjhin.java.time.extension.toLocalTime
import java.time.LocalDate
import java.time.LocalTime
import java.time.LocalDateTime

val date: LocalDate = "2024-01-01".toLocalDate()
val time: LocalTime = "12:34:56".toLocalTime()

val dateTime: LocalDateTime = time at date
println(dateTime) // 2024-01-01T12:34:56
```
