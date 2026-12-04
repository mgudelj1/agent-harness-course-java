# 00 · One request

Ask “What is the capital of France?” and then “What did I just ask?” If both calls use the same Java client, what information does the second request carry?

## Follow the data

In `Baseline.run`, each invocation constructs a fresh list holding one user message and passes an empty tool list to `Model.complete`. The same Java client sends both requests. Only the messages passed to its second invocation are available to answer the follow-up.

## Build it

1. Take a `Model` and a user question. Build a list with exactly one message whose role is `user`.
2. Pass an empty schema list to `complete`. Return the text from the reply.
3. Call your method twice with the same model instance. Before checking the captured requests, predict how many messages each contains.

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/lessons/Baseline.java`

Start with this class and replace the exception with your implementation. Add `import dev.harness.lessons.*;` to `Workshop.java` so your driver can call it.

```java
package dev.harness.lessons;

import dev.harness.core.Model;
import java.util.List;
import static dev.harness.core.Json.message;

public final class Baseline {
    public static String run(Model model, String task) throws Exception {
        throw new UnsupportedOperationException("Build the single-message request here");
    }
}
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
var model = new ScriptedModel(say("Paris"), say("I have no earlier question."));
Baseline.run(model, "What is the capital of France?");
Baseline.run(model, "What did I just ask?");
check(model.requests.size() == 2, "two questions made two requests");
check(model.requests.get(1).size() == 1, "the second request contains only the new question");
check(model.offeredTools.getFirst().isEmpty(), "baseline offers zero tools");
```

<details><summary>Hint</summary>

The request list belongs inside the method. Moving it to a field changes the lifetime of the conversation.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
System.out.println(Baseline.run(ChatClient.fromEnvironment(), "What is 384712 * 9931?"));
```

Compare the model's answer with `384712L * 9931L`, which evaluates to `3820574872` in Java. The long literal matters because this product exceeds the range of an `int`. Even if the model gives the right answer, check what evidence in your program shows whether a calculator ran.

## Stretch exercise

Make the follow-up aware of the first question. Which messages must your code retain?

[Worked example](../solutions/00-baseline.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch00-no-harness.md) · [Next lesson](01-conversation.md)
