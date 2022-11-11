Specifies that all security roles are allowed to invoke the specified method(s), i.e. that the specified method(s) are unchecked.

The annotation `jakarta.annotation.security.DenyAll` is used on a managed class marked for remote access, see [Remote Annotation](Remote-Annotation). It 
forbids access to denoted methods.

`@DenyAll` annotation can be applied to class level, in which case all managed class methods become not accessible.

```java
@Remote
@DenyAll
public class Service {
	public void process() { }
}
```

If `@DenyAll` annotation is applied at the method level, only annotated method become not accessible.

```java
@Remote
public class Service {
	@DenyAll
	public void process() { }
}
```

If used on a managed class not marked for remote access, `@DenyAll` annotation is ignored.

## Usage
`@DenyAll` annotation is used in conjunction with the [@PermitAll](PermitAll-Annotation) annotation to selectively control access to remote methods. One annotation is applied to the managed class and the other to particular method(s) to revert the effect of the the class annotation.

For example, annotate remote managed class with `@DenyAll` to forbid access to all methods and use `@PermitAll` annotations on specific method to allow remote access.

```java
@Remote
@DenyAll
public class Service {
	public void privateMethod() { }

	@PermitAll
	public void publicMethod() { }
}
```

If a remote managed class does not use any of `@DenyAll` or `@PermitAll` annotations container forbid remote access to all managed class methods.

## References
- [REST Service](REST-Service)
- [HTTP-RMI Service](HTTP-RMI-Service)
- [Remote Annotation](Remote-Annotation)
- [PermitAll Annotation](PermitAll-Annotation)
- [Annotations](Annotations)

---
Last updated 1/12/2022.
