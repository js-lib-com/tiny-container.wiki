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

	IPerson firstName(String firstName);

	String lastName();

	IPerson lastName(String lastName);

	static class ChangedEvent {
		ChangeEvent(String type, Object value) {
		}

		public String type() {}
		public <T> T value() {}
	}
}
```

```java
@Inject
IPerson person;

person.fisrtName("Iulian").lastName("Rotaru");
```

```java
import javax.enterprise.event.Event;

public class Person implements IPerson {
	private String firstName;
	private String lastName;

	public void onNameChanged(@Observes PersonNameChangedEvent event) {
		name = event.getText();
	}

	@Inject
	private Event<IPerson.ChangedEvent> event;

	public void firstName(String firstName) {
		event.fire(new IPerson.ChangeEvent("firstName", firstName));
	}
}
```

```java
public class PersonActivity {
	private TextView firstNameView;
	private TextView lastNameView;

	public void onPersonChanged(@Observes IPerson.ChangedEvent event) {
		switch(event.type()) {
		case "firstName":
			firstNameView.setText(event.value());
			break;

		case "lastName":
			lastName.setText(event.value());
			break;
		}
	}
}
```

```xml
<ConstraintLayout android:id="@+id/person" ... >
	<ActiveTextView android:id="@+id/first_name" app:events="IPerson.ChangedEvent" ... />
	<ActiveTextView android:id="@+id/last_name" app:events="IPerson.ChangedEvent" ... />
</ConstraintLayout>
```