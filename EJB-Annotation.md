[EJB Service](EJB-Service) uses `jakarta.ejb.EJB` annotation to inject remote managed class via a Java dynamic proxy. Current implementation is a minimal subset and is not fully compliant with JEE.

`@EJB` annotation can be applied only on fields and it has no parameters; it is a marker annotation. Because container uses Java dynamic proxy to inject remote managed class, annotated field type must be an interface. Also field should not be static nor final.

```java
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

## References
- [EJB Service](EJB-Service)
- [Annotations](Annotations)

---
Last updated 1/10/2022.
