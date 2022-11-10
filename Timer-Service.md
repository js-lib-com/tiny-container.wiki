Timer services, both declarative calendar based and fixed period or timeout values.

```java
@ApplicationScoped
@Startup
public class Processor {
	@Schedule(hour = "*", minute = "*")
	private void onTimer() {
	}
}
```

Timeout callback methods can have any access modifier but cannot be static or final. It must not return any value and must not throw any checked exception. Anyway, if a periodic timer throws a runtime exception, timer service dumps the stack trace to logger and schedules the next time event.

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