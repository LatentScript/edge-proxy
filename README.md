<p align="center">
  <img src="assets/banner.png" alt="LatentScript — AI Semantic Compression & Privacy Protocol" width="100%" />
</p>

# LatentScript Edge Proxy (ASCPP v1)

**Real-Time Semantic Compression & LGPD/DLP Privacy Gateway for LLMs**

LatentScript Edge Proxy runs locally on your machine as a zero-retention gateway between your coding IDE/CLI and your LLM provider. It strips sensitive PII/secrets in volatile RAM before any payload leaves your network and applies AST-aware semantic compression (ASCPP v1) to reduce token usage and latency.

---

## Architecture ("Black-Box" Edge Gateway)

```mermaid
flowchart LR
    IDE["IDE / CLI\n(VS Code, Cline, Roo Code, Continue,\nClaude Code, OpenCode)"]
    PROXY["LatentScript Edge Proxy\n(Local RAM Vault + AST Compiler)"]
    LLM["LLM Provider\n(Groq, Gemini, xAI, OpenRouter,\nOpenAI, Anthropic)"]
    LIC["License Server\n(Numeric Telemetry Only)"]

    IDE -- "1. OpenAI-compatible HTTP\n(127.0.0.1:8000/v1)" --> PROXY
    PROXY -- "2. Sanitized & Compressed\nPayload (BYOK)" --> LLM
    LLM -- "3. Streaming / Response" --> PROXY
    PROXY -- "4. Restored Local Context" --> IDE
    PROXY -. "5. License Check & Token\nSavings Telemetry (No Prompts)" .-> LIC
```

---

## Zero-Trust Passthrough (No Provider Keys in `.env`)

**You do NOT need to paste your paid LLM API keys into LatentScript's `.env` file.**

- Configure **only** `LATENTSCRIPT_LICENSE_KEY` in `.env`.
- Keep your real provider keys (**OpenAI, Anthropic, Gemini, Groq, xAI, OpenRouter**) protected inside your own IDE or CLI (**VS Code, Cursor, Windsurf, JetBrains, Claude Code, OpenCode**).
- LatentScript acts as a transparent **Zero-Trust Passthrough**: it forwards your IDE's authorization headers directly to the upstream provider while sanitizing PII/secrets and compressing payloads in volatile RAM.

---

## Audited Benchmarks (`o200k_base`)

Measured token reduction on real-world coding agent workloads:

| Workload | Original Tokens | Compressed Tokens | Savings |
| :--- | :---: | :---: | :---: |
| **Real Coding Agent Session** (23 real requests in VS Code) | 266,088 tokens | 145,608 tokens | **45.28%** |
| **Multi-Turn Session — Turn 1** (`o200k_base`) | 3,638 tokens | 889 tokens | **75.56%** |
| **Multi-Turn Session — Turn 3** (`o200k_base`) | 4,158 tokens | 341 tokens | **91.80%** |

---

## Enterprise Pillars

- **AI FinOps:** Cuts token consumption and API spend by 45%–91% across multi-turn coding and enterprise agent workflows without changing your model or IDE.
- **LGPD / DLP Governance (Local RAM Vault):** Automatically detects, masks, and restores sensitive PII, credentials, and `.env` secrets in local volatile RAM before any payload leaves your network.
- **Corporate RAG Pipeline Protection & Compression:** Compresses and sanitizes retrieved enterprise context before upstream LLM inference, reducing context-window bloat and preventing data leakage.

---

## Quick Start (4 Steps)

1. **Download the Release**  
   Go to the **Releases** tab of this repository and download `LatentScript-Beta.zip`. Extract it to a local folder.

2. **Configure Environment**  
   Rename `.env.example` to `.env` and fill in **only** your `LATENTSCRIPT_LICENSE_KEY`. Your real LLM provider keys stay safely inside your IDE.

3. **Run the Proxy**  
   Double-click `latentscript-proxy.exe` (or run it from your terminal).  
   > **Local Execution Authorization (Windows SmartScreen):** On first launch on Windows workstations, Microsoft Defender SmartScreen may display a standard preventive check (*"Windows protected your PC"*) for newly distributed edge binaries. Click **More info → Run anyway** to start the local service on `127.0.0.1:8000`.

4. **Open the Local Dashboard**  
   Navigate to [http://127.0.0.1:8000/dashboard](http://127.0.0.1:8000/dashboard) in your browser to monitor real-time token savings, compression ratios, and DLP redactions.

---

## IDE & CLI Configuration

Point any OpenAI-compatible client to `http://127.0.0.1:8000/v1`.

### VS Code — Cline / Roo Code
1. Open **Cline** or **Roo Code** settings.
2. Set **API Provider** to `OpenAI Compatible`.
3. Set **Base URL** to:
   ```text
   http://127.0.0.1:8000/v1
   ```
4. Set **API Key** to your real provider key inside your IDE (passed through transparently via Zero-Trust Passthrough).
5. Set **Model ID** to your target model (e.g., `llama-3.3-70b-versatile`, `gemini-2.5-flash`, `grok-3-mini`, `gpt-4o`, `claude-3-7-sonnet-latest`).

### VS Code — Continue (`config.yaml` / `config.json`)
```json
{
  "models": [
    {
      "title": "LatentScript Edge Proxy",
      "provider": "openai",
      "model": "llama-3.3-70b-versatile",
      "apiBase": "http://127.0.0.1:8000/v1",
      "apiKey": "latentscript-local"
    }
  ]
}
```

### Claude Code
```bash
export ANTHROPIC_BASE_URL="http://127.0.0.1:8000"
export ANTHROPIC_API_KEY="latentscript-local"
claude
```

### OpenCode
```bash
export OPENAI_BASE_URL="http://127.0.0.1:8000/v1"
export OPENAI_API_KEY="latentscript-local"
opencode
```

---

## Security Architecture

- **Zero Retention:** Prompts, source code, and model responses are processed exclusively in local volatile memory (RAM) and are never logged to disk or transmitted to LatentScript servers.
- **Local BYOK (Bring Your Own Key):** Your LLM provider API keys stay in your local `.env` file and are only used directly between your machine and the chosen LLM provider.
- **LGPD / DLP Privacy Gateway:** Sensitive identifiers, credentials, and PII are tokenized in the Local RAM Vault before upstream transmission and restored locally on the way back.
- **Hardware-Bound Licensing (Device Binding):** License keys are cryptographically bound to the authorized workstation for enterprise governance and seat control.
- **Numeric-Only Telemetry:** Communication with the license server is strictly limited to license validation and aggregate numeric metrics (e.g., tokens saved, compression ratio).
