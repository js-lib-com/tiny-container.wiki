Console application...

## Module Descriptor

```java
package com.jslib.console;

import js.injector.AbstractModule;

public class Module extends AbstractModule {
	@Override
	protected void configure() {
		bind(MainService.class);
		bind(Process.class);
	}
}
```

## Application Descriptor
Logging configuration file `src/main/resource/app.xml` may be used as alternative to module descriptor.
 
```xml
<app package="com.jslib.console">
	<binding bind="MainService" />
	<binding bind="Process" />
</app>
```

## Logging
Logging configuration file `src/main/resource/log4j2.properties` is configured for standard output.

```properties
appender.console.type = Console
appender.console.name = consoleLogger
appender.console.layout.type = PatternLayout
appender.console.layout.pattern = %d{ISO8601} [%-5p] %c - %m%n

rootLogger.level = trace
rootLogger.appenderRef.stdout.ref = consoleLogger
```