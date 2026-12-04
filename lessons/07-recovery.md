# 07 · Recover from tool and answer failures

A broken expression can lead to repeated tool calls. An apparently successful calculation can also lead to a poor final answer. These failures have different evidence.

## Follow the data

`Attempts` counts consecutive errors per tool name. Two failures close that tool for the remaining run. A success before the limit clears its count. A separate model request reviews the task and draft answer and returns a JSON verdict. Feedback can trigger up to two revisions while the attempt counts remain in force.

## Build it

1. Track consecutive failures per tool. Reset a tool's count on success, block it at two failures, and still return a result for each blocked call.
2. After the loop produces an answer, ask a fresh critic for JSON with a boolean `passes` and text `feedback`.
3. On a negative verdict append feedback to the original history and attempt a revision. Share the failure tracker across revisions and cap review rounds at two.

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/lessons/Recovery.java`

The checkpoint uses the following interfaces.

```text
new Recovery.Attempts()
Attempts.execute(Tools tools, JsonNode call) → String
Recovery.run(Model model, String task) → String
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
var attempts = new Recovery.Attempts();
var tools = Tools.calculator();
var bad = call("bad", "calculate", object("expression","5 +"));
attempts.execute(tools, bad);
attempts.execute(tools, bad);
check(attempts.execute(tools, bad).contains("retry limit"), "third execution blocked");
var model = new ScriptedModel(say("Draft"), say("{\"passes\":false,\"feedback\":\"Give the unit\"}"),
        say("42 days"), say("{\"passes\":true}"));
check(Recovery.run(model, "Give the duration").equals("42 days"), "critic feedback produced a revision");
```

<details><summary>Hint</summary>

A bounded critic can still approve a wrong answer. Verify retry behavior using exact tool outcomes, independently from the reviewer's opinion.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
System.out.println(Recovery.run(ChatClient.fromEnvironment(), "Calculate '5 +' exactly as given. Explain the outcome."));
```

Try the deliberately incomplete expression. Compare the model's response to a tool error with the critic's response to an incomplete answer.

## Stretch exercise

Use the checkpoint for a repeatable retry sequence. Change the budget to one, then predict whether a later corrected call can execute.

[Worked example](../solutions/07-recovery.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch07-error-recovery.md) · [Next lesson](08-parallel-tools.md)
