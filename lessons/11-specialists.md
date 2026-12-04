# 11 · Use agents as tools

The coordinator needs both research and prose. Each specialist receives its own prompt, history, and tool set.

## Follow the data

`delegate_to_researcher` starts a loop that can calculate and perform simulated searches. `delegate_to_writer` starts a separate loop with an empty registry. The coordinator sees the specialists as two ordinary functions. The writer receives only the notes the coordinator passes, so an omission during delegation can affect the final paragraph.

## Build it

1. Register a researcher tool whose handler starts a fresh loop with a research prompt and research tools.
2. Register a writer tool that starts another loop with supplied notes and an empty tool registry.
3. Give the coordinator only the two delegation tools. Verify what crosses the boundary between specialists by inspecting the writer's actual message list.

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/lessons/Specialists.java`

The checkpoint uses the following interface.

```java
public static String run(Model model, String task) throws Exception
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
var model = new ScriptedModel(
        askFor(call("r", "delegate_to_researcher", object("question","Find facts"))), say("Research notes"),
        askFor(call("w", "delegate_to_writer", object("notes","Research notes"))), say("A paragraph"), say("A paragraph"));
Specialists.run(model, "Research and write");
check(model.offeredTools.get(1).size() == 2, "researcher receives research tools");
check(model.offeredTools.get(3).isEmpty(), "writer receives no tools");
check(model.requests.get(3).size() == 2, "writer receives its prompt and supplied notes");
```

<details><summary>Hint</summary>

Pass notes explicitly to the writer. Two invocations of the same Java model client can still have completely different histories.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
System.out.println(Specialists.run(ChatClient.fromEnvironment(), "Research tool calling and write a paragraph for a beginner."));
```

Find the research notes in the coordinator's tool result. Compare them with what the coordinator forwarded to the writer.

## Stretch exercise

Add a fact-checker specialist that receives the notes and proposed paragraph. Which tools, if any, would it need to verify a numerical claim?

[Worked example](../solutions/11-specialists.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch11-multi-agent.md) · [Next lesson](12-library.md)
