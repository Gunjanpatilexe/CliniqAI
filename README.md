# 🏥 CliniqAI — Local Medical Intelligence

A fully local, open-source **Retrieval-Augmented Generation (RAG)** system for medical question answering. Ask medical questions and get answers grounded in real medical documents — no internet, no API keys, no data leaving your machine.

![Python](https://img.shields.io/badge/Python-3.10+-blue) ![FastAPI](https://img.shields.io/badge/FastAPI-latest-green) ![LangChain](https://img.shields.io/badge/LangChain-latest-orange) ![Docker](https://img.shields.io/badge/Docker-required-blue)

---

## 🧠 How It Works

1. Medical PDFs in the `data/` folder are loaded and split into chunks
2. Each chunk is embedded using **PubMedBERT** and stored in **Qdrant** (local vector DB)
3. When you ask a question, the most relevant chunks are retrieved
4. **BioMistral 7B** (running locally via llama.cpp) reads those chunks and generates an answer
5. The answer is shown in a web UI along with the source document

---

## 🔧 Tech Stack

| Component | Technology |
|---|---|
| LLM | BioMistral 7B (GGUF, 4-bit quantized) |
| Embeddings | NeuML/pubmedbert-base-embeddings |
| Vector Database | Qdrant (self-hosted via Docker) |
| Orchestration | LangChain + LangChain Classic |
| LLM Runtime | llama-cpp-python |
| Web Framework | FastAPI + Jinja2 |
| UI | HTML/CSS served via Jinja2 templates |

---

## 📋 Requirements

- Python 3.10 or higher
- Docker Desktop
- Git
- ~15 GB free disk space (model ~4 GB, packages ~8 GB)
- ~8 GB RAM minimum (16 GB recommended)

---

## 🪟 Windows Setup (VS Code + PowerShell)

### Step 1 — Install Prerequisites

- **Python 3.10+** → https://python.org/downloads *(check "Add to PATH" during install)*
- **Git** → https://git-scm.com
- **Docker Desktop** → https://docker.com/products/docker-desktop *(launch it before continuing)*
- **VS Code** → https://code.visualstudio.com

Verify installs in PowerShell:
```powershell
python --version
git --version
docker --version
```

### Step 2 — Clone the Repository

```powershell
git clone https://github.com/YOUR_USERNAME/CliniqAI.git
cd CliniqAI
code .
```

### Step 3 — Create Virtual Environment

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

> ⚠️ If you get an execution policy error, run this first:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

You should see `(venv)` in your prompt.

### Step 4 — Install CPU-only PyTorch First (saves ~800 MB)

```powershell
pip install --no-cache-dir torch --index-url https://download.pytorch.org/whl/cpu
```

### Step 5 — Install Dependencies

```powershell
pip install --no-cache-dir -r requirements.txt
pip install --no-cache-dir qdrant-client==1.7.3
pip install --no-cache-dir langchain-classic
pip install --no-cache-dir fastapi uvicorn
pip install --no-cache-dir sentence-transformers
pip install --no-cache-dir "unstructured[pdf]"
```

### Step 6 — Install llama-cpp-python (Pre-built Wheel)

Download the pre-built wheel for Python 3.10 Windows from:
👉 https://github.com/abetlen/llama-cpp-python/releases/tag/v0.2.90

Look for: `llama_cpp_python-0.2.90-cp310-cp310-win_amd64.whl`

Then install it:
```powershell
pip install C:\Users\YOUR_USERNAME\Downloads\llama_cpp_python-0.2.90-cp310-cp310-win_amd64.whl
```

### Step 7 — Download BioMistral 7B Model (~4 GB)

👉 https://huggingface.co/MaziyarPanahi/BioMistral-7B-GGUF/resolve/main/BioMistral-7B.Q4_K_M.gguf?download=true

Move the downloaded `.gguf` file into the **project root folder** (same folder as `app.py`).

### Step 8 — Start Qdrant (in a separate PowerShell window)

Make sure Docker Desktop is running, then:
```powershell
docker run -p 6333:6333 -v qdrant_storage:/qdrant/storage qdrant/qdrant
```

Verify at: http://localhost:6333/dashboard

### Step 9 — Build the Vector Database (one time only)

```powershell
python create_vector_db.py
```

This takes 2–5 minutes. Wait for the prompt to return.

### Step 10 — Run the App

```powershell
python -m uvicorn app:app
```

Wait 3–5 minutes for BioMistral to load, then open:
👉 **http://127.0.0.1:8000**

---

## 🍎 macOS Setup

### Step 1 — Install Prerequisites

Install Homebrew if you don't have it:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Then install dependencies:
```bash
brew install python@3.10 git
```

Install **Docker Desktop for Mac** → https://docker.com/products/docker-desktop

### Step 2 — Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CliniqAI.git
cd CliniqAI
```

### Step 3 — Create Virtual Environment

```bash
python3.10 -m venv venv
source venv/bin/activate
```

You should see `(venv)` in your terminal prompt.

### Step 4 — Install Dependencies

```bash
pip install --no-cache-dir -r requirements.txt
pip install --no-cache-dir qdrant-client==1.7.3
pip install --no-cache-dir langchain-classic
pip install --no-cache-dir sentence-transformers
pip install --no-cache-dir "unstructured[pdf]"
```

### Step 5 — Install llama-cpp-python

On macOS this compiles from source (requires Xcode Command Line Tools):
```bash
xcode-select --install  # if not already installed
pip install --no-cache-dir llama-cpp-python
```

**Apple Silicon (M1/M2/M3) — with Metal GPU acceleration:**
```bash
CMAKE_ARGS="-DLLAMA_METAL=on" pip install --no-cache-dir llama-cpp-python
```

### Step 6 — Download BioMistral 7B Model (~4 GB)

```bash
curl -L "https://huggingface.co/MaziyarPanahi/BioMistral-7B-GGUF/resolve/main/BioMistral-7B.Q4_K_M.gguf?download=true" -o BioMistral-7B.Q4_K_M.gguf
```

Or download manually from:
👉 https://huggingface.co/MaziyarPanahi/BioMistral-7B-GGUF

Place the `.gguf` file in the project root folder.

### Step 7 — Start Qdrant (in a separate terminal tab)

Make sure Docker Desktop is running, then:
```bash
docker run -p 6333:6333 -v qdrant_storage:/qdrant/storage qdrant/qdrant
```

Verify at: http://localhost:6333/dashboard

### Step 8 — Build the Vector Database (one time only)

```bash
python create_vector_db.py
```

Wait for it to complete (~2–5 minutes).

### Step 9 — Run the App

```bash
python -m uvicorn app:app
```

Wait for BioMistral to load (3–5 mins), then open:
👉 **http://127.0.0.1:8000**

---

## ▶️ Running Again After First Setup

Once set up, you only need two commands each time:

**Terminal 1 — Start Qdrant:**
```bash
docker run -p 6333:6333 -v qdrant_storage:/qdrant/storage qdrant/qdrant
```

**Terminal 2 — Start the App:**
```bash
# Windows
.\venv\Scripts\Activate.ps1
python -m uvicorn app:app

# macOS
source venv/bin/activate
python -m uvicorn app:app
```

Open 👉 **http://127.0.0.1:8000**

> ✅ You do NOT need to run `create_vector_db.py` again — your data is saved permanently.

---

## 🗂️ Project Structure

```
CliniqAI/
├── app.py                          # FastAPI application
├── create_vector_db.py             # Builds the Qdrant vector database
├── settings.py                     # Config (model path, DB URL, prompt template)
├── requirements.txt                # Python dependencies
├── BioMistral-7B.Q4_K_M.gguf      # Model file (download separately, not in repo)
├── data/                           # Medical PDFs (add your own here)
├── templates/                      # HTML UI templates
└── Assets/                         # Screenshots
```

---

## ➕ Adding Your Own Medical Documents

1. Place any `.pdf` files into the `data/` folder
2. Stop the app (`Ctrl+C`)
3. Re-run the vector DB builder:
   ```bash
   python create_vector_db.py
   ```
4. Start the app again

---

## ⚠️ Troubleshooting

| Problem | Fix |
|---|---|
| `(venv)` not showing in prompt | Run `.\venv\Scripts\Activate.ps1` (Windows) or `source venv/bin/activate` (Mac) |
| `No module found` errors | Make sure venv is active, then `pip install --no-cache-dir <package>` |
| App loads but queries fail with 404 | Qdrant collection was lost — run `create_vector_db.py` again |
| App appears stuck on startup | Normal — BioMistral 7B takes 3–10 mins to load on CPU |
| Docker not found | Make sure Docker Desktop is open and running |
| Out of disk space | Free up space or move pip cache: `$env:PIP_CACHE_DIR = "D:\pip-cache"` |
| Slow responses | Expected on CPU — each query takes 30–90 seconds |
| llama-cpp-python won't install on Windows | Download pre-built wheel from https://github.com/abetlen/llama-cpp-python/releases/tag/v0.2.90 |

---

## 📝 Notes

- All processing is **100% local** — no data is sent to any external server
- Response times depend on your CPU — typically 30–90 seconds per query
- CliniqAI answers based only on PDFs in the `data/` folder
- Apple Silicon Macs with Metal acceleration will be significantly faster

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first.

---

## 📄 License

This project is open source. BioMistral is available under the Apache 2.0 License.
