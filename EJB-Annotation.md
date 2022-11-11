[EJB Service](EJB-Service) uses `jakarta.ejb.EJB` annotation to inject remote managed class via Java dynamic proxy. Current implementation is basic and is not JEE compliant.

`@EJB` annotation can be applied only on fields and it has no parameters; it is a marker annotation. Because container uses Java dynamic proxy to inject remote managed class, annotated field type must be an interface. Also field should not be static or final.

```java
public class CustomerService {
	@EJB
	private IHumanResources humanResources;

	public void getContract(int employeeID) {
		Employee employee = humanResources.getEmployee(empoyeeID);
	}
}
```
