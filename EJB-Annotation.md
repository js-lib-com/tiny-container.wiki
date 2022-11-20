[EJB Service](EJB-Service) uses `jakarta.ejb.EJB` annotation to inject remote managed class via a Java dynamic proxy. Current implementation is a minimal subset and is not fully compliant with JEE.

`@EJB` annotation can be applied only on fields and it has no parameters; it is a marker annotation. Because container uses Java dynamic proxy to inject remote managed class, annotated field type must be an interface. Also field should not be static nor final.

```java
package com.server.IHumanResources;

public class CustomerService {
	@EJB
	private IHumanResources humanResources;

	public void getContract(int employeeID) {
		Employee employee = humanResources.getEmployee(empoyeeID);
	}
}
```

## Exceptions
Tiny Container throws [Service Configuration Exception](Container-Exceptions#Service-Configuration-Exception) on container start if `@EJB` annotation is used on a static or final field or if field type is not an interface. 

## Deployment
On runtime were client application is deployed, `@EJB` annotation required an environment variable that declares remote service implementation URL. This environment variable is similar to a [JNDI simple environment entry](Resource-Injection-Service#simple-environment-entry) and has the name `${interface-qualified-name}.url`, for example `com.server.IHumanResources.url`. 

`@EJB` environment value should be the URL of the server application where remote service implementation is running. If remote application is not on server root, its context should be included. Here is an example from Tomcat context descriptor.

```xml
<Context>
	<Environment name="com.server.IHumanResources.url" type="java.lang.String" value="https://com.server/hr/" />
</Context>
```

## References
- [EJB Service](EJB-Service)
- [Annotations](Annotations)

---
Last updated 1/10/2022.
