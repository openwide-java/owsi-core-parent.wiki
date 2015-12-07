## Check non null

It is recommended to use `Objects.requireNonNull` (with `Objects` being the one of Java 8):
```java
Objects.requireNonNull(executionResult, "executionResult must not be null");
```

## More advanced conditions

As for more advanced conditions, it is recommended to use Guava's `Preconditions`.