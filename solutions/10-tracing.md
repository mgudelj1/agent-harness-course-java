# Worked example · Read an execution trace

Try [lesson 10](../lessons/10-tracing.md) before reading this listing. Use `System.nanoTime()` for durations and `Instant.now()` for a timestamp. A tool can return an error string without throwing an exception.

### `src/main/java/dev/harness/lessons/Tracing.java`

```java
package dev.harness.lessons;

import dev.harness.core.*;
import com.fasterxml.jackson.databind.JsonNode;
import java.nio.file.*;
import java.time.Instant;
import java.util.*;
import static dev.harness.core.Json.*;

public final class Tracing {
    @FunctionalInterface interface Operation<T> { T run() throws Exception; }
    private final List<JsonNode> events = new ArrayList<>();

    private <T> T measure(String type, Object input, Operation<T> action) throws Exception {
        long start = System.nanoTime();
        var event = object("step", events.size() + 1, "type", type, "time", Instant.now().toString(), "input", input);
        try {
            T result = action.run();
            event.set("output", MAPPER.valueToTree(result));
            event.put("is_error", result instanceof String text && text.startsWith("ERROR:"));
            return result;
        } catch (Exception e) {
            event.put("is_error", true).put("error", e.toString());
            throw e;
        } finally {
            event.put("duration_ms", (System.nanoTime() - start) / 1_000_000);
            events.add(event);
        }
    }

    public static void view(Path file) throws Exception {
        for (var event : MAPPER.readTree(Files.readString(file))) {
            System.out.printf("%2d  %-10s %6d ms  %s%n", event.path("step").asInt(), event.path("type").asText(),
                    event.path("duration_ms").asLong(), event.path("is_error").asBoolean() ? "ERROR" : "OK");
        }
    }

    public static String run(Model model, String task, Path file) throws Exception {
        var trace = new Tracing();
        var tools = Tools.research();
        Model observed = (messages, schemas) -> trace.measure("llm_call", object("messages", messages, "tools", schemas),
                () -> model.complete(messages, schemas));
        try {
            return AgentLoop.run(observed, tools, history("Use tools and summarize the results.", task), calls -> {
                List<String> results = new ArrayList<>();
                for (var call : calls) results.add(trace.measure("tool_call", call, () -> tools.execute(call)));
                return results;
            }, 8);
        } finally {
            Files.createDirectories(file.toAbsolutePath().getParent());
            Files.writeString(file, MAPPER.writerWithDefaultPrettyPrinter().writeValueAsString(trace.events));
            view(file);
        }
    }
}
```

## Explain your implementation

Save one trace before changing the task. Compare the slowest events in both. The trace contains full prompts and results, so use workshop data.

[Back to the checkpoint](../lessons/10-tracing.md#check-your-work)
