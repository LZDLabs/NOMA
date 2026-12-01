# NOMA AI

NOMA AI is an open-source coding assistant platform maintained by LZD Labs.

The first milestone is a web chat interface connected to Qwen3-Coder-Next through the Hugging Face Inference Providers router.

## Current status

- [x] Responsive web interface for GitHub Pages
- [x] Coding-focused chat UI and prompt starters
- [x] FastAPI backend scaffold
- [x] Server-side model token handling
- [ ] Deploy the backend
- [ ] Configure the frontend API URL
- [ ] Test real model responses
- [ ] Add project/repository context and safe code tools

GitHub Pages is static hosting. It cannot run the Python backend or safely store private API keys.

## Model and inference

- Model: Qwen/Qwen3-Coder-Next
- Model card: https://huggingface.co/Qwen/Qwen3-Coder-Next
- Inference route: Hugging Face Inference Providers, OpenAI-compatible chat completions API
- Default provider route: Qwen/Qwen3-Coder-Next:parasail

Inference is billed by the provider according to its current rates and account terms. Check the model's provider page before enabling paid usage.

## Run the backend locally

Use Python 3.10+.

1. Create a virtual environment.
2. Install backend/requirements.txt with pip.
3. Set environment variables in your shell:
   - HF_TOKEN: your Hugging Face access token with inference permissions
   - NOMA_MODEL: Qwen/Qwen3-Coder-Next:parasail
   - ALLOWED_ORIGINS: http://localhost:8000
4. Start the API with: uvicorn backend.main:app --host 127.0.0.1 --port 8000
5. Check http://127.0.0.1:8000/health

## Configure the frontend

Create a local or deployment-specific file named assets/config.js with:

    window.NOMA_CONFIG = {
      API_BASE_URL: "https://YOUR-BACKEND-HOST"
    };

Load it before app.js in index.html:

    <script src="assets/config.js"></script>
    <script src="assets/app.js" defer></script>

The URL must point to the deployed backend origin. The backend ALLOWED_ORIGINS must include:

    https://lzdlabs.github.io

Never put HF_TOKEN in frontend JavaScript, HTML, GitHub Pages files, or any public repository file. Store it only as a secret environment variable on the backend host.

## GitHub Pages

Repository: https://github.com/LZDLabs/NOMA

In Settings → Pages, choose Deploy from a branch, select main and /(root), then save.

Initial test URL: https://lzdlabs.github.io/NOMA/

## Limitations in this first version

The current website provides a chat interface only. It does not yet clone repositories, edit project files, run terminal commands, or execute tests. Those agent capabilities require a separate, sandboxed execution service and explicit permission controls.

## License

The website and backend code in this repository are released under the MIT License. The Qwen model has its own license and terms; see the model card.
