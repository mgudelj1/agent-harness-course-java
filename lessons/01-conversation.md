# 01 · A loop with a stopping condition

A chatbot endpoint returns one reply per request. A harness can give it another turn by resending the conversation.

## Follow the data

Follow the `messages` list through the loop. Each unfinished reply becomes an assistant message and the harness appends a user nudge. The next request includes both. A reply starting with `TASK_COMPLETE` ends the loop. The six-turn budget also ends a run when the marker never arrives.

## Build it

1. Start `history(system, task)` with a rule that a final answer begins with `TASK_COMPLETE`.
2. Call the model at most six times. On a completed reply, remove the marker and return the remaining text.
3. For an unfinished reply, append the assistant message and a short user nudge. Send that same history on the next turn. Write a fallback for an exhausted budget.

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/lessons/Conversation.java`

The checkpoint uses the following interface.

```java
public static String run(Model model, String task) throws Exception
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
var model = new ScriptedModel(say("I need one more step."), say("TASK_COMPLETE Six."));
String answer = Conversation.run(model, "What is three plus three?");
check(answer.equals("Six."), "return the final text without its marker");
check(model.requests.get(1).size() == 4, "system, task, earlier reply, nudge");
```

<details><summary>Hint</summary>

Use `startsWith` after stripping leading space. Looking for the marker anywhere would stop when the model merely mentions it.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
System.out.println(Conversation.run(ChatClient.fromEnvironment(), "Give three reasons a loop needs a limit."));
```

Run the three-bullet task twice. Compare how often the model elects to finish on its first turn.

## Stretch exercise

Change the instruction to request one intermediate turn. Remove the marker instruction for a second run and observe the fallback.

[Worked example](../solutions/01-conversation.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch01-agent-loop.md) · [Next lesson](02-first-tool.md)
