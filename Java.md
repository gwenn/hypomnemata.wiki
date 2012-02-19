### Lazy initialization holder class idiom (in Effective Java book)
```java
public class MyLazyComponent {
       // Lazy initialization holder class idiom for static fields
       private static class FieldHolder {
               static final MyLazyComponent field = new MyLazyComponent();
       }

       public static MyLazyComponent getInstance() {
               return FieldHolder.field;
       }

       private MyLazyComponent() {
       }
}
```

### equals & hashCode contract
 - `a'.hashCode() == a.hashCode()` if state modification between a -> a' doesn't impact equals implementation.
 - `a.hashCode() == b.hashCode` if `a.equals(b)`
 - `a.hashCode()` may be `== b.hashCode()` even if not `a.equals(b)`