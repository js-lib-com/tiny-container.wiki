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
public interface IPerson {
	String firstName();

	void firstName(String firstName);

	String lastName();

	void lastName(String lastName);

	interface ChangedEvent {
	}
}
```

```java
public class Person implements IPerson {
	private String firstName;
	private String lastName;

	public void onNameChanged(@Observes PersonNameChangedEvent event) {
		name = event.getText();
	}

	@Inject
	private Event<IPerson.ChangedEvent> event;

	public void firstName(String firstName) {
		event.fire(new IPerson.ChangeEvent(firstName));
	}
}
```
