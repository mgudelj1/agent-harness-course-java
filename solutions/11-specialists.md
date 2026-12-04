# Worked example · Use agents as tools

Try [lesson 11](../lessons/11-specialists.md) before reading this listing. Pass notes explicitly to the writer. Two invocations of the same Java model client can still have completely different histories.

### `src/main/java/dev/harness/lessons/Specialists.java`

```java
package dev.harness.lessons;

import dev.harness.core.*;
public final class Specialists {
    public static String run(Model model, String task) throws Exception {
        var delegates = new Tools();
        delegates.stringTool("delegate_to_researcher", "Ask a researcher for notes.", "question", args -> {
            System.out.println("[researcher]");
            return AgentLoop.run(model, Tools.research(), "Gather concise notes. Label simulated sources.",
                    args.get("question").asText());
        });
        delegates.stringTool("delegate_to_writer", "Turn supplied notes into polished prose.", "notes", args -> {
            System.out.println("[writer]");
            return AgentLoop.run(model, new Tools(), "Write one paragraph using only the supplied notes.",
                    args.get("notes").asText());
        });
        return AgentLoop.run(model, delegates, "Delegate research first. Pass the notes to the writer, then return the paragraph.", task);
    }
}
```

## Explain your implementation

Add a fact-checker specialist that receives the notes and proposed paragraph. Which tools, if any, would it need to verify a numerical claim?

[Back to the checkpoint](../lessons/11-specialists.md#check-your-work)
