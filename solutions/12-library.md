# Worked example · Package the harness for reuse

Try [lesson 12](../lessons/12-library.md) before reading this listing. A cached assistant function call requests execution again. Try the cache with pure tools such as the converter. A tool with side effects needs its own idempotency policy.

### `src/main/java/dev/harness/library/PromptRegistry.java`

```java
package dev.harness.library;

import java.util.*;

public final class PromptRegistry {
    public record Prompt(String name, int version, String text) {}
    private final Map<String, NavigableMap<Integer,Prompt>> versions = new HashMap<>();

    public void register(String name, int version, String text) {
        var history = versions.computeIfAbsent(name, ignored -> new TreeMap<>());
        if (history.putIfAbsent(version, new Prompt(name, version, text)) != null)
            throw new IllegalArgumentException("Version already registered");
    }

    public Prompt get(String name, int version) {
        var history = versions.get(name);
        if (history == null || !history.containsKey(version)) throw new NoSuchElementException("Unknown prompt version");
        return history.get(version);
    }

    public Prompt latest(String name) {
        if (!versions.containsKey(name)) throw new NoSuchElementException(name);
        return versions.get(name).lastEntry().getValue();
    }
}
```

### `src/main/java/dev/harness/library/Agent.java`

```java
package dev.harness.library;

import dev.harness.core.*;
import java.util.*;
import static dev.harness.core.Json.object;

/** An Agent owns one immutable model configuration and caches model replies only. */
public final class Agent {
    private final Model model;
    private final Tools tools;
    private final PromptRegistry.Prompt prompt;
    private final Map<String,Model.Reply> cache = new HashMap<>();
    private final boolean useCache;
    private long hits, requests, inputTokens, outputTokens;

    public Agent(Model model, Tools tools, PromptRegistry.Prompt prompt, boolean useCache) {
        this.model = model;
        this.tools = tools;
        this.prompt = prompt;
        this.useCache = useCache;
    }

    public String run(String task) throws Exception {
        Model metered = (messages, schemas) -> {
            String key = object("messages", messages, "tools", schemas).toString();
            if (useCache && cache.containsKey(key)) {
                hits++;
                return cache.get(key);
            }
            var reply = model.complete(messages, schemas);
            requests++;
            inputTokens += reply.inputTokens();
            outputTokens += reply.outputTokens();
            if (useCache) cache.put(key, reply);
            return reply;
        };
        return AgentLoop.run(metered, tools, prompt.text(), task);
    }

    public double estimatedCost(double inputUsdPerMillion, double outputUsdPerMillion) {
        return (inputTokens * inputUsdPerMillion + outputTokens * outputUsdPerMillion) / 1_000_000;
    }

    public String stats() {
        return "%s v%d | requests=%d cache_hits=%d input_tokens=%d output_tokens=%d"
                .formatted(prompt.name(), prompt.version(), requests, hits, inputTokens, outputTokens);
    }
}
```

### `src/main/java/dev/harness/lessons/LibraryDemo.java`

```java
package dev.harness.lessons;

import dev.harness.core.*;
import dev.harness.library.*;
import java.util.Map;

public final class LibraryDemo {
    public static String run(Model model, String task) throws Exception {
        var prompts = new PromptRegistry();
        prompts.register("assistant", 1, "Use tools for arithmetic and conversion.");
        var tools = Tools.research();
        tools.add("celsius_to_fahrenheit", "Convert degrees Celsius to Fahrenheit.",
                Tools.schema(Map.of("celsius", "number"), "celsius"),
                args -> Double.toString(args.get("celsius").asDouble() * 9 / 5 + 32));
        var agent = new Agent(model, tools, prompts.get("assistant", 1), true);
        String answer = agent.run(task);
        System.out.println("[first run] " + agent.stats());
        agent.run(task);
        System.out.println("[repeat] " + agent.stats());
        return answer;
    }
}
```

## Explain your implementation

Register prompt version 2 and run a new agent. Use `estimatedCost` with input and output prices per million tokens from your own provider contract.

[Back to the checkpoint](../lessons/12-library.md#check-your-work)
