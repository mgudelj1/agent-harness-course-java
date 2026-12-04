# 14 · From workshop to production

A team wants to turn your workshop into a shared service. People will run long tasks, submit files, and return later to inspect the results. Use the lessons you built to answer the following design review.

## Assignment

Write a short design note for this scenario: two users ask the service to update different project memories. One request times out after a tool has done its work. A worker then restarts. Explain what data survives, what is safe to repeat, and what each user can see. Point to a specific method in your workshop wherever the current behavior matters.

| Design question | Inspect in your workshop | Change to sketch |
| --- | --- | --- |
| What can a tool read or change? | The example-directory reader, disposable delete tool and MCP child process | Introduce per-job permissions and bound file, network, CPU and runtime access. |
| What happens when retrieved content gives instructions? | Raw file text or search results entering the conversation | Treat external text as untrusted data and enforce sensitive-action policy in code. |
| Which errors can be retried? | Per-tool failure counters in lesson 07 | Classify validation, transport, rate-limit and authorization errors. Give transient failures deadlines and bounded backoff with jitter. |
| What if a timed-out action already succeeded? | Memory updates, deletion and remote calls | Assign action IDs, persist outcomes and check an ID before repeating a change. |
| Can a worker resume the task? | The difference between durable facts and the in-memory message list | Checkpoint completed steps, pending actions and the last confirmed result. |
| How can you debug one user's run? | Trace and audit files in lessons 09 and 10 | Correlate runs, tool calls and external sessions. Redact sensitive values and set access and retention rules. |
| How can you detect a quality regression? | Offline checkpoints and model-dependent experiments | Maintain representative tasks, grade measurable outcomes, and compare model and prompt versions before release. |
| How much can one user consume? | Turn caps, worker pool, token counters and instance cache | Add per-user budgets, deadlines, queue limits and measured cost estimates. |
| What must stay private between users? | File paths, memory keys, cache keys and logs | Scope storage and caches to identities. Authenticate requests and check access before reading or writing. |
| How will the user cancel or see progress? | Blocking calls and the final printed answer | Stream progress events and make cancellation propagate to workers and tools with defined cleanup. |
| Which pieces would a framework actually replace? | The registry, loop, state model, planner and dispatch logic | Map one framework feature to a concrete class, then compare its guarantees with your requirements. |

## Check your reasoning

- **Restart after a confirmed write.** Name the durable record your restarted worker can consult, and the exact operation it can skip.
- **Two tenants choose the same memory key.** Draw the complete storage key and identify who authorizes access.
- **A provider returns 429 five times.** Show where the retry budget expires and what the user sees.
- **A prompt revision reduces quality.** Identify the recorded version and the evaluation result that would catch the change.
- **A slow MCP tool times out.** Explain how your trace distinguishes a tool-reported failure from a lost connection with an unknown outcome.

## Example answer for one failure

Suppose a remote tool saved a fact, but its response never reached the worker. Before dispatch, persist the tenant, run ID and action ID. Have the tool store the action ID and its result in the same transaction as the update. A retried call with that action ID can return the stored result. On recovery, append the confirmed result to conversation history and mark the checkpoint complete. If the external service offers neither deduplication nor a way to query the outcome, surface the uncertain state and require reconciliation before another write.

For your own design, pick one row in the table, add a failure checkpoint for it, and explain what that check proves. [Original roadmap](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/module14/README.md) · [Return to syllabus](../README.md)
