The annotation `jakarta.annotation.security.DenyAll` is used on a managed class marked for remote access, see [Remote Annotation](Remote-Annotation). It 
forbids access to denoted methods.

`@DenyAll` annotation can be applied to class level, in which case all managed class methods become not accessible.

```java
@DenyAll
public class Service {
	public void process() { }
}
```

If `@DenyAll` annotation is applied at the method level, only annotated method become not accessible.

```java
public class Service {
	@DenyAll
	public void process() { }
}
```
