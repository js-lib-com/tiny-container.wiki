Invoke a remote managed instance via [HTTP-RMI](HTTP-RMI-Service) protocol. Remote managed class should be declared as [@Remote](Remote-Annotation).

```java
@Stateless
@Remote
@PermitAll
public class HumanResources {
	public Employee getEmployee(int employeeID) {
		...
		return employee;
	}
}
```

```java
public class CustomerService {
	@EJB
	private HumanResources humanResources;

	public void getContract(int employeeID) {
		Employee employee = humanResources.getEmployee(empoyeeID);
	}
}
```