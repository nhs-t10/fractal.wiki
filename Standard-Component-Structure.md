Components which are testable must `implement` the `Component` interface.

```java
public class myComponent implements Component {
    public String getName() {return "My Component";}
    public Boolean test() {
        //do stuff
        return true;
    }
}
```