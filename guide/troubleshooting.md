# Troubleshooting the workshop

| Symptom | First check | Why it matters |
| --- | --- | --- |
| Maven reports “release version 21 not supported” | Run `mvn -version` and inspect the Java home it prints. | Maven may use a different JDK from your terminal. |
| Java reports “Unable to access jarfile” | Run `mvn package` in the folder containing your own `pom.xml` and inspect `target/`. | The workbook repository contains the instructions. The executable JAR is built in your workshop folder. |
| Maven cannot resolve a dependency | Look at the first missing artifact and check Maven Central access. Build online once before working offline. | The fixture removes the need for an LLM connection. Maven still needs the build libraries. |
| The main class or lesson package cannot be found | Match file paths, package declarations, public class names, and the main class in your POM. | Java resolves classes by fully qualified name. |
| The fixture throws “Unexpected extra model request” | Inspect the last assistant reply and the exit condition. Check if a summarizer, critic or specialist also needs a scripted reply. | The fixture consumes exactly one reply per request. |
| A tool result is rejected by the provider | Inspect the message immediately before the tool results and compare every call ID. | Each advertised call needs its corresponding result before the next request. |
| A tool call has empty arguments | Print `call.path("function")` and inspect the `arguments` field. | Its contents are a JSON-encoded string that must be parsed. |
| Live chat gives a connection error, 401, or 404 | Verify service availability, then the base URL, key and model tag. | Connectivity, authentication and model selection fail at different points. |
| The model answers without calling a tool | Run the scripted checkpoint first, then inspect the schemas and the model's tool support. | Model tool choice varies with the provider and prompt. |
| Context never compresses | Count completed assistant steps, not individual tool calls. | Several calls may be returned in one step. |
| A saved memory seems missing | Check the working directory and the actual memory filename. Run `read_memory` without a key. | A different store or a different key can both look like missing knowledge. |
| Lesson 13 hangs or exits during inspection | Rebuild after adding the SDK. Verify that the server class is in the JAR and stdout contains only protocol traffic. | A startup error or stray print can interrupt initialization. |

[Return to syllabus](../README.md)
