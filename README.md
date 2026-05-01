# DevPilot

AI agent CLI that browses web, reads docs, writes and executes code via CDP (Chrome DevTools Protocol).

## Features
- Web browsing automation using CDP
- Document reading and parsing
- Code generation and execution
- Local LLM integration (Ollama, llama.cpp, etc.)
- Agent-like workflow: plan → act → observe

## Tech Stack
- Python 3.12+
- Chrome DevTools Protocol (via playwright, selenium, or direct CDP)
- Local LLM support (Ollama, llama.cpp, HuggingFace Transformers)
- CLI framework (Click or Typer)
- Async support (asyncio, anyio)

## Quick Start
1. Install dependencies: `pip install -r requirements.txt`
2. Ensure Chrome/Chromium is installed (or use bundled)
3. Run: `devpilot --help`

## Example Usage
```bash
# Browse a webpage and summarize
devpilot browse https://example.com --summarize

# Read documentation and answer questions
devpilot read docs/ --question "How does authentication work?"

# Generate code from description
devpilot generate "Create a REST API endpoint for user management" --language python

# Run generated code in a sandbox
devpilot run generated_code.py
```

## Architecture
- **Browser Agent**: Handles CDP sessions, navigation, extraction
- **Document Parser**: Processes HTML, PDF, Markdown, etc.
- **Code Generator**: Uses LLMs to turn descriptions into code
- **Executor**: Safely runs code in isolated environments
- **Orchestrator**: Manages the agent loop (think → act → observe)
