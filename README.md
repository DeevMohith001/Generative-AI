# Generative AI & LangChain Learning Repository

A hands-on learning repository covering core **Generative AI concepts and LangChain building blocks** through Python scripts, Jupyter notebooks, and small examples.

The repository is organized by topic so you can explore individual concepts, run the examples, and gradually build an understanding of LLM-powered applications.

## Contents

| Folder | What you'll find |
|---|---|
| `LangChain-Models/` | Working with chat models, LLMs, Hugging Face models, and local Hugging Face embeddings |
| `langchain-prompts/` | Prompt templates, chat prompts, messages, message placeholders, chat history, temperature, and a Streamlit prompt UI |
| `langchain-chains/` | Simple, sequential, parallel, and conditional chains |
| `langchain-runnables/` | LCEL/Runnable examples: sequence, parallel, lambda, passthrough, and branch |
| `langchain-document-loaders/` | Loading PDF, text, CSV, directory, and web content |
| `langchain-text-splitters/` | Length-based, structure-based, Markdown, Python-code, and semantic text splitting |
| `langchain-output-parsers/` | String, JSON, Pydantic, and structured output parsers |
| `langchain-structured-output/` | Pydantic models, `TypedDict`, JSON Schema, and model structured-output examples |
| `Notebooks/` | Exploratory notebooks for RAG, Chroma, retrievers, agents, tools, and tool calling |

## Repository structure

```text
Generative-AI-main/
├── LangChain-Models/
│   ├── ChatModels/
│   ├── EmbeddingModels/
│   ├── LLMs/
│   ├── requirements.txt
│   └── test.py
├── Notebooks/
│   ├── agents_in_langchain.ipynb
│   ├── langchain_chroma.ipynb
│   ├── langchain_retrievers.ipynb
│   ├── rag_using_langchain.ipynb
│   ├── tool_calling_in_langchain.ipynb
│   ├── tools_in_langchain.ipynb
│   └── other learning notebooks
├── langchain-chains/
├── langchain-document-loaders/
├── langchain-output-parsers/
├── langchain-prompts/
├── langchain-runnables/
├── langchain-structured-output/
├── langchain-text-splitters/
└── .gitignore
```

## Topics covered

### 1. Models and embeddings
- Chat model integrations, including Google Gemini and Hugging Face.
- Local Hugging Face chat models and embeddings.
- Basic LLM invocation.

### 2. Prompts
- `PromptTemplate` and `ChatPromptTemplate`.
- System, human, and AI messages.
- `MessagesPlaceholder` and chat history.
- Prompt generation and model temperature.

### 3. Chains and Runnables
- Building simple and multi-step chains.
- Sequential, parallel, and conditional execution.
- LCEL composition with the `|` operator.
- `RunnableSequence`, `RunnableParallel`, `RunnableLambda`, `RunnablePassthrough`, and `RunnableBranch`.

### 4. Document loading and text splitting
- Loading content from PDFs, text files, CSV files, directories, and websites.
- Splitting documents by length, structure, Markdown, programming-language syntax, and semantic meaning.

### 5. Output parsing and structured output
- Parsing model responses as strings and JSON.
- Pydantic-based parsing and validation.
- Structured output using JSON Schema, Pydantic, and `TypedDict`.

### 6. Retrieval, RAG, tools, and agents
The notebooks include practical explorations of:
- Retrieval-Augmented Generation (RAG).
- Chroma vector storage.
- Retrievers.
- LangChain tools and tool calling.
- Agents.

## Getting started

### Prerequisites
- Python 3.10 or newer is recommended. Some libraries or model integrations may have more specific Python-version requirements.
- Basic familiarity with Python.
- API credentials for the provider used by the example you want to run.
- Git and Jupyter Notebook/JupyterLab (for notebook examples).

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Generative-AI-main
```

Replace `<YOUR_REPOSITORY_URL>` with the URL of your GitHub repository.

### 2. Create and activate a virtual environment

**Windows (Command Prompt):**

```bat
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

The repository currently includes a `requirements.txt` inside `LangChain-Models/`:

```bash
python -m pip install --upgrade pip
pip install -r LangChain-Models/requirements.txt
```

Individual examples use integrations and packages that may not all be listed in that requirements file. Install the relevant packages when needed. For example:

```bash
pip install langchain-community langchain-text-splitters pypdf
pip install faiss-cpu chromadb
pip install streamlit
pip install sentence-transformers
```

Some examples use optional integrations such as `langchain-openai`, `langchain-google-genai`, `langchain-huggingface`, or `langchain-anthropic`. Install the integration required by the example you are running.

> **Note:** LangChain integrations are distributed as separate packages. If an import fails with `ModuleNotFoundError`, check the import name and install the corresponding integration package in the active virtual environment.

### 4. Configure API keys

Some scripts and notebooks call hosted model providers. Create a `.env` file in the working directory expected by the script and add only the credentials required by that example.

Example:

```env
GOOGLE_API_KEY=your_google_api_key
OPENAI_API_KEY=your_openai_api_key
HUGGINGFACEHUB_API_TOKEN=your_hugging_face_token
```

Use the exact environment-variable name expected by the relevant script; names can differ between integrations and examples. Do not commit your real `.env` file or expose API keys in notebooks, screenshots, or source code.

The repository's `.gitignore` already excludes `.env` files and virtual environments. Keep secrets out of Git history as well.

### 5. Run an example

Run a Python file from the repository root, using its relative path. For example:

```bash
python LangChain-Models/ChatModels/chatmodel_gemini.py
```

Or move into a topic folder and run a script from there:

```bash
cd langchain-prompts
python prompt_template.py
```

Paths to local data files in some examples are relative paths. If a script cannot find a PDF, CSV, or text file, run it from the directory expected by that script or update the file path accordingly.

### 6. Open the notebooks

Install Jupyter if it is not already installed:

```bash
pip install notebook
```

Start Jupyter from the repository root:

```bash
jupyter notebook
```

Open the desired notebook from `Notebooks/`. Run the cells in order and configure any required API keys before executing provider-dependent cells.

## Suggested learning order

If you're new to LangChain, this order provides a natural progression:

1. **Models** — understand how to call LLMs and chat models.
2. **Prompts** — learn how to structure instructions and messages.
3. **Output parsers** — convert model responses into useful formats.
4. **Chains and Runnables** — connect components into workflows using LCEL.
5. **Document loaders** — bring external data into LangChain.
6. **Text splitters** — prepare long documents for retrieval.
7. **Embeddings and vector stores** — represent and search text semantically.
8. **Retrievers and RAG** — build question-answering applications over your data.
9. **Tools and agents** — let LLM applications use tools and perform multi-step tasks.

## Notes

- This is a learning repository containing independent examples, not one single application that runs all modules together.
- Model availability, provider APIs, package versions, and LangChain interfaces can change. If an example stops working, check the relevant provider's current model availability and the installed package documentation.
- Some examples require paid API access or provider-specific account configuration.
- The `requirements.txt` currently present in `LangChain-Models/` is not a complete dependency lockfile for every folder and notebook.
- Data files included in the repository are used by particular loader and splitting examples.

## Contributing

Suggestions, fixes, and improvements are welcome. If you add a new example:
1. Place it in the relevant topic folder.
2. Use clear filenames and comments.
3. Document any additional dependencies and required environment variables.
4. Never include API keys, credentials, or private data.

## License

No license file was present in the repository archive. Unless a license is added to the repository, assume that the contents are not explicitly licensed for reuse.
