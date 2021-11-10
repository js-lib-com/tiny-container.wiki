Used to mark a session bean method as an asynchronous method or to designate all business methods of a session bean class as asynchronous.

```
import javax.ejb.Asynchronous;

public class AppService {
	@Asynchronous
	public void process() { }
}
```