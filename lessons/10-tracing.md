# 10 · Read an execution trace

A slow final reply can come from the model, a tool, or a long chain of otherwise fast operations. A trace lets you inspect each step.

## Follow the data

`measure` records the event type, input, output or exception, elapsed milliseconds, timestamp, and error flag. The model wrapper observes completions and the batch wrapper observes individual tools. The `finally` block writes the trace even when a model request fails.

## Build it

1. Wrap both the model call and individual tool execution with a timer. Capture input before the conversation list changes and record an outcome for exceptions as well as successful results.
2. Write the structured timeline to a JSON file in a finally block. Keep distinct event types for model and tool calls.
3. Write a viewer that reads the saved file and prints the event type, duration and status in order. Debug one bad request from its recorded arguments.

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/lessons/Tracing.java`

The checkpoint uses the following interfaces.

```text
Tracing.run(Model model, String task, Path file) → String
Tracing.view(Path file) → void
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
Path file = Files.createTempDirectory("trace-lab").resolve("trace.json");
var model = new ScriptedModel(askFor(call("t", "calculate", object("expression","5 +"))), say("Incomplete"));
Tracing.run(model, "Calculate", file);
var events = MAPPER.readTree(Files.readString(file));
check(events.size() == 3, "model, tool, model recorded");
check(events.get(1).path("is_error").asBoolean(), "failed arithmetic marked in trace");
```

<details><summary>Hint</summary>

Use `System.nanoTime()` for durations and `Instant.now()` for a timestamp. A tool can return an error string without throwing an exception.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
System.out.println(Tracing.run(ChatClient.fromEnvironment(), "Calculate 42*8 and search for tracing.", Path.of("work/trace.json")));
```

Inspect `work/trace.json`. Follow a call ID from a model event into the tool result and the next request. To inspect the saved trace on another run, call `Tracing.view(Path.of("work/trace.json"))` in your main method.

## Stretch exercise

Save one trace before changing the task. Compare the slowest events in both. The trace contains full prompts and results, so use workshop data.

[Worked example](../solutions/10-tracing.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch10-observability.md) · [Next lesson](11-specialists.md)
