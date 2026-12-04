# 04 · Compress a long transcript

Every additional tool result increases the history sent to the model. A summary can reduce that history, at the price of an extra request and possible information loss.

## Follow the data

`Context` stores the original task, a rolling summary, and completed steps. A step holds an assistant message plus all of its tool results. When four steps accumulate, `compress` sends the older steps and previous summary to a separate model call. Only after receiving usable text does it discard the old steps. The newest two stay intact.

## Build it

1. Store the system instruction and original task separately from a rolling summary and a list of completed steps.
2. Group each assistant message with all results for its calls. Rebuild the flat API message list at request time.
3. After more than three completed steps, summarize the older ones. Preserve the two most recent steps and replace older history only after the summarizer returns nonempty text.

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/lessons/Context.java`

The checkpoint uses the following interface.

```java
public static String run(Model model, String task) throws Exception
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
var model = new ScriptedModel(
        askFor(call("a", "calculate", object("expression","1+1"))),
        askFor(call("b", "calculate", object("expression","2+2"))),
        askFor(call("c", "calculate", object("expression","3+3"))),
        askFor(call("d", "calculate", object("expression","4+4"))),
        say("Earlier results were 2 and 4."), say("Done"));
Context.run(model, "Calculate four sums");
var last = model.requests.getLast();
check(last.get(1).path("content").asText().equals("Calculate four sums"), "original task retained");
check(last.size() == 7 && last.get(2).toString().contains("2 and 4"), "summary and two intact recent steps");
```

<details><summary>Hint</summary>

Construct the new summary first. Clearing old steps early loses the only copy when a summary request fails.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
System.out.println(Context.run(ChatClient.fromEnvironment(), "In separate turns calculate 12*7, 340/4, 99*3, 10+2, and 5-1. Summarize."));
```

Count summaries. A model that batches several calls together may never cross the threshold. Compare this with the forced sequence in the checkpoint.

## Stretch exercise

Print the size of `context.messages()` before each request. What would break if a cutoff left a tool result without its assistant call?

[Worked example](../solutions/04-context.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch04-context-management.md) · [Next lesson](05-memory.md)
