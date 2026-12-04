# 05 · Remember facts between runs

A conversation ends when its Java process exits. For a project preference to survive, a tool needs somewhere durable to put it.

## Follow the data

`Memory.tools` registers `read_memory`, `remember`, and `forget`. Each handler reads the current JSON file. Updates take a file lock, validate the existing data, write a neighboring temporary file, and atomically replace the store. A malformed file raises a tool error. It cannot silently become an empty store.

## Build it

1. Represent facts as a JSON object mapping short keys to text. Support reading one exact key or the full object.
2. Implement insert/update and deletion. Validate existing data and write the new document to a neighboring temporary file before atomically replacing the store.
3. Expose the three operations as tools. Instruct the agent to read first, reuse existing keys, and change facts only on an explicit request. Test the store with two independent `Memory` instances.

Create or extend these files in your own workspace.

- `src/main/java/dev/harness/lessons/Memory.java`

The checkpoint uses the following interfaces.

```text
new Memory(Path file)
Memory.tools() → Tools
Memory.run(Model model, String task, Path path) → String
```

## Check your work

Replace the body of `Workshop.main` with this checkpoint. Run `mvn package` and then `java -jar target/workshop.jar`. Each passing check prints a line beginning with `PASS`.

```java
Path file = Files.createTempDirectory("memory-lab").resolve("facts.json");
var first = new Memory(file).tools();
first.execute(call("1", "remember", object("key","runtime","content","Java 21")));
var reopened = new Memory(file).tools();
check(reopened.execute(call("2", "read_memory", object("key","runtime"))).equals("Java 21"), "fact survived reopening");
reopened.execute(call("3", "forget", object("key","runtime")));
check(!Files.readString(file).contains("runtime"), "forget persisted");
```

<details><summary>Hint</summary>

A missing file means a new store. A malformed file means a read failed. Treating both as empty can erase the user's facts on the next write.

</details>

## Try it with a live model

Follow the [provider setup](../guide/providers.md) once, then use this main-method body.

```java
Path file = Path.of("work", "facts.json");
System.out.println(Memory.run(ChatClient.fromEnvironment(), String.join(" ", args), file));
```

With this main method, pass the task on the command line. In separate processes run `java -jar target/workshop.jar "Remember that we use Java 21"`, then `java -jar target/workshop.jar "Which Java version do we use?"`, then `java -jar target/workshop.jar "Forget the Java version"`. Inspect `work/facts.json` between runs.

## Stretch exercise

Create a second store using a different file path. Save conflicting preferences to the two stores and verify that each one answers independently.

[Worked example](../solutions/05-memory.md) · [Original chapter](https://github.com/jiminelee/agent-harness-course/blob/c81655f71f2446bf732529c71668de3d9f11d005/book/chapters/ch05-persistent-memory.md) · [Next lesson](06-planning.md)
