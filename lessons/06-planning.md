# 06 · Plan, execute, synthesize

How would you answer a question about both a discount and a duration? Splitting the work gives each calculation its own context and makes each intermediate answer visible.

## Follow the data

The first request asks for a JSON array with up to eight subtasks. `plan` accepts a plain or fenced array and falls back to one step if parsing or validation fails. Each subtask gets its own fresh tool loop. A final request receives the original task and labeled results to produce one answer.

## Build it

1. Request a JSON array of concrete subtasks. Reject an empty array, non-string entries, and oversized plans. Fall back to the original task on bad output.
2. Run one fresh, tool-enabled conversation per subtask and save its answer next to its description.
3. Send the original task and collected results to a final synthesis request. Keep the planner and synthesizer tool-free.

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/lessons/Planning.java`

The checkpoint uses the following interfaces.

```text
Planning.plan(String answer, String task) → List<String>
Planning.run(Model model, String task) → String
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
check(Planning.plan("plain text", "original").equals(List.of("original")), "invalid plan falls back");
var model = new ScriptedModel(say("[\"Find the discount\",\"Find the duration\"]"),
        say("45"), say("42 days"), say("45 and 42 days"));
Planning.run(model, "Find the discount and duration");
check(model.requests.size() == 4, "one planner, two workers, one synthesizer");
check(model.requests.getLast().toString().contains("42 days"), "synthesis receives worker results");
```

<details><summary>Hint</summary>

Ask a worker to complete just its assigned subtask. Record labels even when two workers return the same number.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
System.out.println(Planning.run(ChatClient.fromEnvironment(), "Calculate 18% of 250 and the number of days in six weeks."));
```

Count the planner, workers and synthesis requests separately. The expected arithmetic results are 45 and 42 days.

## Stretch exercise

Give the planner a task whose second step needs the first answer. Inspect what the second worker actually receives and decide how you would pass dependencies explicitly.

[Worked example](../solutions/06-planning.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch06-planning.md) · [Next lesson](07-recovery.md)
