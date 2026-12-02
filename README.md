# ⚖️ AI Legal Assistant for Indian Laws

An AI-powered legal information assistant that uses **Retrieval-Augmented Generation (RAG)** to answer questions related to Indian laws and legal provisions.

The system combines Large Language Models (LLMs), document retrieval and conversational AI to provide context-grounded responses based on a collection of Indian legal documents.

## 🚀 Project Overview

Understanding legal documents and finding relevant legal provisions can be challenging. This project aims to make Indian legal information more accessible through an interactive AI-powered application.

Users can ask legal questions through a Streamlit interface and receive responses generated using relevant information retrieved from the legal knowledge base.

## ✨ Key Features

- **AI-powered Legal Q&A:** Ask questions about Indian laws using natural language.
- **RAG-based Retrieval:** Retrieve relevant information from the legal document collection before generating responses.
- **Multiple Legal Documents:** Supports a knowledge base covering:
  - Constitution of India
  - Information Technology Act (IT Act)
  - Bharatiya Nyaya Sanhita (BNS)
  - Bharatiya Nagarik Suraksha Sanhita (BNSS)
  - Bharatiya Sakshya Adhiniyam (BSA)
- **Conversational Interface:** Interact through a Streamlit-based chat interface.
- **Chat Memory:** Maintain conversational context.
- **Document Upload:** Supports document upload through the application.
- **PDF Export:** Generate downloadable PDF reports of conversations.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Backend | FastAPI |
| AI Framework | LangChain |
| Workflow Orchestration | LangGraph |
| Vector Database | FAISS |
| LLM Provider | Groq (Llama 3 models) |
| Embeddings | Google Gemini |
| PDF Generation | FPDF |

## 🏗️ System Architecture

The application follows a frontend-backend architecture integrated with a RAG pipeline.

1. **User Interface:** Users submit legal queries through the Streamlit application.
2. **Backend Processing:** FastAPI receives requests and manages the application workflow.
3. **Document Retrieval:** Relevant information is retrieved from the FAISS vector database.
4. **LLM Processing:** The retrieved context is used by the language model to generate a response.
5. **Response Delivery:** The generated response is returned to the Streamlit interface.


## 🏗️ System Architecture

The application follows a frontend-backend architecture integrated with a RAG-based AI agent workflow.

### Architecture Diagram

```mermaid
flowchart TD
    U[User] --> UI[Streamlit Frontend]

    UI -->|HTTP Requests| API[FastAPI Backend]

    API --> MEM[Chat Memory]
    API --> WF[LangGraph Workflow]

    WF --> AG[Legal AI Agent]
    AG --> LLM[Groq LLM]

    AG -->|Tool Call| TOOL[Legal Retrieval Tool]
    TOOL --> RAG[RAG Service]

    RAG --> FAISS[(FAISS Vector Database)]
    FAISS -->|Retrieved Documents| AG

    AG -->|Final Answer| API
    API --> UI
    UI --> U

    PDF[Legal PDF Documents] --> LOAD[PyPDFLoader]
    LOAD --> SPLIT[Text Splitting]
    SPLIT --> EMB[Gemini Embeddings]
    EMB --> FAISS
```

### Query Processing

1. The user submits a legal query through Streamlit.
2. Streamlit forwards the query to the FastAPI backend.
3. FastAPI incorporates relevant conversation history.
4. LangGraph invokes the legal AI agent.
5. The agent can call the legal document retrieval tool.
6. The RAG service retrieves relevant chunks from FAISS.
7. The retrieved context is provided to the agent for response generation.
8. The final response is returned to the Streamlit interface.

### Document Ingestion

Uploaded legal PDFs are processed using PyPDFLoader and RecursiveCharacterTextSplitter. Gemini embeddings are generated and stored in the FAISS vector database for subsequent retrieval.

## 📁 Project Structure

```text
AI-Legal-Assistant-India/
│
├── App/
│   ├── agents/
│   ├── prompts/
│   ├── services/
│   ├── workflows/
│   └── main.py
│
├── data/
│   ├── bns.pdf
│   ├── bnss.pdf
│   ├── bsa.pdf
│   ├── constitution_of_India.pdf
│   └── it_act.pdf
│
├── fonts/
│
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.11 or newer
- Git
- Groq API key
- Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/dhruvakalunkhe-hub/AI-Legal-Assistant-India.git

cd AI-Legal-Assistant-India
```

### 2. Create a virtual environment

```bash
python -m venv myenv
```

Activate it:

**Windows:**
```bash
myenv\Scripts\activate
```

**Linux / macOS:**
```bash
source myenv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root and configure the required API credentials:

```env
GROQ_API_KEY=your_groq_api_key
GEMINI_API_KEY=your_gemini_api_key
```

Never upload API keys or the `.env` file to GitHub.

### 5. Start the FastAPI backend

Open a terminal in the project root and execute:

```bash
uvicorn App.main:app --reload
```

### 6. Start the Streamlit frontend

Open a second terminal, activate the same virtual environment and execute:

```bash
streamlit run app.py
```

The application should open in your browser at:

```text
http://localhost:8501
```

The frontend communicates with the backend running locally on port 8000.

## 🔐 Security and Disclaimer

- API credentials should be stored securely in environment variables.
- AI-generated responses may contain inaccuracies or incomplete information.
- Always verify important legal information against official legal sources.
- This application is intended for educational and informational purposes only. It does not provide professional legal advice or replace consultation with a qualified lawyer.

## 🔮 Future Improvements

- Integration of additional Indian legal resources.
- Improved retrieval accuracy and document processing.
- Multilingual legal query support.
- Enhanced legal document search and summarization.
- Deployment as an accessible web application.

## 👥 Original Project and Attribution

This repository is a fork of the original project:

[Dhanashree7777/AI-Legal-Assistant-India](https://github.com/Dhanashree7777/AI-Legal-Assistant-India)

The project originated as a collaborative college project. Please refer to the original repository for its development history and contributors.

---

**Note:** This is an academic project and is not a substitute for professional legal consultation.
