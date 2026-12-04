# 08 · Bound parallel tool execution

Three independent lookups can overlap. The model must request them in the same assistant message before a batch exists.

## Follow the data

Each search sleeps for 1.5 seconds to simulate I/O. `invokeAll` submits the batch to a three-worker executor. The returned futures preserve submission order, even when individual calls finish out of order. Java attaches each value to the corresponding tool-call ID after the whole batch completes.

## Build it

1. Make the simulated search take 1.5 seconds. Request independent searches together in the system prompt.
2. Implement a batch executor with a fixed pool of three workers. Submit one job per call, then collect results in submission order.
3. Close the executor at the end of the run and record wall time with a monotonic clock. Compare a three-worker run with a one-worker run.

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/lessons/ParallelTools.java`

The checkpoint uses the following interface.

```java
public static String run(Model model, String task) throws Exception
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
var model = new ScriptedModel(askFor(
        call("s1","search_web",object("query","history")),
        call("s2","search_web",object("query","tools")),
        call("s3","search_web",object("query","memory"))), say("Finished"));
ParallelTools.run(model, "Run three searches");
var results = model.requests.getLast();
check(results.get(3).path("tool_call_id").asText().equals("s1"), "first ID retained after parallel execution");
check(results.get(5).path("content").asText().contains("memory"), "third result belongs to third query");
```

<details><summary>Hint</summary>

Calling `get()` immediately after each `submit()` serializes the work. Submit the full batch before waiting.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
System.out.println(ParallelTools.run(ChatClient.fromEnvironment(), "Search for history, tools and memory in one parallel batch."));
```

Change the pool size from three to one and repeat the offline check. Three simulated 1.5-second lookups take roughly one delay with three workers and three delays with one. Live runs include model latency.

## Stretch exercise

Try five searches in one batch. Predict how many groups the three workers need. Find the place where dependent calls would have to wait for another turn.

[Worked example](../solutions/08-parallel-tools.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch08-parallel-execution.md) · [Next lesson](09-guardrails.md)
