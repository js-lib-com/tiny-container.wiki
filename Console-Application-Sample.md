Console application...

```java
package com.jslib.console;

import js.embedded.container.EmbeddedContainer;

public class Bootstrap {
	public static void main(String... args) throws Exception {
		try (EmbeddedContainer container = EmbeddedContainer.create()) {
			container.getInstance(MainService.class).exec(args);
		}
	}
}
```

```java
package com.jslib.console;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import jakarta.ejb.Startup;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import js.log.Log;
import js.log.LogFactory;
import js.util.Strings;

@ApplicationScoped
@Startup
public class MainService {
	private static final Log log = LogFactory.getLog(MainService.class);

	private Process process;

	@Inject
	public MainService(Process process) {
		log.trace("MainService(Process)");
		this.process = process;
	}

	@PostConstruct
	private void postConstruct() {
		log.trace("postConstruct()");
		log.debug("process: %s", process);
	}

	@PreDestroy
	private void preDestroy() {
		log.trace("preDestroy()");
	}

	public void exec(String... args) {
		log.trace("exec(String...)");
		log.info(Strings.concat('[', Strings.join(args, ", "), ']'));
	}
}
```

```java
package com.jslib.console;

import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class Process {

}
```

## POM

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.js-lib</groupId>
	<artifactId>console</artifactId>
	<version>0.0.1-SNAPSHOT</version>

	<dependencies>
		<dependency>
			<groupId>jakarta.platform</groupId>
			<artifactId>jakarta.jakartaee-api</artifactId>
			<version>9.1.0</version>
		</dependency>
		<dependency>
			<groupId>com.js-lib</groupId>
			<artifactId>tiny-core</artifactId>
			<version>1.3.3</version>
		</dependency>
		<dependency>
			<groupId>com.js-lib</groupId>
			<artifactId>js-commons</artifactId>
			<version>1.3.1</version>
		</dependency>
		<dependency>
			<groupId>com.js-lib</groupId>
			<artifactId>js-embedded-container-api</artifactId>
			<version>1.0</version>
		</dependency>
		<dependency>
			<groupId>com.js-lib</groupId>
			<artifactId>js-injector-api</artifactId>
			<version>1.0</version>
		</dependency>

		<!-- runtime dependencies -->
		<dependency>
			<groupId>com.js-lib</groupId>
			<artifactId>tiny-spi</artifactId>
			<version>1.3.3</version>
			<scope>runtime</scope>
		</dependency>
		<dependency>
			<groupId>com.js-lib</groupId>
			<artifactId>js-injector</artifactId>
			<version>1.0.0</version>
			<scope>runtime</scope>
		</dependency>
		<dependency>
			<groupId>com.js-lib</groupId>
			<artifactId>js-log4j</artifactId>
			<version>1.3.1</version>
			<scope>runtime</scope>
		</dependency>
		<dependency>
			<groupId>org.apache.logging.log4j</groupId>
			<artifactId>log4j-api</artifactId>
			<version>2.18.0</version>
			<scope>runtime</scope>
		</dependency>
		<dependency>
			<groupId>org.apache.logging.log4j</groupId>
			<artifactId>log4j-core</artifactId>
			<version>2.18.0</version>
			<scope>runtime</scope>
		</dependency>
	</dependencies>

	<build>
		<finalName>console</finalName>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>3.10.1</version>
				<configuration>
					<release>11</release>
				</configuration>
			</plugin>
		</plugins>
	</build>

</project>
```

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