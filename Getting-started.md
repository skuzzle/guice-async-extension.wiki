This guice extension is driven by Annotation based configuration of scheduling plans and behavior. In order to hook this extension into your guice environment all you need to do is to enable it for a `Binder` or install it as a module:

```java
public class MyModule extends AbstractModule {

    @Override
    public void configure() {
        GuiceAsync.enableFor(binder());
    }
}
```

The second possibility is to obtain a `Module` which can directly be passed to guice when creating your `Injector` instance:

```java
    Injector injector = Guice.createInjector(yourModule1, yourModule2, GuiceAsync.createModule());
```

After enabling the extension, you can use the annotations to define scheduled and asynchronous methods.

## Clean up
Since version 1.2.0 the framework offers a way for properly shutting down the internally used thread pools. If your application has a defined exit point it is encouraged to shut down the threads to allow for a clean exit.

```java
@Inject
private GuiceAsyncService guiceAsyncService;

// ...
guiceAsyncService.shutdown(1000, TimeUnit.MILLISECONDS);
```