Event observers.

```java
public class FriendsSelectedEvent {
}
```

```java
public class ActiveModel {
	private List<String> friends;

	public void onFriendsSelected(@Observes FriendsSelectedEvent event) {
		...
	} 
}
```