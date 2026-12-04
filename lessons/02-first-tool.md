# 02 · Give the model a calculator

The user asks for an exact calculation. The model can produce a proposed function call, but Java must perform the calculation and return its result.

## Follow the data

Inspect `FirstTool.run` and `Tools.calculator`. The request advertises a function called `calculate` accepting a string called `expression`. The assistant reply can contain a list of calls. Java evaluates each expression and adds one tool message per call ID. The next model request contains the assistant message and all corresponding results.

## Build it

Follow one exchange on paper. The ID in the last row tells the model which expression produced the number.

| Request | Role | What it carries |
| --- | --- | --- |
| First | user | “What is (2 + 3) * 4?” |
| Second | assistant | A call to `calculate`, ID `c1`, arguments `{"expression":"(2 + 3) * 4"}` |
| Second | tool | `tool_call_id: c1`, content `20` |

Both requests include the original task. After the second request the model can use the tool's answer in its final reply.

1. Use the calculator helper linked below. Describe a `calculate` function with a required `expression` string. Put that schema in the tools list.
2. On a reply with calls, append the assistant message first. For each call, parse `function.arguments` as JSON and pass its expression to `Calculator.evaluate`.
3. Append a `tool` message with the result and the exact `tool_call_id`. Send the full history again. Capture malformed expressions as tool errors and cap the number of turns.

Before coding, add the [arithmetic helper](../guide/arithmetic.md) to your project.

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/lessons/FirstTool.java`

The checkpoint uses the following interface.

```java
public static String run(Model model, String task) throws Exception
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
var model = new ScriptedModel(
        askFor(call("calc-1", "calculate", object("expression", "((438 * 12) - 57) / 3"))),
        say("1733"));
FirstTool.run(model, "Calculate the expression");
var result = model.requests.get(1).getLast();
check(result.path("tool_call_id").asText().equals("calc-1"), "the result matches its request");
check(result.path("content").asText().equals("1733"), "Java computed the result");
```

<details><summary>Hint</summary>

The API encodes `function.arguments` as a JSON string inside the enclosing JSON. Parse that string once. Return every requested result before calling the model again.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
System.out.println(FirstTool.run(ChatClient.fromEnvironment(), "Use the calculator for ((438 * 12) - 57) / 3."));
```

Watch for the calculator's printed `1733` before the model gives its final answer. Inspect the expression when the numbers differ.

## Stretch exercise

Change the task to `Calculate (2 + 3) * 4`. Trace where the expression string becomes a number. Try `5 +` to see the tool return an error.

[Worked example](../solutions/02-first-tool.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch02-first-tool.md) · [Next lesson](03-tool-registry.md)
