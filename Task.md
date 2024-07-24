# Task

## Class overview

### Constructor

```java
public Task(Runnable init, Supplier<Boolean> task);
```

creates a Task with a one-time initializer function and periodic task function

----------

```java
public Task(Supplier<Boolean> task);
```

creates a Task with a periodic task function

----------

### Methods

```java
public boolean execute();
```

calls the Task's initialization function if it hasn't been run yet, then calls the Task's task function