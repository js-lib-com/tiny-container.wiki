Inject remote managed class via Java dynamic proxy.

```java
public class CustomerService {
	@EJB
	private HumanResources humanResources;

	public void getContract(int employeeID) {
		Employee employee = humanResources.getEmployee(empoyeeID);
	}
}
```
