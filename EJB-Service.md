Invoke a remote managed instance via [HTTP-RMI](HTTP-RMI-Service) protocol. Remote managed class should be declared as [@Remote](Remote-Annotation).

```java
public class CustomerService {
	@EJB
	private HumanResources humanResources;

	public void getContract(int employeeID) {
		Employee employee = humanResources.getEmployee(empoyeeID);
	}
}
```