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