<h1>Creating Step Functions</h1>
Step Functions are a powerful tool for orchestrating complex workflows. With the library Step Function, you can create step functions in two ways: using the `StepFunctionBuilder` or using the constructor of the `StepFunction` (`SyncStepFunction` or `AsyncStepFunction`) with the first step and dynamically adding each transition to new steps. We recommend using the builder approach whenever possible. This page will guide you through the process of creating step functions using both methods. Let’s get started!

## Using `StepFunctionBuilder`
Step functions can be created using the `StepFunctionBuilder` class. This class provides a fluent interface for building step functions.

### Simple Usage
Here's an example of creating a simple step function that takes a `String` as input and returns a `Boolean`:

```java
SyncStepFunction<String, Boolean> syncStepFunction = StepFunctionBuilder.step(String::length)
        .transition(
                step -> true,
                StepFunctionBuilder.step(input -> input > 5)
        ).sync();

syncStepFunction.apply("Hello World"); // returns true
syncStepFunction.apply("Hello");       // returns false
```

In this example, we create a step function that takes the length of the input string and transitions to another step if the length is greater than 5.

Here's an example of creating a simple asynchronous step function that takes a `String` as input and returns a `Boolean`:

```java
AsyncStepFunction<String, Boolean> asyncStepFunction = StepFunctionBuilder.step(String::length)
        .transition(
                step -> true,
                StepFunctionBuilder.step(input -> input > 5)
        ).async(() -> Executors.newFixedThreadPool(8));

asyncStepFunction.apply("Hello World").join(); // returns true
asyncStepFunction.apply("Hello").join();       // returns false
```

In this example, we create an asynchronous step function that takes the length of the input string and transitions to another step if the length is greater than 5. The result of applying the step function is a `CompletableFuture<Boolean>`.

### Branching
Here's an example of creating a step function that branches to different steps based on a condition:

```java
SyncStepFunction<String, Integer> syncStepFunction = StepFunctionBuilder.step(String::length)
        .transition(
                step -> step > 5,
                StepFunctionBuilder.step(input -> input + 1)
        ).transition(
                step -> step <= 5,
                StepFunctionBuilder.step(input -> input - 1)
        ).sync();

syncStepFunction.apply("Hello World"); // returns 12
syncStepFunction.apply("Hello");       // returns 4
```

In this example, we create a step function that takes the length of the input string and transitions to one of two different steps based on whether the length is greater than 5 or not.

Here's an example of creating a step function that branches to multiple steps in parallel:

```java
AsyncStepFunction<String, Integer> asyncStepFunction = StepFunctionBuilder.step(String::length)
        .transition(
                step -> true,
                StepFunctionBuilder.<Integer, Integer>step(
                        input -> {
                            System.out.println("Input: " + input);
                            return input + 1;
                        }
                )
        ).transition(
                step -> true,
                StepFunctionBuilder.<Integer, Integer>step(
                        input -> input - 1
                )
        ).async(() -> Executors.newFixedThreadPool(8));

asyncStepFunction.apply("Hello World").join(); // returns either 12 or 10
asyncStepFunction.apply("Hello").join();       // returns either 6 or 4
```

In this example, we create an asynchronous step function that takes the length of the input string and transitions to two different steps in parallel. One of these steps performs an external operation (printing to the console) before returning its result. The final result of applying the step function is non-deterministic and can be either one of the two possible results.

### Merging
Here's an example of creating a step function that branches and then merges:

```java
StepFunctionBuilder<Integer, Integer> lastStep = StepFunctionBuilder.step(
        aggregation -> aggregation.size() == 2,
        (input, aggregation) -> aggregation.values().stream().mapToInt(Integer::intValue).sum()
);

AsyncStepFunction<String, Integer> asyncStepFunction = StepFunctionBuilder.step(String::length)
        .transition(
                step -> true,
                StepFunctionBuilder.<Integer, Integer>step(
                        input -> input + 1
                ).transition(
                        step -> true,
                        lastStep
                )
        ).transition(
                step -> true,
                StepFunctionBuilder.<Integer, Integer>step(
                        input -> input - 1
                ).transition(
                        step -> true,
                        lastStep
                )
        ).async(() -> Executors.newFixedThreadPool(8));
asyncStepFunction.apply("Hello World").join(); // returns 22
asyncStepFunction.apply("Hello").join();       // returns 10
```

In this example, we create an asynchronous step function that takes the length of the input string and transitions to two different steps in parallel. The results of these steps are then aggregated and summed in the final step.

## Using `StepFunction` `addTransition()`


### Simple Usage
Here's an example of creating a simple step function that takes a `String` as input and returns a `Boolean`:

```java
Step<String, Integer> initialStep = new Step<>() {
    @Override
    public boolean isComplete() {
        return true;
    }

    @Override
    public Integer apply(String input) {
        return input.length();
    }
};
Step<Integer, Boolean> finalStep = new Step<>() {
    @Override
    public boolean isComplete() {
        return true;
    }

    @Override
    public String apply(String input) {
        return input > 5;
    }
};
SyncStepFunction<String, Boolean> syncStepFunction = new SyncStepFunction<>(initialStep);
syncStepFunction.addTransition(initialStep, finalStep, input -> true);

syncStepFunction.apply("Hello World"); // returns true
syncStepFunction.apply("Hello");       // returns false
```

In this example, we create a step function that takes the length of the input string and transitions to another step if the length is greater than 5.

Here's an example of creating a simple asynchronous step function that takes a `String` as input and returns a `Boolean`:

```java
Step<String, Integer> initialStep = new Step<>() {
    @Override
    public boolean isComplete() {
        return true;
    }

    @Override
    public Integer apply(String input) {
        return input.length();
    }
};
Step<Integer, Boolean> finalStep = new Step<>() {
    @Override
    public boolean isComplete() {
        return true;
    }

    @Override
    public Boolean apply(Integer input) {
        return input > 5;
    }
};
AsyncStepFunction<String, Boolean> asyncStepFunction = new AsyncStepFunction<>(initialStep);
asyncStepFunction.addTransition(initialStep, finalStep, input -> true);

asyncStepFunction.apply("Hello World").join(); // returns true
asyncStepFunction.apply("Hello").join();       // returns false
```

In this example, we create an asynchronous step function that takes the length of the input string and transitions to another step if the length is greater than 5. The result of applying the step function is a `CompletableFuture<Boolean>`.

### Branching
Here's an example of creating a step function that branches to different steps based on a condition:

```java
Step<String, Integer> initialStep = new Step<>() {
    @Override
    public boolean isComplete() {
        return true;
    }

    @Override
    public Integer apply(String input) {
        return input.length();
    }
};
Step<Integer, Integer> finalStep1 = new Step<>() {
    @Override
    public boolean isComplete() {
        return true;
    }

    @Override
    public Integer apply(Integer input) {
        return input + 1;
    }
};
Step<Integer, Integer> finalStep2 = new Step<>() {
    @Override
    public boolean isComplete() {
        return true;
    }

    @Override
    public Integer apply(Integer input) {
        return input - 1;
    }
};
SyncStepFunction<String, Integer> syncStepFunction = new SyncStepFunction<>(initialStep);
syncStepFunction.addTransition(initialStep, finalStep1, input -> input > 5);
syncStepFunction.addTransition(initialStep, finalStep2, input -> input <= 5);

syncStepFunction.apply("Hello World"); // returns 12
syncStepFunction.apply("Hello");       // returns 4
```

In this example, we create a step function that takes the length of the input string and transitions to one of two different steps based on whether the length is greater than 5 or not.

Here's an example of creating a step function that branches to multiple steps in parallel:

```java
Step<String, Integer> initialStep = new Step<>() {
    @Override
    public boolean isComplete() {
        return true;
    }

    @Override
    public Integer apply(String input) {
        return input.length();
    }
};
Step<Integer, Integer> finalStep1 = new Step<>() {
    @Override
    public boolean isComplete() {
        return true;
    }

    @Override
    public Integer apply(Integer input) {
        System.out.println("Input: " + input);
        return input + 1;
    }
};
Step<Integer, Integer> finalStep2 = new Step<>() {
    @Override
    public boolean isComplete() {
        return true;
    }

    @Override
    public Integer apply(Integer input) {
        return input - 1;
    }
};
AsyncStepFunction<String, Integer> asyncStepFunction = new AsyncStepFunction<>(initialStep);
asyncStepFunction.addTransition(initialStep, finalStep1, input -> input > 5);
asyncStepFunction.addTransition(initialStep, finalStep2, input -> input <= 5);

asyncStepFunction.apply("Hello World").join(); // returns either 12 or 10
asyncStepFunction.apply("Hello").join();       // returns either 6 or 4
```

In this example, we create an asynchronous step function that takes the length of the input string and transitions to two different steps in parallel. One of these steps performs an external operation (printing to the console) before returning its result. The final result of applying the step function is non-deterministic and can be either one of the two possible results.

### Merging
Here's an example of creating a step function that branches and then merges:

```java
Step<String, Integer> firstStep = new Step<>() {
    @Override
    public boolean isComplete() {
        return true;
    }

    @Override
    public Integer apply(String input) {
        return input.length();
    }
};
Step<Integer, Integer> midStep1 = new Step<>() {
    @Override
    public boolean isComplete() {
        return true;
    }

    @Override
    public Integer apply(Integer input) {
        return input + 1;
    }
};
Step<Integer, Integer> midStep2 = new Step<>() {
    @Override
    public boolean isComplete() {
        return true;
    }

    @Override
    public Integer apply(Integer input) {
        return input - 1;
    }
};
Step<Integer, Integer> lastStep = new Step<>() {
    @Override
    public boolean isComplete() {
        return aggregation.size() == 2;
    }

    @Override
    public Integer apply(Integer input) {
        return this.aggregation.values().stream().mapToInt(Integer::intValue).sum();
    }
};
AsyncStepFunction<String, Integer> asyncStepFunction = new AsyncStepFunction<>(initialStep);
asyncStepFunction.addTransition(initialStep, midStep1, input -> true);
asyncStepFunction.addTransition(initialStep, midStep2, input -> true);
asyncStepFunction.addTransition(midStep1, lastStep, input -> true);
asyncStepFunction.addTransition(midStep2, lastStep, input -> true);

asyncStepFunction.apply("Hello World").join(); // returns 22
asyncStepFunction.apply("Hello").join();       // returns 10
```

In this example, we create an asynchronous step function that takes the length of the input string and transitions to two different steps in parallel. The results of these steps are then aggregated and summed in the final step.