

```java
public String hello(@MatrixParam("name") String name, @MatrixParam("age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

