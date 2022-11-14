
```java
@Transactional(schema = "customer")
public interface ICustomerDao {
	@Immutable
	public Customer read(String customerId) {
	}
}
```

