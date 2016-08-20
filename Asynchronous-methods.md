A method can be marked with `@Async` to have every call to it intercepted and executed in a different thread:

```java
@Async
public void doParallel() {
    // do something
}
```

When you call `doParallel` on an instance created by the `Injector`, your call will be intercepted and return immediately. The execution of the method is delegated to a Thread using Java's `ExecutorService`. Interception is subject to all limitations listed [here](https://github.com/google/guice/wiki/AOP#limitations).

### Returning values
Asynchronous methods can return values by wrapping them in a `Future` object.

```java
@Async
public Future<Integer> compute(int n) {
    final int result = doActualCompute();
    return Futures.delegate(result);
}
```

`Futures.delegate` creates a dummy Future which will be replaced with the actual Future object by the interceptor.

## Specifying the executor to use.
Methods are called asynchronously using an `ExecutorService`. For each annotated method you can define a `Key` that is used to look up the actual Executor implementation. You can use the `@Executor` annotation for specifying the Executor type. Optionally you can put a _binding annotation_ to further refine the `Key`.

```java
    @Async
    @Executor(MyVerySpecialCustomExecutor.class)
    @Named("firstVerySpecialCustomExecutor")
    public void sendMail(MailOptions options) {
        // Executor will be retrieved using Key.get(MyVerySpecialCustomExecutor.class, 
        //     Names.named("firstVerySpecialCustomExecutor"))
    }
    
    @Async
    @Named("sendMailThread")
    public void sendMailAlternatively(MailOptions options) {
        // Executor will be retrieved using Key.get(ExecutorService.class, 
        //     Names.named("sendMailThread"))
    }
}
```