# 03 · Dispatch by tool name

Three tools now share one loop. The model chooses a name and arguments. Java decides which implementations exist.

## Follow the data

`Tools.add` stores the schema and handler together under a unique name. `schemas()` exposes the descriptions, and `execute()` checks the name and argument types before running a handler. An unknown tool or invalid argument yields an error the model can read on its next turn. `AgentLoop.run` handles every registered tool the same way.

## Build it

1. Define a handler interface that takes JSON arguments. In `Tools`, keep an ordered map from tool name to its function schema and handler. Reject duplicate names.
2. Extract the repeated tool loop from lesson 02 into `AgentLoop`. Give it a batch executor so later lessons can choose how to run the calls. Match results to calls in order.
3. Register a calculator, a labeled search fixture, and a UTF-8 reader rooted in `examples/`. Create `examples/notes.txt` with the sentence `The workshop starts at 09:30.` Test unknown tools and missing arguments before connecting a model.

The shared API you design here will also be used from lesson 04 onward. Compare your interfaces with the [core listing](../solutions/03-tool-registry.md) before moving on. Each function needs its name, a description and a JSON object schema. The handler receives parsed arguments.

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/core/Tools.java`
- `src/main/java/dev/harness/core/AgentLoop.java`
- `src/main/java/dev/harness/lessons/Registry.java`

The checkpoint uses the following interfaces.

```text
Tools.withFiles(Path root) → Tools
Tools.schemas() → List<JsonNode>
Tools.execute(JsonNode call) → String
AgentLoop.run(Model model, Tools tools, String system, String task) → String
Registry.run(Model model, String task) → String
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
var tools = Tools.withFiles(Path.of("examples"));
check(tools.schemas().size() == 3, "three registered schemas");
check(tools.execute(call("r", "read_file", object("path", "notes.txt"))).contains("09:30"), "read workshop fixture");
check(tools.execute(call("x", "missing", object())).startsWith("ERROR:"), "unknown tool is recoverable");
check(tools.execute(call("y", "calculate", object())).startsWith("ERROR:"), "missing expression rejected");
```

<details><summary>Hint</summary>

Derive the schema list and the dispatch table from the same entries. An exception in one handler should give that call an error result the model can read.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
System.out.println(Registry.run(ChatClient.fromEnvironment(), "Read notes.txt and calculate 15% of 240."));
```

Compare the file contents and calculator output with the model's summary. If you ask for a search, its returned text should visibly identify the fixture.

## Stretch exercise

Add a `word_count` tool with one string parameter and run a task that combines it with `read_file`. Leave the loop untouched.

[Worked example](../solutions/03-tool-registry.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch03-tool-registry.md) · [Next lesson](04-context.md)
