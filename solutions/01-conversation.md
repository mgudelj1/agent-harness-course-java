# Worked example · A loop with a stopping condition

Try [lesson 01](../lessons/01-conversation.md) before reading this listing. Use `startsWith` after stripping leading space. Looking for the marker anywhere would stop when the model merely mentions it.

### `src/main/java/dev/harness/lessons/Conversation.java`

```java
package dev.harness.lessons;

import dev.harness.core.*;
import java.util.List;
import static dev.harness.core.Json.*;

public final class Conversation {
    public static String run(Model model, String task) throws Exception {
        var messages = history("Work through the task. Begin your final reply with TASK_COMPLETE.", task);
        for (int turn = 1; turn <= 6; turn++) {
            var reply = model.complete(messages, List.of());
            System.out.printf("[turn %d] %s%n", turn, reply.text());
            if (reply.text().stripLeading().startsWith("TASK_COMPLETE"))
                return reply.text().stripLeading().substring("TASK_COMPLETE".length()).strip();
            messages.add(reply.message());
            messages.add(message("user", "Continue. Use TASK_COMPLETE when finished."));
        }
        return "(Turn limit reached before TASK_COMPLETE.)";
    }
}
```

## Explain your implementation

Change the instruction to request one intermediate turn. Remove the marker instruction for a second run and observe the fallback.

[Back to the checkpoint](../lessons/01-conversation.md#check-your-work)
