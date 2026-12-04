# 09 · Put approval at the point of action

This lesson creates a fresh scratch directory with a disposable `demo.txt`. It asks a human before deleting that file.

## Follow the data

Trace one `delete_file` request. The batch wrapper records it, `Tools.execute` checks the arguments, and the handler verifies a simple filename and a regular file. Only a terminal response of `y` authorizes deletion. The wrapper records the outcome in `audit.jsonl` inside the chosen data directory, including denials and validation errors.

## Build it

1. Create a fresh directory and a disposable `demo.txt` for each run. Restrict the deletion tool to simple .txt filenames and regular files inside that directory.
2. Before invoking a sensitive tool, append a request event to the audit file. Prompt for approval only after argument and path validation. Default to denial for empty input or EOF.
3. Append a second event with the actual outcome, including validation failure or denial. Feed the outcome back to the model as a tool message.

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/lessons/Guardrails.java`

The checkpoint uses the following interface.

```java
public static String run(Model model, String task, Path data, BufferedReader input) throws Exception
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
Path dir = Files.createTempDirectory("approval-lab");
var model = new ScriptedModel(askFor(call("d", "delete_file", object("path", "demo.txt"))), say("Denied"));
Guardrails.run(model, "Delete demo.txt", dir, new BufferedReader(new StringReader("n\n")));
check(Files.readString(dir.resolve("audit.jsonl")).contains("DENIED"), "audit captured denial");
try (var files = Files.walk(dir)) {
    check(files.anyMatch(p -> p.endsWith("demo.txt")), "disposable file still exists");
}
```

<details><summary>Hint</summary>

Keep approval inside the handler at the point where Java could delete the file. A model reply saying the user approved is just another string.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
System.out.println(Guardrails.run(ChatClient.fromEnvironment(), "Delete demo.txt", Path.of("work"), new BufferedReader(new InputStreamReader(System.in))));
```

Enter `n` first. Rerun and enter `y` for a new disposable file. Inspect `work/audit.jsonl` and the scratch directories after each run.

## Stretch exercise

Ask for `../demo.txt`. If the model submits it, check that validation returns an error before a confirmation prompt is displayed.

[Worked example](../solutions/09-guardrails.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch09-guardrails.md) · [Next lesson](10-tracing.md)
