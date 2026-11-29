# Intelligent Document Question Answering System using RAG and LLMs

A Streamlit-based question answering application that lets users upload PDF documents and ask questions grounded in the document content. The system uses Retrieval-Augmented Generation (RAG), Sentence Transformers, FAISS, and a local Llama 3 model served by Ollama.

## Features

- Upload and process PDF documents
- Extract readable text from PDF pages
- Split document text into overlapping chunks
- Generate semantic embeddings with `all-MiniLM-L6-v2`
- Store and search embeddings using FAISS
- Retrieve the most relevant document context for a question
- Generate answers locally with Ollama and Llama 3
- View extracted text, chunk information, retrieved context, and project concepts
- Use a custom Streamlit interface with three application tabs

## Privacy

PDF text, embeddings, and questions are processed locally by this application. The generated answer is requested from a local Ollama server at `http://localhost:11434`; document content is not sent to an external LLM API.

## Technology Stack

| Component | Technology |
| --- | --- |
| Web interface | Streamlit |
| PDF processing | PyPDF2 |
| Text embeddings | Sentence Transformers |
| Vector database | FAISS |
| Numerical processing | NumPy |
| Local LLM | Ollama |
| Language model | Llama 3 |
| HTTP communication | Requests |

## How It Works

```text
Upload PDF
    |
    v
Extract text from PDF
    |
    v
Split text into overlapping chunks
    |
    v
Create embeddings
    |
    v
Store embeddings in a FAISS index
    |
    v
Convert the user's question to an embedding
    |
    v
Retrieve the top 3 relevant chunks
    |
    v
Send the context and question to Llama 3
    |
    v
Display the generated answer
```

The application is designed to answer only from the uploaded PDF. If the retrieved context does not contain the answer, the prompt asks the model to report that the answer could not be found.

## Project Structure

```text
.
|-- Intelligent_Document_Question_Answering_System.py
`-- README.md
```

## Prerequisites

- Python 3.9 or newer
- Ollama installed locally
- Internet access for downloading Python dependencies and the embedding model on first use
- A PDF containing extractable text

## Installation

Clone the repository and enter the project directory:

```powershell
git clone https://github.com/Himani-Salunkhe/Intelligent-Document-Question-Answering-System-using-RAG-LLMs-.git
cd Intelligent-Document-Question-Answering-System-using-RAG-LLMs-
```

Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install the required Python packages:

```powershell
python -m pip install --upgrade pip
pip install streamlit PyPDF2 numpy requests sentence-transformers faiss-cpu
```

Install Ollama and download the Llama 3 model:

```powershell
ollama pull llama3.2:1b
```

## Run the Application

Start Ollama:

```powershell
ollama serve
```

In a separate terminal, activate the virtual environment and start Streamlit:

```powershell
.venv\Scripts\Activate.ps1
streamlit run Intelligent_Document_Question_Answering_System.py
```

Open the local URL printed by Streamlit, upload a PDF, and enter a question.

## Usage

1. Start Ollama and keep it running in the background.
2. Launch the Streamlit application.
3. Open the **Upload PDF** tab.
4. Select a text-based PDF document.
5. Review the extracted text preview and generated chunk count.
6. Enter a question about the document.
7. Expand **Retrieved Relevant Context** to inspect the PDF chunks used for retrieval.
8. Read the generated answer under **Generated Answer**.

## Known Limitations

- The application is intended for PDFs with extractable text; image-only scanned PDFs need OCR before use.
- Retrieval quality depends on the PDF text and chunk boundaries.
- Ollama and the `llama3.2:1b` model must be available on the same machine.
- The application uses an in-memory FAISS index and does not persist document indexes between sessions.
- Questions are answered using retrieved context rather than a conversation history.

## Application Tabs

- **Upload PDF:** Upload a document, preview extracted text, create the vector index, and ask questions
- **Project Flow:** View the complete RAG processing pipeline
- **Technical Concepts:** Review the concepts used by the project

## Technical Configuration

The current implementation uses these default values:

- Chunk size: 500 characters
- Chunk overlap: 100 characters
- Retrieved chunks: 3
- Embedding model: `sentence-transformers/all-MiniLM-L6-v2`
- Ollama endpoint: `http://localhost:11434/api/generate`
- Ollama model: `llama3.2:1b`
- FAISS index type: `IndexFlatL2`

## Troubleshooting

- **Ollama connection error:** Ensure Ollama is running with `ollama serve`.
- **Llama model is unavailable:** Run `ollama pull llama3.2:1b`.
- **No readable text found:** Use a PDF with extractable text. Scanned PDFs may require OCR.
- **Missing packages:** Run the package installation command again inside the activated virtual environment.
- **Slow first response:** The Sentence Transformers model may be downloading or initializing on the first run.

## Author

Himani Ramesh Salunkhe

## License

No license has been specified for this repository.
