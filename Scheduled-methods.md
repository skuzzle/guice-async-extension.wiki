A method can be marked with `@Scheduled` to have its execution scheduled at a certain  periodicity. The periodicity is specified by an additional _trigger annotation_. For example you can use a `@CronTrigger` for defining complex scheduling plans:

```java
@Scheduled
@Crontrigger("0 0 12 ? * WED") // execute every wednesday at 12pm
public void scheduleMethod() {
    // do something
}
```

A method is scheduled according to its trigger annotation by the time an object of its containing type is constructed by the `Injector`. If the annotation is placed on a static method, it is scheduled by the time its type is encountered by the Injector.

In contrast to asynchronous methods, scheduled methods can be `final` or `private` because scheduling does not involve AOP techniques for interception.

*WARNING:* You should only ever schedule methods from within Singleton scoped objects. 
Otherwise you will run into memory leaks because the scheduler will keep a reference to the instance on which the scheduled method is to be called.