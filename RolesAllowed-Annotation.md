Annotation `jakarta.annotation.security.RolesAllowed` is used by [Security Service](Security-Service) on a [remote](Remote-Annotation) managed class to specify the list of security roles permitted to access method(s). 

`@RolesAllowed` value is a list of security role names. This list is managed by container by means not related to application development - part of deployment activity.

This annotation can be specified on a class or on method(s); method takes precedence. Specifying it at a class level means that it applies to all the methods in the class. Specifying it on a method means that it is applicable to that method only.

```java
@Remote
@RolesAllowed("admin")
public class AdminService {
	public void process() { }
}
```

## Usage
The `@RolesAllowed` annotation is used in conjunction with the [@Remote](Remote-Annotation). Container silently ignores it if used on a managed class not marked for remote access.

It is legal to combine security annotations in any way, in which case general rule applies: method annotation takes precedence. For example one can deny access to all and grant access selectively to only couple methods.

```java
@Remote
@DenyAll
public class Service {
	public void privateMethod() { }

	@RolesAllowed("admin")
	public void adminMethod() { }
}
```

## References
- [Security Service](Security-Service)
- [Remote Annotation](Remote-Annotation)
- [DenyAll Annotation](DenyAll-Annotation)
- [PermitAll Annotation](PermitAll-Annotation)
- [Annotations](Annotations)

---
Last updated 1/12/2022.
