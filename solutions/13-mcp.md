# Worked example · Discover tools in another process

Try [lesson 13](../lessons/13-mcp.md) before reading this listing. If inspection fails, debug the classpath, transport, initialization, or server. If inspection passes and the model never asks for a tool, inspect the schemas and the model request.

### `src/main/java/dev/harness/mcp/MathServer.java`

```java
package dev.harness.mcp;

import dev.harness.core.Tools;
import io.modelcontextprotocol.json.McpJsonDefaults;
import io.modelcontextprotocol.server.*;
import io.modelcontextprotocol.spec.McpSchema.*;
import java.math.BigDecimal;
import java.util.Map;
import java.util.function.BinaryOperator;

public final class MathServer {
    private static McpServerFeatures.SyncToolSpecification operation(String name, String description, BinaryOperator<BigDecimal> op) {
        var schema = Tools.schema(Map.of("a","number","b","number"), "a","b");
        var tool = Tool.builder().name(name).description(description)
                .inputSchema(McpJsonDefaults.getMapper(), schema.toString()).build();
        return McpServerFeatures.SyncToolSpecification.builder().tool(tool).callHandler((exchange, request) -> {
            var args = request.arguments();
            if (!(args.get("a") instanceof Number a) || !(args.get("b") instanceof Number b))
                return CallToolResult.builder().isError(true).addTextContent("Supply numbers for a and b").build();
            var value = op.apply(new BigDecimal(a.toString()), new BigDecimal(b.toString()));
            return CallToolResult.builder().addTextContent(value.stripTrailingZeros().toPlainString()).build();
        }).build();
    }

    public static void main(String[] args) {
        var transport = new io.modelcontextprotocol.server.transport.StdioServerTransportProvider(McpJsonDefaults.getMapper());
        McpServer.sync(transport).serverInfo("course-math", "1.0")
                .capabilities(ServerCapabilities.builder().tools(false).build())
                .tools(operation("add", "Add two numbers.", BigDecimal::add),
                       operation("multiply", "Multiply two numbers.", BigDecimal::multiply))
                .build();
        // The SDK reads stdin until the host disconnects. Stdout carries only protocol messages.
    }
}
```

### `src/main/java/dev/harness/mcp/ExternalTools.java`

```java
package dev.harness.mcp;

import com.fasterxml.jackson.core.type.TypeReference;
import dev.harness.core.*;
import io.modelcontextprotocol.client.*;
import io.modelcontextprotocol.client.transport.*;
import io.modelcontextprotocol.json.McpJsonDefaults;
import io.modelcontextprotocol.spec.McpSchema.*;
import java.nio.file.Path;
import java.time.Duration;
import java.util.*;
import static dev.harness.core.Json.*;

public final class ExternalTools {
    private static McpSyncClient open() {
        String java = Path.of(System.getProperty("java.home"), "bin", "java").toString();
        var params = ServerParameters.builder(java)
                .args("-cp", System.getProperty("java.class.path"), MathServer.class.getName()).build();
        var transport = new StdioClientTransport(params, McpJsonDefaults.getMapper());
        return McpClient.sync(transport).requestTimeout(Duration.ofSeconds(15)).build();
    }

    static String format(CallToolResult result) {
        var parts = new ArrayList<String>();
        for (var block : result.content()) {
            if (block instanceof TextContent text) parts.add(text.text());
            else parts.add("[Unsupported content: " + block.type() + "]");
        }
        if (result.structuredContent() != null) parts.add(MAPPER.valueToTree(result.structuredContent()).toString());
        String text = parts.isEmpty() ? "(No content)" : String.join("\n", parts);
        return Boolean.TRUE.equals(result.isError()) ? "ERROR: " + text : text;
    }

    private static Tools discover(McpSyncClient client) {
        var tools = new Tools();
        String cursor = null;
        do {
            var page = client.listTools(cursor);
            for (var tool : page.tools()) {
                tools.add(tool.name(), tool.description(), MAPPER.valueToTree(tool.inputSchema()), args -> {
                    Map<String,Object> arguments = MAPPER.convertValue(args, new TypeReference<>() {});
                    try {
                        return format(client.callTool(new CallToolRequest(tool.name(), arguments)));
                    } catch (RuntimeException e) {
                        throw new Tools.SessionFailure("MCP request failed for " + tool.name(), e);
                    }
                });
            }
            cursor = page.nextCursor();
        } while (cursor != null);
        return tools;
    }

    public static String inspect() {
        try (var client = open()) {
            client.initialize();
            var tools = discover(client);
            tools.schemas().forEach(schema -> System.out.println(schema.toPrettyString()));
            var call = object("function", object("name", "multiply", "arguments", object("a", 6, "b", 7).toString()));
            String result = tools.execute(call);
            if (result.startsWith("ERROR:")) throw new IllegalStateException(result);
            return "multiply(6, 7) = " + result;
        }
    }

    public static String run(Model model, String task) throws Exception {
        try (var client = open()) {
            client.initialize();
            return AgentLoop.run(model, discover(client), "Use the discovered math tools.", task);
        }
    }
}
```

## Explain your implementation

Add a subtraction tool to `MathServer`. Rebuild, run the inspection checkpoint, and check that it appears without changing the host's discovery code.

[Back to the checkpoint](../lessons/13-mcp.md#check-your-work)
