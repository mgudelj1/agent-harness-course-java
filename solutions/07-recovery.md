# Worked example · Recover from tool and answer failures

Try [lesson 07](../lessons/07-recovery.md) before reading this listing. A bounded critic can still approve a wrong answer. Verify retry behavior using exact tool outcomes, independently from the reviewer's opinion.

### `src/main/java/dev/harness/lessons/Recovery.java`

```java
package dev.harness.lessons;

import dev.harness.core.*;
import com.fasterxml.jackson.databind.JsonNode;
import java.util.*;
import static dev.harness.core.Json.*;

public final class Recovery {
    public static final class Attempts {
        private final Map<String,Integer> failures = new HashMap<>();

        public String execute(Tools tools, JsonNode call) {
            String name = call.at("/function/name").asText();
            if (failures.getOrDefault(name, 0) >= 2) return "ERROR: retry limit reached for " + name;
            String value = tools.execute(call);
            if (value.startsWith("ERROR:")) failures.merge(name, 1, Integer::sum);
            else failures.remove(name);
            return value;
        }
    }

    public static String run(Model model, String task) throws Exception {
        var tools = Tools.research();
        var attempts = new Attempts();
        var messages = history("Use tools. Explain failures and ask for missing information.", task);
        AgentLoop.Batch batch = calls -> {
            var outcomes = new ArrayList<String>();
            calls.forEach(call -> outcomes.add(attempts.execute(tools, call)));
            return outcomes;
        };
        String answer = AgentLoop.run(model, tools, messages, batch, 8);
        for (int round = 0; round < 2; round++) {
            String raw = model.ask("Review the proposed answer. Return JSON with boolean passes and string feedback.",
                    object("task", task, "answer", answer).toString());
            JsonNode verdict;
            try { verdict = parseModelJson(raw); }
            catch (Exception e) { System.out.println("[review] Unreadable verdict"); return answer; }
            if (verdict == null || !verdict.path("passes").isBoolean() || verdict.get("passes").asBoolean()) return answer;
            System.out.println("[review] " + verdict.path("feedback").asText());
            messages.add(message("user", "Revise using this feedback: " + verdict.path("feedback").asText()));
            answer = AgentLoop.run(model, tools, messages, batch, 8);
        }
        return answer;
    }
}
```

## Explain your implementation

Inspect the checkpoint for a repeatable retry sequence. Change the budget to one, then predict whether a later corrected call can execute.

[Back to the checkpoint](../lessons/07-recovery.md#check-your-work)
