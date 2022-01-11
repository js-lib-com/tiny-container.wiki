Managed class and instance fields initialization from runtime environment.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-context-param</artifactId>
	<version>1.3.2</version>
	<scope>provided</scope>
</dependency>
```
## Project Integration
Context Parameter service is provided by `tiny-context-param` module and need to be included into project compile dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-context-param</artifactId>
	<version>1.3.2</version>
	<scope>provided</scope>
</dependency>
```

## Related Annotations:
| Annotation | Description |
|------------|-------------|
| [@ContextParam](ContextParam-Annotation) | Mark fields to be initialized from runtime context parameter. Both static and instance fields can be initialized from context. |