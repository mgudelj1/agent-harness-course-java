# Starter listing

Create these four files during setup. In later exercises you can switch between two implementations of `Model`. The real client sends the list of messages to the chat endpoint. The fixture records that same list and consumes one scripted reply per request. Its `inputTokens` and `outputTokens` are deliberately fixed for the accounting checkpoint.

### `src/main/java/dev/harness/core/Json.java`

```java
package dev.harness.core;

import com.fasterxml.jackson.databind.*;
import com.fasterxml.jackson.databind.node.*;
import java.util.*;

public final class Json {
    public static final ObjectMapper MAPPER = new ObjectMapper()
            .enable(DeserializationFeature.FAIL_ON_TRAILING_TOKENS);
    private Json() {}

    public static ObjectNode object(Object... pairs) {
        ObjectNode result = MAPPER.createObjectNode();
        for (int i = 0; i < pairs.length; i += 2) {
            result.set((String) pairs[i], MAPPER.valueToTree(pairs[i + 1]));
        }
        return result;
    }

    public static ObjectNode message(String role, String content) {
        return object("role", role, "content", content);
    }

    public static List<JsonNode> history(String system, String task) {
        return new ArrayList<>(List.of(message("system", system), message("user", task)));
    }

    public static JsonNode parseModelJson(String text) throws Exception {
        String unwrapped = text.strip().replaceFirst("^```(?:json)?\\s*", "").replaceFirst("\\s*```$", "");
        return MAPPER.readTree(unwrapped);
    }
}
```

### `src/main/java/dev/harness/core/Model.java`

```java
package dev.harness.core;

import com.fasterxml.jackson.databind.JsonNode;
import java.util.List;

@FunctionalInterface
public interface Model {
    record Reply(JsonNode message, long inputTokens, long outputTokens) {
        public String text() { return message.path("content").asText(""); }
        public JsonNode calls() { return message.path("tool_calls"); }
    }

    Reply complete(List<JsonNode> messages, List<JsonNode> tools) throws Exception;

    default String ask(String instructions, String task) throws Exception {
        return complete(Json.history(instructions, task), List.of()).text();
    }
}
```

### `src/main/java/dev/harness/core/ChatClient.java`

```java
package dev.harness.core;

import com.fasterxml.jackson.databind.JsonNode;
import java.io.IOException;
import java.net.URI;
import java.net.http.*;
import java.time.Duration;
import java.util.List;
import static dev.harness.core.Json.*;

public final class ChatClient implements Model {
    private final HttpClient http = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(10)).build();
    private final URI endpoint;
    private final String model;
    private final String key;
    private final boolean ollama;

    public ChatClient(String baseUrl, String model, String key) {
        this.endpoint = URI.create(baseUrl.replaceAll("/+$", "") + "/chat/completions");
        this.model = model;
        this.key = key;
        this.ollama = "ollama".equals(key) && endpoint.getPort() == 11434;
    }

    public static ChatClient fromEnvironment() {
        var env = System.getenv();
        return new ChatClient(env.getOrDefault("OPENAI_BASE_URL", "http://localhost:11434/v1"),
                env.getOrDefault("OPENAI_MODEL", "gemma4:e4b"), env.getOrDefault("OPENAI_API_KEY", "ollama"));
    }

    @Override public Reply complete(List<JsonNode> messages, List<JsonNode> tools) throws Exception {
        var body = object("model", model, "messages", messages);
        if (!tools.isEmpty()) body.set("tools", MAPPER.valueToTree(tools));
        if (ollama) body.put("reasoning_effort", "none");
        var request = HttpRequest.newBuilder(endpoint).timeout(Duration.ofSeconds(120))
                .header("Content-Type", "application/json").header("Authorization", "Bearer " + key)
                .POST(HttpRequest.BodyPublishers.ofString(body.toString())).build();
        var response = http.send(request, HttpResponse.BodyHandlers.ofString());
        if (response.statusCode() / 100 != 2) {
            throw new IOException("Chat endpoint returned HTTP " + response.statusCode() + ": " + response.body());
        }
        JsonNode data = MAPPER.readTree(response.body());
        var message = data.path("choices").path(0).path("message");
        if (!message.isObject()) throw new IOException("Missing assistant message in chat response");
        var usage = data.path("usage");
        return new Reply(message, usage.path("prompt_tokens").asLong(), usage.path("completion_tokens").asLong());
    }
}
```

### `src/main/java/dev/harness/core/ScriptedModel.java`

```java
package dev.harness.core;

import com.fasterxml.jackson.databind.JsonNode;
import java.util.*;
import static dev.harness.core.Json.*;

public final class ScriptedModel implements Model {
    private final Queue<JsonNode> script;
    public final List<List<JsonNode>> requests = new ArrayList<>();
    public final List<List<JsonNode>> offeredTools = new ArrayList<>();

    public ScriptedModel(JsonNode... replies) {
        this.script = new ArrayDeque<>(List.of(replies));
    }

    @Override public Reply complete(List<JsonNode> messages, List<JsonNode> tools) {
        requests.add(List.copyOf(messages));
        offeredTools.add(List.copyOf(tools));
        if (script.isEmpty()) throw new AssertionError("Unexpected extra model request " + requests.size());
        return new Reply(script.remove(), 10, 5);
    }

    public static JsonNode say(String text) { return message("assistant", text); }

    public static JsonNode call(String id, String name, JsonNode args) {
        return object("id", id, "type", "function",
                "function", object("name", name, "arguments", args.toString()));
    }

    public static JsonNode askFor(JsonNode... calls) {
        return object("role", "assistant", "content", null, "tool_calls", List.of(calls));
    }

    public static void check(boolean condition, String detail) {
        if (!condition) throw new AssertionError(detail);
        System.out.println("PASS: " + detail);
    }
}
```

[Return to setup](setup.md)
