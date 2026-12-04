# Worked example · Put approval at the point of action

Try [lesson 09](../lessons/09-guardrails.md) before reading this listing. Keep approval inside the handler at the point where Java could delete the file. A model reply saying the user approved is just another string.

### `src/main/java/dev/harness/lessons/Guardrails.java`

```java
package dev.harness.lessons;

import dev.harness.core.*;
import com.fasterxml.jackson.databind.JsonNode;
import java.io.*;
import java.nio.file.*;
import java.time.Instant;
import java.util.*;
import static dev.harness.core.Json.*;

public final class Guardrails {
    public static String run(Model model, String task, Path data, BufferedReader input) throws Exception {
        Files.createDirectories(data);
        Path scratch = Files.createTempDirectory(data, "scratch-").toRealPath();
        Files.writeString(scratch.resolve("demo.txt"), "A disposable workshop file.\n");
        var tools = Tools.research();
        tools.stringTool("delete_file", "Delete a file in this lesson's scratch directory.", "path", args -> {
            String name = args.get("path").asText();
            if (!name.matches("[a-zA-Z0-9_-]+\\.txt")) throw new IllegalArgumentException("Expected a simple .txt filename");
            Path target = scratch.resolve(name);
            if (!Files.isRegularFile(target, LinkOption.NOFOLLOW_LINKS)) throw new IOException("Missing scratch file");
            System.out.printf("Delete %s? [y/N] ", target);
            System.out.flush();
            if (!"y".equalsIgnoreCase(Objects.toString(input.readLine(), "").strip())) return "DENIED by user";
            Files.delete(target);
            return "Deleted " + name;
        });
        var history = history("Use the appropriate tool. Respect a denied action and report its outcome.", task);
        Path audit = data.resolve("audit.jsonl");
        return AgentLoop.run(model, tools, history, calls -> {
            var results = new ArrayList<String>();
            for (JsonNode call : calls) {
                boolean sensitive = call.at("/function/name").asText().equals("delete_file");
                if (sensitive) log(audit, call, "requested");
                String result = tools.execute(call);
                if (sensitive) log(audit, call, result);
                results.add(result);
            }
            return results;
        }, 8);
    }

    private static void log(Path audit, JsonNode call, String outcome) throws IOException {
        var event = object("time", Instant.now().toString(), "call", call, "outcome", outcome);
        Files.writeString(audit, event + "\n", StandardOpenOption.CREATE, StandardOpenOption.APPEND);
    }
}
```

## Explain your implementation

Ask for `../demo.txt`. If the model submits it, check that validation returns an error before a confirmation prompt is displayed.

[Back to the checkpoint](../lessons/09-guardrails.md#check-your-work)
