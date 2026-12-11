--------------------------------------------------------------------------------------------------

# 🍕 Local Pizza Restaurant AI Agent (RAG)

A fully local, private, and free-to-run AI agent built with Python, LangChain, and Ollama. This agent uses Retrieval-Augmented Generation (RAG) to act as an expert on a pizza restaurant, answering user questions based on a local dataset of customer reviews stored in a ChromaDB vector database.

This is an setup! Building a RAG system completely locally with `llama3.2` and `mxbai-embed-large` is a fantastic way to keep your data private and avoid API costs. Plus, your implementation with the automatic ChromaDB initialization in `vector.py` makes it super clean.

## 🌟 Features
* **100% Local & Free:** No data leaves your machine. No OpenAI or Anthropic API keys required.
* **RAG Powered:** Context-aware responses built directly from the `realistic_restaurant_reviews.csv` dataset.
* **Automated Vector Database:** Automatically parses the CSV, generates embeddings, and builds a local ChromaDB vector store on the first run.
* **Latest Open-Source Models:** Utilizes Ollama to run `llama3.2` for generation and `mxbai-embed-large` for highly accurate vector embeddings.

---

## 🏗️ Technical Stack
* **Framework: [LangChain](https://python.langchain.com/)
* **LLM: [Ollama](https://ollama.com/) (`llama3.2`)
* **Embeddings: Ollama (`mxbai-embed-large`)
* **Vector Database: [ChromaDB](https://www.trychroma.com/)
* **Data Handling: Pandas

---

## 🚀 Getting Started

### 1. Prerequisites
You will need to have [Ollama](https://ollama.com/) installed on your machine to run the local models. 

Once Ollama is installed, open your terminal and pull the required models:
```bash
# Pull the LLM for text generation
ollama pull llama3.2

# Pull the embedding model for vector search
ollama pull mxbai-embed-large
```

### 2. Installation
Clone this repository (or download the files) and set up your Python environment:
```bash
# (Optional but recommended) Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate

# Install the required dependencies
pip install -r requirements.txt
```

### 3. Usage
You don't need to run a separate ingestion script! The database initializes itself. Just run the main application:

```bash
python main.py
```

**What happens next?**
1. **First Run:** The script (`vector.py`) will automatically detect if the ChromaDB database exists. If not, it will read `realistic_restaurant_reviews.csv`, chunk the data, generate embeddings using `mxbai-embed-large`, and save them to a local `./chrome_langchain_db` folder.
2. **Chat Loop:** The agent will boot up and prompt you to ask questions. You can ask things like:
   * *"What do customers say about the gluten-free options?"*
   * *"Are there any complaints about the delivery time?"*
   * *"What is the best pizza on the menu?"*
3. **Type `q`** at any time to exit the chat.

---

## 📂 Project Structure
```text
├── chrome_langchain_db/               # Auto-generated local ChromaDB directory
├── realistic_restaurant_reviews.csv   # Source dataset containing pizza reviews
├── requirements.txt                   # Python dependencies
├── vector.py                          # Database initialization and retriever setup
├── main.py                            # Main agent logic and interactive chat loop
└── README.md                          # Project documentation
```

---

## 🛠️ How It Works
1. **Data Ingestion:** `vector.py` uses Pandas to read the restaurant reviews. It concatenates the Title and Review text, and stores the Rating and Date as searchable metadata.
2. **Vectorization:** These documents are embedded using `mxbai-embed-large` and stored locally via Chroma.
3. **Retrieval:** When you ask a question in `main.py`, the retriever fetches the top 5 most relevant reviews based on your query.
4. **Generation:** LangChain formats these retrieved reviews into a prompt template and feeds them to `llama3.2`, which synthesizes a helpful, expert answer.


-----------------------------------------------------------------------------------------------------------------


---

## Validation and engineering roadmap

Describe the restaurant-review corpus and test citation grounding, retrieval relevance and unsupported-question handling.

The items below are planned improvements, **not completed or verified results**.

- [ ] Test setup in a clean environment and document exact run commands.
- [ ] Add automated tests for core behavior and common errors.
- [ ] Document dataset/source provenance and representative sample output.
- [ ] Publish reproducible evaluation metrics or explain why they are not applicable.
- [ ] Add a screenshot or demo and document limitations.
- [ ] Keep secrets and generated artifacts out of version control.
