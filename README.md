# 🎥 Tube Chat AI

Tube Chat AI is a Retrieval-Augmented Generation (RAG) application that allows users to chat with the content of any YouTube video using its transcript. Simply enter a YouTube Video ID, and the application retrieves the transcript, converts it into embeddings, stores it in a vector database, and answers your questions using Google's Gemini model.

> This project was built as a learning milestone to understand the complete RAG pipeline using LangChain.

---

## 🚀 Features

- 📺 Chat with any YouTube video using its transcript
- 🔍 Semantic search using vector embeddings
- 🧠 Context-aware answers powered by Google Gemini
- ⚡ Fast retrieval using Chroma Vector Database
- 💬 Interactive chat interface built with Streamlit
- 📝 Clean, concise, and context-grounded responses

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| Language | Python |
| UI | Streamlit |
| LLM | Google Gemini |
| Framework | LangChain |
| Embeddings | Hugging Face (all-MiniLM-L6-v2) |
| Vector Database | ChromaDB |
| Transcript Source | YouTube Transcript API |

---

## 🏗️ How It Works

```text
          YouTube Video
                 │
                 ▼
      YouTube Transcript API
                 │
                 ▼
        Transcript Extraction
                 │
                 ▼
     RecursiveCharacterTextSplitter
                 │
                 ▼
     Hugging Face Embeddings
                 │
                 ▼
          Chroma Vector DB
                 │
                 ▼
            Retriever
                 │
                 ▼
         LangChain Pipeline
                 │
                 ▼
          Google Gemini LLM
                 │
                 ▼
          Contextual Answer
```

---

## 📸 Application Preview

> Add screenshots here.

- Home Screen
- Video Loading
- Chat Interface
- Response Generation

---

## 📂 Project Structure

```text
TubeChat-AI/
│
├── youtube_db/              # Chroma Vector Database
├── app.py                   # Main Streamlit application
├── requirements.txt
├── .env
├── README.md
└── assets/
    └── screenshots/
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/TubeChat-AI.git

cd TubeChat-AI
```

---

### Create a Virtual Environment

#### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

#### macOS/Linux

```bash
python3 -m venv venv

source venv/bin/activate
```

---

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

### Configure Environment Variables

Create a `.env` file.

```env
GOOGLE_API_KEY=YOUR_GOOGLE_API_KEY
```

---

### Run the Application

```bash
streamlit run app.py
```

---

## 💡 Usage

1. Copy the YouTube Video ID.
2. Paste it into the application.
3. Click **Load Video**.
4. Wait for transcript processing.
5. Ask questions related to the video.
6. Receive context-aware answers generated from the transcript.

---

## 📚 What I Learned

Building this project helped me understand the practical implementation of Retrieval-Augmented Generation (RAG).

Some of the concepts I explored include:

- Working with the YouTube Transcript API
- Document preprocessing
- Text chunking strategies
- Embedding generation
- Vector databases
- Semantic retrieval
- Prompt engineering
- LangChain pipelines
- Streamlit application development
- Integrating Google Gemini with LangChain

---

## 🚧 Challenges Faced

Some interesting challenges while building this project:

- Handling videos without available transcripts
- Managing different transcript languages
- Splitting long transcripts into meaningful chunks
- Retrieving only the most relevant context
- Preventing hallucinations by grounding responses in retrieved content
- Managing API errors and improving the user experience

Each challenge helped deepen my understanding of how modern RAG systems work.

---

## 🔮 Future Improvements

- Support YouTube URLs directly
- Chat memory
- Timestamp citations
- Multiple video support
- Streaming responses
- Better UI/UX
- Source chunk highlighting
- FAISS support
- Conversation export
- Deployment on Streamlit Community Cloud

---

## 🤝 Contributing

Contributions, suggestions, and feedback are always welcome.

Feel free to fork the repository and open a pull request.

---

## 📬 Connect With Me

**Kabir Bhardwaj**

- LinkedIn: https://www.linkedin.com/in/kabir-bhardwaj260506/
- GitHub: https://github.com/Kxbir31

---

## ⭐ If you found this project helpful...

Consider giving it a **Star ⭐** on GitHub. It motivates me to continue building and learning.
