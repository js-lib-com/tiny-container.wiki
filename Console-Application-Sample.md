Console application...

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