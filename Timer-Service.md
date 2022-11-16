This container service is a declarative, calendar based timer service using the cron-like [jakarta.ejb.Schedule](Schedule-Annotation) annotation. Annotation is applied to a void method, that can be private; an annotated method become a timer method and is invoked periodically by this timer service.

```java
@ApplicationScoped
@Startup
public class Processor {
	@Schedule(hour = "*", minute = "*/2")
	private void onTimer() {
	}
}
```

Timer method can have any access modifier but cannot be static or final. It must not have any formal parameters nor return any value and must not throw any checked exception. Anyway, if a timer method throws a runtime exception, timer service dumps the stack trace to logger and schedules the next time event.

Usually timer methods are declared in managed classes with [application scope](ApplicationScoped-Annotation). Also managed class must be marked for [eager instantiation](Startup-Annotation); otherwise timer method is not started, less if managed class happens to be referenced in other managed classes.

## Schedule
`@Schedule` annotation has many elements, one for every calendar component like days, hours or minutes. All elements are optional; if none are specified timer method is invoked every day at midnight.

An element value is an expression that can define a specific value, a range or a list of values. Wildcard character is asterisk (*). Specific labels for week day and month names are also supported.

Here are couple schedule samples.

| Expression | Description |
|------------|-------------|
| @Schedule() | Every day at midnight. |
| @Schedule(hour = "4") | Every day at four a clock. |
| @Schedule(hour = "\*", minute = "\*/2") | Every two minutes. |
| @Schedule(hour = "\*", minute = "\*", second="\*/20") | Every twenty seconds. |
| @Schedule(hour = "\*", minute = "\*", second="20,40") | Same as above but using list. |
| @Schedule(dayOfWeek = "Fri-Mon") | Midnight, from Friday to Monday, including. |
| @Schedule(dayOfMonth = "Last") | Midnight on last day from month, adjusted for leap years. |
| @Schedule(month = "Dec", day = "24") | Midnight on Christmas Eve. |

For details see [@Schedule](Schedule-Annotation) annotation description.

## Exceptions
Tiny Container enforces Jakarta EE specification constrains and throws [Service Configuration Exception](Container-Exceptions#service-configuration-exception) on container start, if use `@Schedule` annotation on:
- a static or final method,
- a method with parameters,
- a method that returns value,
- a method that throws checked exception.

If a schedule expression is invalid container fail to start with [Illegal Argument Exception](Container-Exceptions#illegal-state-exception).

## Project Integration
All annotations needed to use timer service are part of [j(s) JEE API](https://github.com/js-lib-com/api/wiki/EE-API) library that is included by container core.

Anyway, on runtime dependencies need to include `tiny-timer` module.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-timer</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```
## Warning
Managed class that declare timer method(s) must be marked for [eager instantiation](Startup-Annotation); otherwise timer method is not started, less if managed class happens to be referenced in other managed classes that are somehow instantiated.

## References
- [Schedule Annotation](Schedule-Annotation)

---
Last updated 1/12/2022.
