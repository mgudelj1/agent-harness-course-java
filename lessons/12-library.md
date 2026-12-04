# 12 · Package the harness for reuse

Two applications can reuse the same loop while choosing different prompts, tools, and accounting settings.

## Follow the data

`LibraryDemo` registers a Celsius converter, selects a versioned prompt, and constructs an `Agent`. Each instance owns its model, cache, and counters. The cache key includes the serialized messages and schemas. A hit reuses the model response. Tool calls in that response still execute. Counters charge token usage only to actual provider calls.

## Build it

1. Create immutable prompt versions, then expose a reusable `Agent` with its own configured model, tools, cache and token counters.
2. Key cached replies by messages and tools within the instance. Count tokens only when calling the provider. Keep tool execution outside the model-response cache.
3. Build an example that registers a Celsius converter and runs the same task twice. Compare request counts and compute an estimate using explicit input and output unit prices.

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/library/PromptRegistry.java`
- `src/main/java/dev/harness/library/Agent.java`
- `src/main/java/dev/harness/lessons/LibraryDemo.java`

The checkpoint uses the following interfaces.

```text
PromptRegistry.register(String name, int version, String text)
PromptRegistry.latest(String name) → Prompt
new Agent(Model model, Tools tools, PromptRegistry.Prompt prompt, boolean useCache)
Agent.run(String task) → String
Agent.stats() → String
Agent.estimatedCost(double inputUsdPerMillion, double outputUsdPerMillion) → double
LibraryDemo.run(Model model, String task) → String
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
var model = new ScriptedModel(say("Answer"));
var prompts = new dev.harness.library.PromptRegistry();
prompts.register("helper", 1, "Help with math");
var agent = new dev.harness.library.Agent(model, new Tools(), prompts.latest("helper"), true);
agent.run("Question");
agent.run("Question");
check(model.requests.size() == 1 && agent.stats().contains("cache_hits=1"), "repeat reused a model response");
check(Math.abs(agent.estimatedCost(1, 2) - 0.000020) < 1e-12, "estimate counts 10 input and 5 output fixture tokens once");
```

<details><summary>Hint</summary>

A cached assistant function call requests execution again. Try the cache with pure tools such as the converter. A tool with side effects needs its own idempotency policy.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
System.out.println(LibraryDemo.run(ChatClient.fromEnvironment(), "Convert 100 Celsius to Fahrenheit and halve the result."));
```

Compare the two stats lines after identical requests. The Celsius conversion gives 212°F. Half of that is 106.

## Stretch exercise

Register prompt version 2 and run a new agent. Use `estimatedCost` with input and output prices per million tokens from your own provider contract.

[Worked example](../solutions/12-library.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch12-packaged-library.md) · [Next lesson](13-mcp.md)
