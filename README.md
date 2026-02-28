# ScholarAI

Local-first Academic Research Assistant powered by Ollama

ScholarAI is a privacy-focused academic research tool that runs entirely on your own machine.

It allows you to:
- Search academic sources (OpenAlex, Semantic Scholar, arXiv, PubMed)
- Analyze PDFs locally
- Use a local LLM (via Ollama) for writing and summarization
- Keep all AI processing on localhost

No cloud AI.  
No external model APIs.  
No document uploads.

---

# Why ScholarAI?

Most AI research tools send your documents and prompts to remote servers.

ScholarAI does not.

All AI processing runs via a locally hosted Ollama instance.  
Your documents, prompts, and PDF content never leave your machine.

Only search queries are sent to public academic APIs.

---

# Architecture Overview


```text
Browser (scholarai.html)
        |
        |--- Academic Search APIs (metadata only)
        |        - OpenAlex
        |        - Semantic Scholar
        |        - arXiv
        |        - PubMed
        |
        |--- Ollama (localhost only)
                 - Writing assistant
                 - PDF analysis
                 - Summarization
```

There is:
- No backend server
- No database
- No cloud processing
- No tracking

The app is a static HTML file served locally.

---

# Features

- Multi-keyword academic search
- Year range filtering
- Citation management (stored in localStorage)
- Local PDF text extraction
- Writing assistant with customizable models
- Model selection by RAM
- Localhost enforcement for AI security

---

# Installation

## 1. Install Ollama

macOS / Linux:
curl -fsSL https://ollama.com/install.sh | sh

Windows:
Download from:
https://ollama.com/download

Verify:
ollama --version

---

## 2. Download a Model

Recommended (8GB RAM):
ollama pull qwen2.5:7b

Recommended (16GB+ RAM):
ollama pull gemma3:12b

---

## 3. Start Ollama (Securely)

OLLAMA_ORIGINS="http://localhost:8080" ollama serve

Do NOT use:
OLLAMA_ORIGINS="*"

Do NOT expose:
ollama serve --host 0.0.0.0

---

## 4. Serve the App

Place scholarai.html in a folder and run:

python3 -m http.server 8080

Open:
http://localhost:8080/scholarai.html

---

# Security Model

ScholarAI follows a strict local-first design.

## Local AI Enforcement

The application blocks AI usage if Ollama is not running on:
- localhost
- 127.0.0.1

Remote model endpoints are rejected.

This prevents accidental remote AI usage.

---

## External Data Flow

Sent externally:
- Search keywords
- Sorting parameters
- Year filters

Never sent externally:
- PDF contents
- Writing editor content
- AI prompts
- AI responses
- Stored citations

---

## XSS & Rendering Safety

The application:
- Sanitizes external API data before rendering
- Restricts dynamic HTML injection
- Avoids executing user-provided file names as code
- Validates AI endpoint hostname

---

# Threat Model

ScholarAI assumes:
- User runs the app locally
- Ollama is bound to localhost
- No external hosting

Out-of-scope threats:
- User exposes Ollama to the internet
- Malicious PDFs intentionally analyzed
- App hosted publicly without hardening

---

# Privacy

All local data is stored in:

Browser localStorage

No telemetry.  
No tracking.  
No analytics.

---

# Responsible Usage

- Respect API rate limits
- Do not scrape paywalled content
- Do not expose Ollama publicly
- Do not upload classified or sensitive corporate documents

ScholarAI queries public academic APIs only.  
It does not redistribute copyrighted content.

---

# Supported Models

phi4-mini      (~2.5 GB)
gemma3:4b      (~3.3 GB)
qwen2.5:7b     (~4.5 GB)  Recommended 8GB
gemma3:12b     (~7.4 GB)  Recommended 16GB
qwen2.5:14b    (~9 GB)

---

# Contributing

Before contributing:

- Ensure localhost enforcement remains intact
- Avoid introducing remote AI dependencies
- Do not add cloud analytics
- Maintain sanitize-before-render principle

Security-conscious contributions are welcome.

---

# License

MIT (or choose your preferred license)

---

# Disclaimer

ScholarAI is an academic research assistant.

Users are responsible for complying with academic API terms of service.

This tool does not bypass paywalls and does not provide copyrighted full-text access.

---

ScholarAI — Local. Private. Secure.
