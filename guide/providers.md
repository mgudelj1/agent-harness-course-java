# Run the live experiments

The required checkpoints use `ScriptedModel`. When you want to observe how a real model chooses tools, paste the chapter's live-experiment snippet into the body of `Workshop.main`. Rebuild with `mvn package` and run `java -jar target/workshop.jar`. Lesson 05 takes the task as command-line arguments.

## Local Ollama

The starter uses the upstream course defaults: `http://localhost:11434/v1`, model `gemma4:e4b`, and the placeholder key `ollama`. Install Ollama separately if you want to use this option. With the local service running, download the model:

```shell
ollama pull gemma4:e4b
ollama list
```

If the local service is stopped, start it with `ollama serve` in another terminal. Keep it running while you try the lesson. If you choose a different model, set `OPENAI_MODEL` to the exact installed tag and choose one that supports tool calling for lessons 02 onward. The starter sends `reasoning_effort=none` for the default Ollama port and key. If a different local model rejects that option, remove that line from your copy of `ChatClient`.

## Hosted or other compatible endpoints

Set the base URL, key, and model in the same terminal that launches Java. Use a provider and model with chat completions and function calling. Pick a model identifier available in your account. The examples below use OpenAI's API base URL.

PowerShell:

```powershell
$env:OPENAI_BASE_URL = "https://api.openai.com/v1"
$env:OPENAI_MODEL = "your-model-id"
$env:OPENAI_API_KEY = Read-Host -MaskInput "API key"
java -jar target/workshop.jar
```

`-MaskInput` requires PowerShell 7.1 or later. On Windows PowerShell 5.1, set the key through your IDE's local run configuration. In Bash:

```bash
export OPENAI_BASE_URL="https://api.openai.com/v1"
export OPENAI_MODEL="your-model-id"
read -rs -p "API key: " OPENAI_API_KEY
echo
export OPENAI_API_KEY
java -jar target/workshop.jar
```

The client appends `/chat/completions` to the base URL. Hosted runs consume your provider's tokens. For a first connectivity check, run the single-prompt experiment from lesson 00. To check tool support, use lesson 02 and inspect the requested function and the next message. Keep credentials in the environment or your local run configuration.

[Return to syllabus](../README.md)
