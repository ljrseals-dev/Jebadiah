```markdown
# Jebadiah-27B (GGUF)

A 27B parameter language model served in GGUF format, optimized for local inference
across llama.cpp, Ollama, LM Studio, and other GGUF-compatible runtimes.

- **Repository:** [frontier-infra/jebadiah-27b-GGUF](https://huggingface.co/frontier-infra/jebadiah-27b-GGUF)
- **Quantization:** Q4_K_M
- **File:** `jebadiah-27b-Q4_K_M.gguf`
- **Direct download:** [jebadiah-27b-Q4_K_M.gguf](https://huggingface.co/frontier-infra/jebadiah-27b-GGUF/blob/main/jebadiah-27b-Q4_K_M.gguf)

Jebadiah is intended for typed decision tasks — routing, yes/no judgments, rubric
scoring, and discrete-option selection — where calibrated label probabilities are
more useful than free-form text. It also works as a general chat and completion model.

## llama.cpp

### Install (macOS, Linux)

```bash
curl -LsSf https://llama.app/install.sh | sh
```

Install (Windows)

```bash
winget install llama.cpp
```

Run

```bash
# Start a local OpenAI-compatible server with a web UI:
llama serve -hf frontier-infra/jebadiah-27b-GGUF:Q4_K_M

# Run inference directly in the terminal:
llama cli -hf frontier-infra/jebadiah-27b-GGUF:Q4_K_M
```

Pre-built binary

Download from llama.cpp releases, then:

```bash
./llama-server -hf frontier-infra/jebadiah-27b-GGUF:Q4_K_M
./llama-cli    -hf frontier-infra/jebadiah-27b-GGUF:Q4_K_M
```

Build from source

```bash
git clone https://github.com/ggerganov/llama.cpp.git
cd llama.cpp
cmake -B build
cmake --build build -j --target llama-server llama-cli

./build/bin/llama-server -hf frontier-infra/jebadiah-27b-GGUF:Q4_K_M
./build/bin/llama-cli    -hf frontier-infra/jebadiah-27b-GGUF:Q4_K_M
```

Ollama

```bash
ollama run hf.co/frontier-infra/jebadiah-27b-GGUF:Q4_K_M
```

Docker Model Runner

```bash
docker model run hf.co/frontier-infra/jebadiah-27b-GGUF:Q4_K_M
```

Lemonade

```bash
lemonade pull frontier-infra/jebadiah-27b-GGUF:Q4_K_M
lemonade run user.jebadiah-27b-GGUF-Q4_K_M
lemonade list
```

LM Studio / Jan

Search for frontier-infra/jebadiah-27b-GGUF in the model browser and select the
Q4_K_M variant, or point the app at the downloaded .gguf file directly.

Agent integrations

Pi

```bash
brew install llama.cpp
llama serve -hf frontier-infra/jebadiah-27b-GGUF:Q4_K_M

npm install -g @earendil-works/pi-coding-agent
```

Add to ~/.pi/agent/models.json:

```json
{
  "providers": {
    "llama-cpp": {
      "baseUrl": "http://localhost:8080/v1",
      "api": "openai-completions",
      "apiKey": "none",
      "models": [
        {
          "id": "frontier-infra/jebadiah-27b-GGUF:Q4_K_M"
        }
      ]
    }
  }
}
```

Then run pi from your project directory.

Hermes Agent

```bash
brew install llama.cpp
llama serve -hf frontier-infra/jebadiah-27b-GGUF:Q4_K_M

curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
hermes setup
hermes config set model.provider custom
hermes config set model.base_url http://127.0.0.1:8080/v1
hermes config set model.default frontier-infra/jebadiah-27b-GGUF:Q4_K_M
hermes
```

OpenClaw

```bash
brew install llama.cpp
llama serve -hf frontier-infra/jebadiah-27b-GGUF:Q4_K_M

npm install -g openclaw@latest
openclaw onboard --non-interactive --mode local \
  --auth-choice custom-api-key \
  --custom-base-url http://127.0.0.1:8080/v1 \
  --custom-model-id "frontier-infra/jebadiah-27b-GGUF:Q4_K_M" \
  --custom-provider-id llama-cpp \
  --custom-compatibility openai \
  --custom-text-input \
  --accept-risk \
  --skip-health

openclaw agent --local --agent main --message "Hello from Hugging Face"
```

Using the decision endpoint

Jebadiah returns calibrated label probabilities for typed decisions. Send structured
state and questions to the system-one endpoint and act on high-confidence answers:

```json
{
  "state": { "ticket": "…", "history": ["…"] },
  "questions": {
    "route": {
      "type": "choice",
      "instructions": "Pick the owning team.",
      "criteria": {
        "billing": "Invoices, refunds, payment failures",
        "platform": "Infra, deploys, latency",
        "support": "User-reported issues and questions"
      }
    }
  }
}
```

Read the returned probabilities, act on high-confidence results, and escalate or
hand off low-confidence ones.

```
