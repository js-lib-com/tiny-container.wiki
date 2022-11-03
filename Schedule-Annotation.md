Annotation `jakarta.ejb.Schedule` declares a timer method with a timeout schedule based on a cron-like time expression. The annotated method is used as the timeout callback method.

`@Schedule` annotation is declared on non-final instance methods, public or private. Method should not have parameters and should not return any value or declare checked exceptions - see [configuration exception](#exceptions).

Here is an example of a loop executed every two minutes.

```java
@Schedule(hour = "*", minute = "*/2")
private void loop() {
}
```

Schedule annotation has many parameters but all are optional. If none are specified time is triggered every day at midnight, in the container default time zone.

| Parameter | Description | Values | Default |
|-----------|-------------|--------|---------|
| second | one or more seconds within a minute | 0..59 | "0" |
| minute | one or more minutes within an hour | 0..59 | "0" |
| hour | one or more hours within a day | 0..23 | "0" |
| dayOfMonth | one or more days within a month | 1..31, -7..-1, "Last", {"1st", "2nd", "3rd", "4th", "5th", "Last"}, {"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"} | "*" |
| month | one or more months within a year | 1..12, {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", Dec"} | "*" |
| dayOfWeek | one or more days within a week | 0..7, {"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"} | "*" |
| year | a particular calendar year | a four-digit calendar year | "*" |

Value can be wildcard (\*) meaning any value from allowed ones or increment (\*/n) meaning every n-th value from range. For example _minute(\*)_ means every minute from hour and _minute(\*/5)_ is every five minutes.

## Exceptions
Tiny Container enforces Jakarta EE specification constrains and throws [Service Configuration Exception](Container-Exceptions#Service-Configuration-Exception) on container start, if use `@Schedule` annotation on:
- a static or final method,
- a method with parameters,
- a method that returns value,
- a method that throws checked exception.

## References
- [Timer-Service](Timer-Service)
- [Annotations](Annotations)

---
Last updated 1/12/2022.
