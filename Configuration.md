`java-time-extensions` 라이브러리는 `String` 인스턴스에서 `java.time.*` 패키지의 타입으로 변환할 때
매개변수가 없는 기본 함수는 라이브러리에서 지정한 기본 패턴을 사용합니다.
라이브러리에서 지정한 패턴을 사용자가 변경하고자 하면 외부에서 `src/main/resources` 디렉토리 위치에
`java-time-extensions.properties` 파일을 생성하고 정해진 키에 값을 할당하면 변경됩니다.

## java-time-extensions.properties

이 파일은 `java-time-extensions`에서 시간 관련 확장을 구성하는 데 사용됩니다. 여기에는 날짜, 시간, UTC 시간대 등의 형식 설정이 포함될 수 있습니다.

| key | desc | ex | default |
|-----|------|----|---------|
|`pattern.local-date`|`LocalDate` 타입으로 변환할 때 사용할 패턴|`pattern.local-date=yyyyMMdd`|`yyyy-MM-dd`|
|`pattern.local-date-time`|`LocalDateTime` 타입으로 변환할 때 사용할 패턴|`pattern.local-date-time=yyyyMMddHHmmss`|`yyyy-MM-dd['T'][ ]HH:mm[:ss][.SSS]`|
|`pattern.local-time`|`LocalTime` 타입으로 변환할 때 사용할 패턴|`pattern.local-time=HHmmss`|`HH:mm[:ss][.SSS]`|
|`pattern.month-day`|`MonthDay` 타입으로 변환할 때 사용할 패턴|`pattern.month-day=MMdd`|`MM-dd`|
|`pattern.offset-date-time`|`OffsetDateTime` 타입으로 변환할 때 사용할 패턴|`pattern.offset-date-time=yyyyMMddHHmmssZ`|`yyyy-MM-dd['T'][ ]HH:mm[:ss][.SSS]XXX`|
|`pattern.offset-time`|`OffsetTime` 타입으로 변환할 때 사용할 패턴|`pattern.offset-time=HHmmssZ`|`HH:mm[:ss][.SSS]XXX`|
|`pattern.year`|`Year` 타입으로 변환할 때 사용할 패턴|`pattern.year=yy`|`yyyy`|
|`pattern.year-month`|`YearMonth` 타입으로 변환할 때 사용할 패턴|`pattern.year-month=yyMM`|`yyyy-MM`|
|`pattern.zoned-date-time`|`ZonedDateTime` 타입으로 변환할 때 사용할 패턴|`pattern.zoned-date-time=yyyyMMddHHmmssZ`|`yyyy-MM-dd['T'][ ]HH:mm[:ss][.SSS]XXX'['VV']`|

### pattern.local-date

`LocalDate` 타입으로 변환할 때 사용할 패턴을 지정합니다.
지정하지 않으면 기본값 `yyyy-MM-dd`을 사용합니다.

```properties
pattern.local-date=yyyyMMdd
```

이 속성은 [`String.toLocalDate(): LocalDate`][1], [`String.toLocalDateOrNull(): LocalDate?`][2] 함수에 적용됩니다.

[1]: https://github.com/HarryJhin/java-time-extensions/wiki/LocalDate#11-stringtolocaldate-localdate
[2]: https://github.com/HarryJhin/java-time-extensions/wiki/LocalDate#12-stringtolocaldateornull-localdate

### pattern.local-date-time

`LocalDateTime` 타입으로 변환할 때 사용할 패턴을 지정합니다.
지정하지 않으면 기본값 `yyyy-MM-dd['T'][ ]HH:mm[:ss][.SSS]`을 사용합니다.

```properties
pattern.local-date-time=yyyyMMddHHmmss
```

이 속성은 [`String.toLocalDateTime(): LocalDateTime`][3], [`String.toLocalDateTimeOrNull(): LocalDateTime?`][4] 함수에 적용됩니다.

[3]: https://github.com/HarryJhin/java-time-extensions/wiki/LocalDateTime#11-longtolocaldatetime-localdatetime
[4]: https://github.com/HarryJhin/java-time-extensions/wiki/LocalDateTime#12-stringtolocaldatetime-localdatetime

### pattern.local-time

`LocalTime` 타입으로 변환할 때 사용할 패턴을 지정합니다.
지정하지 않으면 기본값 `HH:mm[:ss][.SSS]`을 사용합니다.

```properties
pattern.local-time=HHmmss
```

이 속성은 [`String.toLocalTime(): LocalTime`][5], [`String.toLocalTimeOrNull(): LocalTime?`][6] 함수에 적용됩니다.

[5]: https://github.com/HarryJhin/java-time-extensions/wiki/LocalTime#11-stringtolocaltime-localtime
[6]: https://github.com/HarryJhin/java-time-extensions/wiki/LocalTime#12-stringtolocaltimeornull-localtime

### pattern.month-day

`MonthDay` 타입으로 변환할 때 사용할 패턴을 지정합니다.
지정하지 않으면 기본값 `[--]MM-dd`을 사용합니다.

```properties
pattern.month-day=MMdd
```

이 속성은 [`String.toMonthDay(): MonthDay`][7], [`String.toMonthDayOrNull(): MonthDay?`][8] 함수에 적용됩니다.

[7]: https://github.com/HarryJhin/java-time-extensions/wiki/MonthDay#11-stringtomonthday-monthday
[8]: https://github.com/HarryJhin/java-time-extensions/wiki/MonthDay#12-stringtomonthdayornull-monthday

### pattern.offset-date-time

`OffsetDateTime` 타입으로 변환할 때 사용할 패턴을 지정합니다.
지정하지 않으면 기본값 `yyyy-MM-dd['T'][ ]HH:mm[:ss][.SSS]XXX`을 사용합니다.

```properties
pattern.offset-date-time=yyyyMMddHHmmssZ
```

이 속성은 [`String.toOffsetDateTime(): OffsetDateTime`][9], [`String.toOffsetDateTimeOrNull(): OffsetDateTime?`][10] 함수에 적용됩니다.

[9]: https://github.com/HarryJhin/java-time-extensions/wiki/OffsetDateTime/#11-stringtooffsetdatetime-offsetdatetime
[10]: https://github.com/HarryJhin/java-time-extensions/wiki/OffsetDateTime/#12-stringtooffsetdatetimeornull-offsetdatetime

### pattern.offset-time

`OffsetTime` 타입으로 변환할 때 사용할 패턴을 지정합니다.
지정하지 않으면 기본값 `HH:mm[:ss][.SSS]XXX`을 사용합니다.

```properties
pattern.offset-time=HHmmssZ
```

이 속성은 [`String.toOffsetTime(): OffsetTime`][11], [`String.toOffsetTimeOrNull(): OffsetTime?`][12] 함수에 적용됩니다.

[11]: https://github.com/HarryJhin/java-time-extensions/wiki/OffsetTime#11-stringtooffsettime-offsettime
[12]: https://github.com/HarryJhin/java-time-extensions/wiki/OffsetTime#12-stringtooffsettimeornull-offsettime

### pattern.year

`Year` 타입으로 변환할 때 사용할 패턴을 지정합니다.
지정하지 않으면 기본값 `yyyy`을 사용합니다.

```properties
pattern.year=yy
```

이 속성은 [`String.toYear(): Year`][13], [`String.toYearOrNull(): Year?`][14] 함수에 적용됩니다.

[13]: https://github.com/HarryJhin/java-time-extensions/wiki/Year#15-stringtoyear-year
[14]: https://github.com/HarryJhin/java-time-extensions/wiki/Year#16-stringtoyearornull-year

### pattern.year-month

`YearMonth` 타입으로 변환할 때 사용할 패턴을 지정합니다.
지정하지 않으면 기본값 `yyyy-MM`을 사용합니다.

```properties
pattern.year-month=yyMM
```

이 속성은 [`String.toYearMonth(): YearMonth`][15], [`String.toYearMonthOrNull(): YearMonth?`][16] 함수에 적용됩니다.

[15]: https://github.com/HarryJhin/java-time-extensions/wiki/YearMonth#11-stringtoyearmonth-yearmonth
[16]: https://github.com/HarryJhin/java-time-extensions/wiki/YearMonth#12-stringtoyearmonthornull-yearmonth

### pattern.zoned-date-time

`ZonedDateTime` 타입으로 변환할 때 사용할 패턴을 지정합니다.
지정하지 않으면 기본값 `yyyy-MM-dd['T'][ ]HH:mm[:ss][.SSS]XXX'['VV']`을 사용합니다.

```properties
pattern.zoned-date-time=yyyyMMddHHmmssZ
```

이 속성은 [`String.toZonedDateTime(): ZonedDateTime`][17], [`String.toZonedDateTimeOrNull(): ZonedDateTime?`][18] 함수에 적용됩니다.

[17]: https://github.com/HarryJhin/java-time-extensions/wiki/ZonedDateTime#11-stringtozoneddatetime-zoneddatetime
[18]: https://github.com/HarryJhin/java-time-extensions/wiki/ZonedDateTime#12-stringtozoneddatetimeornull-zoneddatetime

## 최종 설정

`java-time-extensions.properties` 파일을 생성하고 아래와 같이 설정하면 변경된 패턴이 적용됩니다.

`src/main/resources/java-time-extensions.properties`:

```properties
pattern.local-date=yyyyMMdd
pattern.local-date-time=yyyyMMddHHmmss
pattern.local-time=HHmmss
pattern.month-day=MMdd
pattern.offset-date-time=yyyyMMddHHmmssZ
pattern.offset-time=HHmmssZ
pattern.year=yy
pattern.year-month=yyMM
pattern.zoned-date-time=yyyyMMddHHmmssZ
```
