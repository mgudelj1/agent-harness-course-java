# Worked example · Bound parallel tool execution

Try [lesson 08](../lessons/08-parallel-tools.md) before reading this listing. Calling `get()` immediately after each `submit()` serializes the work. Submit the full batch before waiting.

### `src/main/java/dev/harness/lessons/ParallelTools.java`

```java
package dev.harness.lessons;

import dev.harness.core.*;
import java.util.*;
import java.util.concurrent.*;
import static dev.harness.core.Json.*;

public final class ParallelTools {
    public static String run(Model model, String task) throws Exception {
        var tools = Tools.calculator();
        tools.stringTool("search_web", "Simulated search with a delay.", "query", args -> {
            Thread.sleep(1500);
            return "[STUB RESULT] Example search for " + args.get("query").asText();
        });
        long start = System.nanoTime();
        try (var pool = Executors.newFixedThreadPool(3)) {
            var messages = history("Request independent tools together in one assistant turn.", task);
            return AgentLoop.run(model, tools, messages, calls -> {
                List<Callable<String>> jobs = new ArrayList<>();
                calls.forEach(call -> jobs.add(() -> tools.execute(call)));
                List<String> results = new ArrayList<>();
                for (var future : pool.invokeAll(jobs)) results.add(future.get());
                return results;
            }, 6);
        } finally {
            System.out.printf("Wall time: %.2f seconds%n", (System.nanoTime() - start) / 1e9);
        }
    }
}
```

## Explain your implementation

Try five searches in one batch. Predict how many groups the three workers need. Find the place where dependent calls would have to wait for another turn.

[Back to the checkpoint](../lessons/08-parallel-tools.md#check-your-work)
