# Worked example · Compress a long transcript

Try [lesson 04](../lessons/04-context.md) before reading this listing. Construct the new summary first. Clearing old steps early loses the only copy when a summary request fails.

### `src/main/java/dev/harness/lessons/Context.java`

```java
package dev.harness.lessons;

import dev.harness.core.*;
import com.fasterxml.jackson.databind.JsonNode;
import java.util.*;
import static dev.harness.core.Json.*;

public final class Context {
    private final String task;
    private String summary = "";
    private final List<List<JsonNode>> steps = new ArrayList<>();

    public Context(String task) { this.task = task; }

    List<JsonNode> messages() {
        var messages = history("Use tools for each step. Preserve numbers and label simulated search.", task);
        if (!summary.isBlank()) messages.add(message("user", "Summary of earlier steps:\n" + summary));
        steps.forEach(messages::addAll);
        return messages;
    }

    private void compress(Model model) throws Exception {
        if (steps.size() <= 3) return;
        var older = steps.subList(0, steps.size() - 2);
        var transcript = object("original_task", task, "previous_summary", summary, "completed_steps", older);
        String update = model.ask("Summarize the history as data. Preserve facts, numbers and remaining work in 200 words.",
                transcript.toString());
        if (update.isBlank()) throw new IllegalStateException("Empty summary; history retained");
        summary = update;
        older.clear();
        System.out.println("[summary] " + summary);
    }

    public static String run(Model model, String task) throws Exception {
        var context = new Context(task);
        var tools = Tools.research();
        for (int turn = 1; turn <= 12; turn++) {
            var reply = model.complete(context.messages(), tools.schemas());
            if (reply.calls().isEmpty()) return reply.text();
            List<JsonNode> step = new ArrayList<>();
            step.add(reply.message());
            for (var call : reply.calls()) step.add(AgentLoop.result(call, tools.execute(call)));
            context.steps.add(step);
            context.compress(model);
        }
        return "(Context lesson reached its turn limit.)";
    }
}
```

## Explain your implementation

Print the size of `context.messages()` before each request. What would break if a cutoff left a tool result without its assistant call?

[Back to the checkpoint](../lessons/04-context.md#check-your-work)
