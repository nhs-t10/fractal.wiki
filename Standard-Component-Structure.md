Components which are testable must `implement` the `Component` interface.

Thus, the class should look similar to this:

```java
public class myComponent implements Component {
    public String getName() { return "My Component"; }
    public Boolean test() {
        //do stuff
        return true;
    }
}
```