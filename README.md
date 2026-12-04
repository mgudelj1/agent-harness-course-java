# Build your own agent harness in Java

A hands-on course for Java developers. Start with one model call and build the code that gives an agent tools, memory, a stopping condition, and a way to ask for human approval. You write the harness in your own Maven project.

**[Start here: set up your Java workspace and run your first check](guide/setup.md)**

You should be comfortable writing a Java method, reading a stack trace, and running Maven. The course introduces the chat and tool-calling protocols as you use them. A JDK 21 installation and Maven 3.9 are enough for every required checkpoint. The first build downloads dependencies. Live experiments use an optional local Ollama server or a compatible hosted chat model.

## How to study

1. Read the opening question and predict the outcome.
2. Implement the chapter's small assignment in your own project. Each chapter lists the method signatures used by its checkpoint.
3. Run the checkpoint. A scripted model makes message ordering, failures, and retry counts repeatable. Lesson 13 also starts a real MCP server.
4. Try the experiment. Open the worked example when you want a hint or a comparison. Keep your implementation if it passes and you can explain it.

Lessons 00–03 build a shared core. Lessons 04–11 each extend that core in a different direction. Lesson 12 packages it for reuse. Lesson 13 connects it to an external process. Lesson 14 is a design review.

## Syllabus

| Lesson | Workshop | What you build or practice |
| --- | --- | --- |
| 00 | [One request](lessons/00-baseline.md) | Send a single chat request |
| 01 | [A loop with a stopping condition](lessons/01-conversation.md) | Keep history and stop the loop |
| 02 | [Give the model a calculator](lessons/02-first-tool.md) | Execute a model-requested calculation |
| 03 | [Dispatch by tool name](lessons/03-tool-registry.md) | Register and dispatch multiple tools |
| 04 | [Compress a long transcript](lessons/04-context.md) | Summarize earlier steps without orphaning calls |
| 05 | [Remember facts between runs](lessons/05-memory.md) | Store, recall, update, and forget facts |
| 06 | [Plan, execute, synthesize](lessons/06-planning.md) | Split a task and combine independent answers |
| 07 | [Recover from tool and answer failures](lessons/07-recovery.md) | Limit failures and revise a draft |
| 08 | [Bound parallel tool execution](lessons/08-parallel-tools.md) | Process tool calls concurrently |
| 09 | [Put approval at the point of action](lessons/09-guardrails.md) | Validate and approve a destructive action |
| 10 | [Read an execution trace](lessons/10-tracing.md) | Reconstruct a run from its events |
| 11 | [Use agents as tools](lessons/11-specialists.md) | Delegate work to a researcher and a writer |
| 12 | [Package the harness for reuse](lessons/12-library.md) | Reuse the loop with versioned prompts and accounting |
| 13 | [Discover tools in another process](lessons/13-mcp.md) | Discover and call tools in another Java process |
| 14 | [From workshop to production](lessons/14-production-roadmap.md) | Review a design against realistic failure scenarios |

## Study aids

- [Glossary](guide/glossary.md)
- [Provider setup](guide/providers.md)
- [Troubleshooting](guide/troubleshooting.md)
- [Worked examples](solutions/README.md)

## Credits

Adapted from Jimin Lee's *Building an Agent Harness*. This edition follows the original sequence with Java 21 exercises, offline checkpoints and Java worked examples. The original copyright notice is included in the repository. [Original Python course](https://github.com/jiminelee/agent-harness-course/tree/c81655f71f2446bf732529c71668de3d9f11d005) · [MIT license](LICENSE)
