


# 🎓 AI-Based Academic Document Intelligence System using RAG and Ollama

A multi-modal AI-powered academic assistant that enables intelligent document understanding using Retrieval-Augmented Generation (RAG), local LLMs, and semantic search. The system allows users to upload documents, ask questions, generate question papers, analyze research papers, and use voice input.

---

## 🚀 Features

### 💬 AI Chat with Documents
- Ask questions from uploaded documents
- Context-aware responses using RAG
- Displays retrieved source chunks

### 📝 Question Paper Generator
- Generates MCQs, Short Answers, and Long Answers
- Difficulty levels: Easy / Medium / Hard
- Extracts questions from uploaded documents

### 📄 Research Paper Analyzer
- Extracts structured insights:
  - Title
  - Abstract
  - Methodology
  - Results
  - Conclusion
  - Keywords
  - Strengths
  - Limitations
  - Future Work

### 🎤 Voice Input Support
- Speak instead of typing queries
- Speech-to-text using Faster Whisper
- ChatGPT-style voice interaction

### 📂 Multi-format Document Support
- PDF files
- DOCX files
- Web URLs
- Scanned documents (OCR)

---

## 🧠 System Architecture

User Input (Text / Voice / File)  
↓  
Document Loader (PDF / DOCX / URL / OCR)  
↓  
Text Extraction  
↓  
Text Chunking (Sliding Window: 400 chars, overlap 50)  
↓  
Sentence Transformer Embeddings  
↓  
FAISS Vector Database  
↓  
Semantic Search (Top-K Retrieval)  
↓  
Context Injection  
↓  
Ollama LLM (Local Inference)  
↓  
Final AI Response  

---

## 🧰 Tech Stack

### Frontend
- Streamlit

### Backend (AI Engine)
- Ollama (Local LLM runtime)

### Embeddings
- Sentence Transformers

### Vector Database
- FAISS (Facebook AI Similarity Search)

### Document Processing
- PyMuPDF (PDF parsing)
- python-docx (Word documents)
- pytesseract (OCR)
- BeautifulSoup4 (Web scraping)
- requests

### Speech Processing
- Faster Whisper
- streamlit-mic-recorder

### Data Processing
- NumPy
- Pandas
- Pickle

---

## 📁 Project Structure

```

academic-rag/
│
├── app.py
├── requirements.txt
│
├── modules/
│   ├── document_loader.py
│   ├── text_splitter.py
│   ├── vector_store.py
│   ├── rag_pipeline.py
│   ├── llm.py
│   ├── question_generator.py
│   ├── research_analyzer.py
│   ├── audio_loader.py
│
├── utils/
│   └── config.py
│
├── data/
│   └── faiss_index/
│
└── README.md

````

---

## ⚙️ Installation

### 1. Clone repository
```bash
git clone https://github.com/your-username/academic-rag.git
cd academic-rag
````

### 2. Create virtual environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Install Ollama

Download: [https://ollama.com](https://ollama.com)

Pull model:

```bash
ollama pull llama3
```

### 5. Run application

```bash
streamlit run app.py
```

---

## 🧠 How It Works

1. Upload documents (PDF/DOCX/URL/Audio)
2. Extract text from files
3. Split text into chunks (400 chars + overlap)
4. Generate embeddings using Sentence Transformers
5. Store vectors in FAISS index
6. User asks a question
7. Similar chunks retrieved using FAISS
8. Context sent to Ollama LLM
9. AI generates final grounded answer

---

## 🔍 RAG Pipeline

Query → Embedding → FAISS Search → Context Retrieval → Prompt → Ollama LLM → Answer

---

## 🎤 Voice Feature Flow

Microphone Input → Whisper STT → Text → RAG Pipeline → Response

---

## 📊 Future Improvements

* Hybrid search (BM25 + FAISS)
* Multi-document reasoning
* Cloud deployment (AWS / Azure)
* Chat memory system
* Fine-tuned domain LLMs
* Better UI/UX enhancements

---

## 🧪 Use Cases

* Academic research assistant
* Exam preparation tool
* Paper summarization system
* Question generation for teachers
* Intelligent document Q&A system

---

## 👩‍💻 Author

Manasi Bhangale

---

## 📜 License

This project is for educational purposes only.

---

## ⭐ Acknowledgements

* Ollama for local LLM inference
* HuggingFace Sentence Transformers
* FAISS by Facebook AI
* Streamlit community

