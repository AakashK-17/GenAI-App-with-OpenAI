# GenAI App with OpenAI

A hands-on project exploring OpenAI API capabilities through interactive Jupyter notebooks.

## Project Structure

```
GenAI-App-with-OpenAI/
├── openai/
│   ├── GettingStarted.ipynb     # OpenAI API basics and chat completions
│   └── simpleapp.ipynb          # Simple GenAI application examples
└── requirements.txt
```

## Installation & Setup

### Prerequisites

- Python 3.9 or higher
- Git
- VS Code (recommended) with the Python and Jupyter extensions
- An OpenAI API key from [platform.openai.com](https://platform.openai.com)

### Option 1 — Shared Environment (Recommended)

If you also work on the **LangchainWithOpenAI** project, use the single shared environment to avoid installing the same packages twice (~600 MB saved).

```powershell
# From "D:\Gen AI projects\" in PowerShell
.\setup_genai_env.ps1
```

The script will:
1. Create `D:\Gen AI projects\genai_master_env\`
2. Install all required packages
3. Register a Jupyter kernel named **"Python (GenAI Master)"**
4. Offer to remove old `venv/` and `.venv/` folders

After the script completes, open VS Code in this folder — the interpreter is already configured in [.vscode/settings.json](.vscode/settings.json).

### Option 2 — Standalone Environment

```bash
git clone https://github.com/AakashK-17/GenAI-App-with-OpenAI.git
cd GenAI-App-with-OpenAI

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
python -m ipykernel install --user --name genai_openai --display-name "Python (GenAI OpenAI)"
```

### Environment Variables

Create a `.env` file in the project root:

```
OPENAI_API_KEY=your_openai_api_key_here
```

> The `.env` file is excluded from git via `.gitignore`. Never commit API keys.

### Running the Notebooks

**VS Code (recommended):**
1. Open this folder in VS Code
2. Open any `.ipynb` file
3. Select kernel **"Python (GenAI Master)"** (or your standalone kernel)
4. Run cells with `Shift+Enter`

**JupyterLab:**
```bash
# Activate the environment first, then:
jupyter lab
```

---

## Dependencies

| Package | Purpose |
|---|---|
| langchain | LangChain framework |
| langchain-openai | OpenAI model integrations |
| python-dotenv | `.env` file loading |
| ipykernel | Jupyter notebook kernel |
| beautifulsoup4 | Web page parsing |

See `requirements.txt` for the full pinned list.

---

## Related Project

[LangchainWithOpenAI](../Langchain%20with%20OpenAI/) — RAG pipeline with document loaders, text splitters, embeddings, and vector stores.
