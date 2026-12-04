# Worked example · Plan, execute, synthesize

Try [lesson 06](../lessons/06-planning.md) before reading this listing. Ask a worker to complete just its assigned subtask. Record labels even when two workers return the same number.

### `src/main/java/dev/harness/lessons/Planning.java`

```java
package dev.harness.lessons;

import dev.harness.core.*;
import java.util.*;
import static dev.harness.core.Json.*;

public final class Planning {
    public static List<String> plan(String answer, String task) {
        try {
            var plan = parseModelJson(answer);
            if (plan.isArray() && !plan.isEmpty() && plan.size() <= 8) {
                var steps = new ArrayList<String>();
                for (var node : plan) {
                    if (!node.isTextual() || node.asText().isBlank()) return List.of(task);
                    steps.add(node.asText());
                }
                return steps;
            }
        } catch (Exception ignored) { /* A malformed plan falls back to one step. */ }
        return List.of(task);
    }

    public static String run(Model model, String task) throws Exception {
        var steps = plan(model.ask("Split the task into at most eight concrete subtasks. Return a JSON array of strings.", task), task);
        var results = new ArrayList<>();
        for (String step : steps) {
            System.out.println("[subtask] " + step);
            String answer = AgentLoop.run(model, Tools.research(), "Complete this subtask using tools as needed.", step);
            results.add(object("step", step, "answer", answer));
        }
        return model.ask("Combine subtask results into one answer. Label simulated findings.", object("task", task, "results", results).toString());
    }
}
```

## Explain your implementation

Give the planner a task whose second step needs the first answer. Inspect what the second worker actually receives and decide how you would pass dependencies explicitly.

[Back to the checkpoint](../lessons/06-planning.md#check-your-work)
