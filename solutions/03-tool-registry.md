# Worked example · Dispatch by tool name

Try [lesson 03](../lessons/03-tool-registry.md) before reading this listing. Derive the schema list and the dispatch table from the same entries. An exception in one handler should give that call an error result the model can read.

### `src/main/java/dev/harness/core/Tools.java`

```java
package dev.harness.core;

import com.fasterxml.jackson.databind.JsonNode;
import java.nio.file.*;
import java.util.*;
import static dev.harness.core.Json.*;

public final class Tools {
    public static final class SessionFailure extends RuntimeException {
        public SessionFailure(String message, Throwable cause) { super(message, cause); }
    }
    @FunctionalInterface public interface Handler { String run(JsonNode args) throws Exception; }
    private record Entry(JsonNode schema, Handler handler) {}
    private final Map<String, Entry> entries = new LinkedHashMap<>();

    public void add(String name, String description, JsonNode schema, Handler handler) {
        var function = object("name", name, "description", description, "parameters", schema);
        if (entries.putIfAbsent(name, new Entry(object("type", "function", "function", function), handler)) != null)
            throw new IllegalArgumentException("Duplicate tool " + name);
    }

    public static JsonNode schema(Map<String,String> types, String... required) {
        var properties = object();
        types.forEach((name, type) -> properties.set(name, object("type", type)));
        return object("type", "object", "properties", properties, "required", List.of(required), "additionalProperties", false);
    }

    public void stringTool(String name, String description, String field, Handler handler) {
        add(name, description, schema(Map.of(field, "string"), field), handler);
    }

    public List<JsonNode> schemas() { return entries.values().stream().map(Entry::schema).toList(); }

    public String execute(JsonNode call) {
        var function = call.path("function");
        String name = function.path("name").asText();
        try {
            var entry = entries.get(name);
            if (entry == null) throw new IllegalArgumentException("Unknown tool " + name);
            JsonNode args = MAPPER.readTree(function.path("arguments").asText());
            if (args == null || !args.isObject()) throw new IllegalArgumentException("Expected a JSON object");
            var schema = entry.schema().at("/function/parameters");
            for (var field : schema.path("required")) {
                if (!args.hasNonNull(field.asText())) throw new IllegalArgumentException("Missing " + field.asText());
            }
            for (var arg : args.properties()) {
                var property = schema.path("properties").get(arg.getKey());
                if (property == null && !schema.path("additionalProperties").asBoolean(true))
                    throw new IllegalArgumentException("Unexpected argument " + arg.getKey());
                if (property == null) continue;
                String type = property.path("type").asText();
                if (type.equals("string") && !arg.getValue().isTextual() || type.equals("number") && !arg.getValue().isNumber())
                    throw new IllegalArgumentException("Expected " + type + " for " + arg.getKey());
            }
            return entry.handler().run(args);
        } catch (SessionFailure e) {
            throw e;
        } catch (Exception e) {
            if (e instanceof InterruptedException) Thread.currentThread().interrupt();
            return "ERROR: " + name + ": " + e.getMessage();
        }
    }

    public static Tools calculator() {
        var tools = new Tools();
        tools.stringTool("calculate", "Arithmetic with decimals, +, -, *, / and parentheses.", "expression",
                args -> Calculator.evaluate(args.get("expression").asText()));
        return tools;
    }

    public static Tools research() {
        var tools = calculator();
        tools.stringTool("search_web", "Simulated search. Returns a labeled fixture.", "query",
                args -> "[STUB RESULT] Example search for " + args.get("query").asText());
        return tools;
    }

    public static Tools withFiles(Path root) {
        var tools = research();
        tools.stringTool("read_file", "Read a UTF-8 file from examples/ by relative name.", "path", args -> {
            Path base = root.toRealPath();
            Path target = base.resolve(args.get("path").asText()).toRealPath();
            if (!target.startsWith(base) || !Files.isRegularFile(target) || Files.size(target) > 65536)
                throw new IllegalArgumentException("Expected a small file inside examples/");
            return Files.readString(target);
        });
        return tools;
    }
}
```

### `src/main/java/dev/harness/core/AgentLoop.java`

```java
package dev.harness.core;

import com.fasterxml.jackson.databind.JsonNode;
import java.util.*;
import static dev.harness.core.Json.*;

public final class AgentLoop {
    private AgentLoop() {}
    @FunctionalInterface public interface Batch { List<String> execute(JsonNode calls) throws Exception; }

    public static List<String> sequential(Tools tools, JsonNode calls) {
        List<String> results = new ArrayList<>();
        calls.forEach(call -> results.add(tools.execute(call)));
        return results;
    }

    public static JsonNode result(JsonNode call, String text) {
        return object("role", "tool", "tool_call_id", call.required("id").asText(), "content", text);
    }

    public static String run(Model model, Tools tools, String system, String task) throws Exception {
        return run(model, tools, history(system, task), calls -> sequential(tools, calls), 8);
    }

    public static String run(Model model, Tools tools, List<JsonNode> messages, Batch batch, int maxTurns) throws Exception {
        for (int turn = 1; turn <= maxTurns; turn++) {
            var reply = model.complete(messages, tools.schemas());
            System.out.printf("[turn %d] %d messages, %d tool calls%n", turn, messages.size(), reply.calls().size());
            messages.add(reply.message());
            if (reply.calls().isEmpty()) return reply.text();
            var results = batch.execute(reply.calls());
            for (int i = 0; i < reply.calls().size(); i++) {
                var call = reply.calls().get(i);
                System.out.printf("  %s -> %s%n", call.at("/function/name").asText(), results.get(i));
                messages.add(result(call, results.get(i)));
            }
        }
        return "(Turn limit reached before a final answer.)";
    }
}
```

### `src/main/java/dev/harness/lessons/Registry.java`

```java
package dev.harness.lessons;

import dev.harness.core.*;
import java.nio.file.Path;

public final class Registry {
    public static String run(Model model, String task) throws Exception {
        var tools = Tools.withFiles(Path.of("examples"));
        return AgentLoop.run(model, tools, "Use the available tools. Identify simulated search results.", task);
    }
}
```

## Explain your implementation

Add a `word_count` tool with one string parameter and run a task that combines it with `read_file`. Leave the loop untouched.

[Back to the checkpoint](../lessons/03-tool-registry.md#check-your-work)
