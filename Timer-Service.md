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

Timer method can have any access modifier but cannot be static or final. It must not have any formal parameters declared nor return any value and must not throw any checked exception. Anyway, if a timer method throws a runtime exception, timer service dumps the stack trace to logger and schedules the next time event.

Usually timer methods are declared in managed instances with [application scope](ApplicationScoped-Annotation). Also managed class should be marked for [eager instantiation](Startup-Annotation); otherwise, if managed class is not referenced in other managed classes, timer method is not started.

## Configuration Exception
Tiny Container enforces Jakarta EE specification constrains for timer service and throws [ServiceConfigurationException](Service-Configuration-Exception) on container start if timeout callback method is static or final, does return a value or throws checked exception.

## Project Integration
Timer service is provided by `tiny-timer` module that need to be included into project runtime dependencies. Compile dependencies are resolved by [JEE API](https://github.com/js-lib-com/api/wiki/EE-API) library that is included by container core.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-timer</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```