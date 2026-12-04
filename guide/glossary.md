# Glossary

| Term | Meaning in this course | See |
| --- | --- | --- |
| Harness | The Java code that decides what to send to a model, which actions can run, and when a task ends. | [00](../lessons/00-baseline.md) |
| Turn | One model request and its reply. A turn can request multiple tools. | [01](../lessons/01-conversation.md) |
| Message history | The ordered role-tagged messages sent with the next request. | [01](../lessons/01-conversation.md) |
| Tool schema | The name, description, and input shape advertised to the model. | [02](../lessons/02-first-tool.md) |
| Tool-call ID | The provider's identifier connecting a requested function call to its result. | [02](../lessons/02-first-tool.md) |
| Registry | A mapping from a tool name to its schema and executable handler. | [03](../lessons/03-tool-registry.md) |
| Context window | The model's finite input and output token budget for a request. | [04](../lessons/04-context.md) |
| Persistent memory | Selected facts written to storage for later runs. | [05](../lessons/05-memory.md) |
| Synthesis | Combining subtask results into an answer to the original question. | [06](../lessons/06-planning.md) |
| Critic | A separate model request that reviews a proposed answer. | [07](../lessons/07-recovery.md) |
| Concurrency limit | A bound on simultaneous work. A separate rate limit can bound work per unit of time. | [08](../lessons/08-parallel-tools.md) |
| Audit event | A record of a sensitive request or outcome. | [09](../lessons/09-guardrails.md) |
| Trace | Ordered events with inputs, outputs, and durations for one run. | [10](../lessons/10-tracing.md) |
| Specialist | A delegated agent with its own instructions, history, and available tools. | [11](../lessons/11-specialists.md) |
| Token usage | Input and output units reported by the model provider. | [12](../lessons/12-library.md) |
| MCP | Model Context Protocol, used here to discover and call tools in a local Java subprocess. | [13](../lessons/13-mcp.md) |

[Return to syllabus](../README.md)
