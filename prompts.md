## WEEK3 PROMPTING LOG

model: claude code 


### Prompt 1
Use `uv` to initialize a new Python project for a local RAG pipeline. Please do the following:
1. Run `uv init` to set up the project and virtual environment.
2. Use `uv add` to install these exact dependencies: openai ollama pymupdf chromadb pydantic pytest python-dotenv
3. Verify the environment is synced and ready for me to run my script.

### Prompt 2

**prompt**: I am experiencing dependency and import errors in this project. Please analyze the code, identify the missing packages, and resolve all conflicts in my venv

**output:**

All imports in main.py now resolve cleanly.

Root cause: pyproject.toml listed google>=3.0.0 — an unrelated legacy PyPI package (an old Google-search wrapper), not part of any Google AI SDK. It shadowed the google namespace package, breaking from google import genai. Additionally, the newer google-genai SDK (which provides that exact import syntax) was never actually a dependency — only the older google-generativeai was, which exposes google.generativeai instead.

Fix: swapped google>=3.0.0 for google-genai>=1.0.0 in pyproject.toml and ran uv sync. Everything else (ollama, chromadb, pydantic, pymupdf) was already correctly resolved as transitive deps of langchain-ollama/langchain-chroma.

One thing worth flagging: google-generativeai is still a listed dependency but nothing in main.py uses it (only google.genai is imported) — let me know if you want it removed too, or if it's needed elsewhere.

**outcome:**
all issues were resolved. 

### prompt 3

**prompt** : 
Run the existing RAG pipeline (main.py + pipeline.py) against live queries to find real cases where the LLM hallucinates, not hypothetical ones. 

**outcome**:
Confirmed the pipeline's pydantic validation only catches structural breaks. it's blind to factually fabricated content that happens to be well-typed.
