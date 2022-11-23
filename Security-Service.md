Security service allows or denies execution from remote clients of the managed methods exposed by [Web services](Web-Services). If access is denied container responds with `401 Unauthorized`. 

For a managed method to be executed from remote clients it should be marked with [@Remote](Remote-Annotation) annotation - such a method is named _web method_. For fine access control at every web method use one of the security related annotation: [@RolesAllowed](RolesAllowed-Annotation), [@DenyAll](DenyAll-Annotation) and [@PermitAll](PermitAll-Annotation).

## Authentication Only
There are use cases where roles based [authorization](#authorization) is not necessary and is enough to know that user is authenticated - grant the same security level to all authenticated users.

For that, mark managed class with [@DenyAll](DenyAll-Annotation) annotation and selectively allows individual methods using [@PermitAll](PermitAll-Annotation) annotation. The result is: only `publicMethod` is accessible from remote clients.

Note that `@DenyAll` and `@PermitAll` annotations apply to all authenticated users.

```java
@Remote
@DenyAll
public class Service {
	public void privateMethod();

	@PermitAll
	public void publicMethod() { }
}
```

The same result can be achieved using only the `@Remote` annotation. Less wordy, but maybe less explicit about intent and perhaps more prone to security issues.

```java
public class Service {
	public void privateMethod();

	@Remote
	public void publicMethod() { }
}
```

## Role Based Authorization
For fine access control users are grouped by security roles and developer should define allowed roles for individual web methods. Security roles are defined by user rights management tools provided by container.

To declare allowed security roles uses [@RolesAllowed](Roles-Allowed-Annotation) annotation. This annotation accepts a list of one or more security roles and can be applied to managed class or individual method; if applied to both, method takes precedence. 

```java
@Remote
public class AdminService {
	@RolesAllowed("admin")
	public void adminMethod() { }

	public void privateMethod() {}
}
```

If `@RolesAllowed` annotation is applied to individual methods, all not annotated methods are not accessible from remote clients, even if have Java access modifier `public` - see `privateMethod` from above sample code.

All security related annotation can be combined. For example, we can mark managed class with `@PermitAll` to grant public access to all class methods and restrict only individual methods to specific security roles with `@RolesAllowed`.

```java
@Remote
@PermitAll
public class AdminService {
	@RolesAllowed("admin")
	public void adminMethod() { }

	public void guestMethod() {}
}
```

## Application Security
For both [role based security](#role-based-authorization) and [authentication only](#authentication-only) security models, user rights management is provided by container, see [Security Provider](#security-provider). 

It may be the case when container implementation does not cover application needs, in which case application can integrate its own users management solution. In this case application provides API for user login and logout and uses `com.jslib.container.spi.ISecurityContext` interface - provided by container SPI, to authenticate the user.

```java
import com.jslib.container.spi.ISecurityContext;

@Remote
public class Service {
	private final ISecurityContext security;
	private final IUsersManager users;

	@Inject
	public Service(ISecurityContext security, IUsersManager users) {
		this.security = security;
		this.users = users;
	}

	@PermitAll
	public Principal login(Login login) {
		User user = users.getPrincipal(login);
		if(user != null) {
			security.authenticate(user);
		}
		return user;
	}

	public void logout() {
		security.logout();
	}

	@RoleAllowed("admin")
	public void business() { }
}
```

If roles based security should be supported application user class should implement `com.jslib.lang.RolesPrincipal` interface. This interface extends `java.security.Principal` with means to retrieve user security roles.

```java
import com.jslib.lang.RolesPrincipal;

public class User implements RolesPrincipal {
	public String getName() {}

	public String[] getRoles() {}
}
```

## Nonce User
A nonce user has access only one time and for a short period of time. After nonce user authentication container takes care to invalidate the session on nonce expiration. Nonce expiration is the maximum inactivity interval and should be provided at nonce creation, in seconds.

An example use case would be granting guest access to private resources based on a coupon or credit points of some sort.

```java
import com.jslib.container.security.NonceUser;

@Remote
public class Service {
	@PermitAll
	public void validateCoupon(String code) {
		if(isCouponValid(code) {
			Principal principal = new NonceUser(60);
			security.authenticate(principal);
		}
	}
}
```

Guest user is requested to enter coupon code; application checks coupon validity then creates a `nonce` principal and authenticate it. Security context takes care to auto-logout `nonce` principal if inactivity time expires - in our example, one minute.

## Default Security
Event if present on runtime dependencies, security service is enabled only if, at application level, there is at least one security related annotation.

If security service is not enabled all managed classes annotated with `@Remote` annotation are, by default, accessible from remote clients.

If security service is enabled a managed class annotated with `@Remote` annotation is, by default, private... CHECK IT!

## Security Provider
When using container security service users and roles are not managed by application but by container security provider - this security service implementation is actually a thin wrapper on security provider.

The exact way user management happens is not in scope, but here is an example of Tomcat users file.

```xml
<tomcat-users>
	<role rolename="admin"/>
	<user username="john" password="secret" roles="admin" />
</tomcat-users>
```

Defined users can be used with both [role based security](#role-based-authorization) and [authentication only](#authentication-only) security models.

## Warning
If, at application level, there is no annotation related to security, security service is not enabled - even if present on runtime dependencies, and all web methods are publicly accessible.

Also, both [application security](#application-security) and [nonce user](#nonce-user) are Tiny Container custom solutions that should be avoided if application code portability matters.

## References
- [Container Services](Container-Services)
- [Web Services](Web-Services)
- [Remote Annotation](Remote-Annotation)
- [RolesAllowed Annotation](RolesAllowed-Annotation)
- [DenyAll Annotation](DenyAll-Annotation)
- [PermitAll Annotation](PermitAll-Annotation)

---
