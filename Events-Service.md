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

---

```java
public class TextChangedEvent {
}
```

```java
public class PersonModel {
	private String firstName;
	private String lastName;

	public void onNameChanged(@Observes PersonNameChangedEvent event) {
		name = event.getText();
	}
}
```
