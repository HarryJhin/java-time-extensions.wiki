`java.time.DateTimeFormatter` 클래스는 날짜-시간 객체를 `String`으로 형식화하거나 `String`을 날짜-시간 객체로 파싱하는 데 사용됩니다.

이 페이지에서는 `java-time-extensios`에서 제공하는 `DateTimeFormatter` 클래스의 확장 기능에 대해 설명합니다.

## instance 생성

### String to DateTimeFormatter

`String`을 `DateTimeFormatter`로 변환하려면 `toDateTimeFormatter()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toDateTimeFormatter
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter = "yyyy-MM-dd".toDateTimeFormatter()
println(formatter) // Value(YearOfEra,4,19,EXCEEDS_PAD)'-'Value(MonthOfYear,2)'-'Value(DayOfMonth,2)
```

만약 `String`이 올바른 형식이 아니라면 `IllegalArgumentException`이 발생합니다.

예외를 던지는 대신 `null`을 반환하려면 `toDateTimeFormatterOrNull()` 확장 함수를 사용하십시오.

```kotlin
import io.github.harryjhin.java.time.extension.toDateTimeFormatterOrNull
import java.time.format.DateTimeFormatter

val formatter: DateTimeFormatter? = "T".toDateTimeFormatterOrNull()
println(formatter) // null
```

### 싱글톤

`String.toDateTimeFormatter()` 및 `String.toDateTimeFormatterOrNull()` 확장 함수는 일반적으로 널리 알려진 패턴일 경우 동일한 객체를 반환합니다:

- `yyyy`
- `MM`
- `yyyy-MM`
- `MM-dd`
- `yyyy-MM-dd`
- `HH:mm:ss`
- `yyyy-MM-dd'T'HH:mm:ss`

```kotlin
import io.github.harryjhin.java.time.extension.toDateTimeFormatter
import java.time.format.DateTimeFormatter

val formatter1: DateTimeFormatter = "yyyy-MM-dd".toDateTimeFormatter()
val formatter2: DateTimeFormatter = "yyyy-MM-dd".toDateTimeFormatter()
val formatter3: DateTimeFormatter = DateTimeFormatter.ofPattern("yyyy-MM-dd")

println(formatter1 == formatter2) // true
println(formatter1 == formatter3) // false
```
