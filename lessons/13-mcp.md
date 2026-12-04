# 13 · Discover tools in another process

A tool can live outside the harness. MCP lets a host discover its schema and send a call to a separate server process.

## Follow the data

`MathServer` registers `add` and `multiply` with the official MCP Java SDK. `ExternalTools` launches it over stdio, initializes a session, and reads all pages of tool descriptions. The adapter converts each input schema into a model function and routes execution back to the server. It preserves text, structured results, and error flags. A protocol failure ends the session.

## Build it

1. Add the MCP SDK dependency shown below. In a separate main class, publish `add` and `multiply` with schemas requiring numeric `a` and `b`. Reserve server stdout for MCP frames.
2. Start the server as a child Java process with the current classpath. Initialize the session, follow every tools/list page, and adapt discovered schemas into the registry.
3. Implement an inspection call before involving a model. Then reuse the loop with the discovered tools. Preserve tool errors, distinguish a broken session from an invalid argument, and close the client.

Add this dependency inside `<dependencies>` in your existing `pom.xml`, then rebuild. Use the synchronous stdio client and server from the [Java SDK documentation](https://java.sdk.modelcontextprotocol.io/v1.1.5/client/).

```xml
<dependency>
  <groupId>io.modelcontextprotocol.sdk</groupId>
  <artifactId>mcp</artifactId>
  <version>1.1.5</version>
</dependency>
```

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/mcp/MathServer.java`
- `src/main/java/dev/harness/mcp/ExternalTools.java`

The checkpoint uses the following interfaces.

```text
MathServer.main(String[] args) → void
ExternalTools.inspect() → String
ExternalTools.run(Model model, String task) → String
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
check(dev.harness.mcp.ExternalTools.inspect().equals("multiply(6, 7) = 42"), "MCP discovery and remote execution");
var model = new ScriptedModel(askFor(call("m", "multiply", object("a",6,"b",7))), say("42"));
dev.harness.mcp.ExternalTools.run(model, "Compute six times seven");
check(model.requests.getLast().getLast().path("content").asText().equals("42"), "server result reached the model");
```

<details><summary>Hint</summary>

If inspection fails, debug the classpath, transport, initialization, or server. If inspection passes and the model never asks for a tool, inspect the schemas and the model request.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
System.out.println(dev.harness.mcp.ExternalTools.run(ChatClient.fromEnvironment(), "Use multiply and add for (6 * 7) + 8."));
```

Start with the model-free inspection check. Then run the expression through your live model. It should request operations that produce 42 and then 50.

## Stretch exercise

Add a subtraction tool to `MathServer`. Rebuild, run the inspection checkpoint, and check that it appears without changing the host's discovery code.

[Worked example](../solutions/13-mcp.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch13-mcp-tools.md) · [Next lesson](14-production-roadmap.md)
