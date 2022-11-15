The annotation `jakarta.annotation.security.PermitAll` is used by [Web Services](Web-Services) on a managed class marked for remote access, see [Remote Annotation](Remote-Annotation). It allows remote access to denoted methods, i.e. the specified methods are unchecked.

`@PermitAll` annotation can be applied to class level, in which case all managed class methods become remote accessible.

```java
@Remote
@PermitAll
public class Service {
	public void process() { }
}
```

If `@PermitAll` annotation is applied at the method level, only annotated method become remote accessible.

```java
@Remote
public class Service {
	@PermitAll
	public void process() { }
}
```

If used on a managed class not marked for remote access, `@PermitAll` annotation is ignored.

## Usage
`@PermitAll` annotation is used in conjunction with the [@DenyAll](DenyAll-Annotation) annotation to selectively control access to remote methods. One annotation is applied to the managed class and the other to particular method(s) to revert the effect of the the class annotation.

For example, annotate remote managed class with `@DenyAll` to forbid access to all methods and use `@PermitAll` annotation on specific methods to allow remote access.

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
- [Web Services](Web-Services)
- [Remote Annotation](Remote-Annotation)
- [RolesAllowed Service](RolesAllowed-Service)
- [DenyAll Annotation](DenyAll-Annotation)
- [Annotations](Annotations)

---
Last updated 1/12/2022.
