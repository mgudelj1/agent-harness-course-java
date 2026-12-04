# Worked example · Give the model a calculator

Try [lesson 02](../lessons/02-first-tool.md) before reading this listing. The API encodes `function.arguments` as a JSON string inside the enclosing JSON. Parse that string once. Return every requested result before calling the model again.

### `src/main/java/dev/harness/lessons/FirstTool.java`

```java
package dev.harness.lessons;

import dev.harness.core.*;
import com.fasterxml.jackson.databind.JsonNode;
import java.util.List;
import static dev.harness.core.Json.*;

public final class FirstTool {
    public static String run(Model model, String task) throws Exception {
        var parameters = object("type", "object", "properties", object("expression", object("type", "string")),
                "required", List.of("expression"));
        var schema = object("type", "function", "function", object("name", "calculate",
                "description", "Evaluate +, -, *, / and parentheses.", "parameters", parameters));
        var messages = history("Use calculate for arithmetic.", task);
        for (int turn = 1; turn <= 6; turn++) {
            var reply = model.complete(messages, List.of(schema));
            if (reply.calls().isEmpty()) return reply.text();
            messages.add(reply.message());
            for (var call : reply.calls()) {
                var function = call.path("function");
                String value;
                try {
                    if (!"calculate".equals(function.path("name").asText())) throw new IllegalArgumentException("Unknown tool");
                    JsonNode args = MAPPER.readTree(function.path("arguments").asText());
                    var expression = args.required("expression");
                    if (!expression.isTextual()) throw new IllegalArgumentException("Expected a text expression");
                    value = Calculator.evaluate(expression.asText());
                } catch (Exception e) {
                    value = "ERROR: " + e.getMessage();
                }
                System.out.printf("%s -> %s%n", function, value);
                messages.add(object("role", "tool", "tool_call_id", call.required("id").asText(), "content", value));
            }
        }
        return "(Turn limit reached before a final answer.)";
    }
}
```

## Explain your implementation

Change the task to `Calculate (2 + 3) * 4`. Trace where the expression string becomes a number. Try `5 +` to see the tool return an error.

[Back to the checkpoint](../lessons/02-first-tool.md#check-your-work)
