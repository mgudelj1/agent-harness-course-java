# Worked example · One request

Try [lesson 00](../lessons/00-baseline.md) before reading this listing. The request list belongs inside the method. Moving it to a field changes the lifetime of the conversation.

### `src/main/java/dev/harness/lessons/Baseline.java`

```java
package dev.harness.lessons;

import dev.harness.core.*;
import java.util.List;
import static dev.harness.core.Json.message;

public final class Baseline {
    public static String run(Model model, String task) throws Exception {
        return model.complete(List.of(message("user", task)), List.of()).text();
    }
}
```

## Explain your implementation

Make the follow-up aware of the first question. Which messages must your code retain?

[Back to the checkpoint](../lessons/00-baseline.md#check-your-work)
