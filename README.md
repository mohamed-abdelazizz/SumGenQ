# SumGenQ

> Graduation project — Faculty of Computers and Artificial Intelligence, Cairo University (AI Department).

**An AI-powered learning platform that summarizes, explains, quizzes, and reads aloud any text.**

SumGenQ combines NLP, Retrieval-Augmented Generation (RAG), and Text-to-Speech into one unified web platform to help students and self-learners understand long content faster and retain it better.

---

## ✨ Features

### 📝 Text Summarization

Paste any text and get a summary in seconds.

- **Choose your model:** Gemini API, BART-large-CNN (pretrained or LoRA fine-tuned), T5-small (LoRA fine-tuned), or Pegasus-CNN/DailyMail.
- **Choose your style:** a regular paragraph summary or bullet key points.
- **Summary statistics** are shown with each result.
- **Listen to it:** every summary can be played back through Text-to-Speech.

### 📄 Document & URL Summarization

Turn long documents and web pages into a detailed summary.

- Upload **PDF, DOCX, or TXT** files, or paste a **URL**.
- The analyzed document can be viewed with **highlights and contextual insights**.
- Summaries are saved to your account so you can come back to them.

### 💬 Chatbot Q&A (RAG)

Ask questions about the document you uploaded instead of re-reading it.

- Your document is split into chunks, embedded, and stored in a **Chroma** vector database.
- For each question, the most relevant chunks are retrieved (cosine similarity) and passed to **Gemini**, so answers are grounded in your document.
- Chat conversations are saved.

### 🧠 Quiz Generation

Test yourself on what you just read.

- Generates **multiple-choice** (4 options), **True/False**, and **essay** questions from your uploaded content.
- **Take the quiz**, then submit your answers.
- See your **results**, then **download** the quiz with the correct answers and your answers, or **retry** with a new quiz.

### 🔊 Text-to-Speech

Listen to summaries as natural-sounding audio.

### 🕘 History

Revisit your previous **summaries, book/document summaries, chatbot conversations, and quizzes** any time.

### 🔐 Secure Authentication

- Sign up with **OTP verification** (up to three attempts).
- **JWT-based** sessions and secure logout.

---

## 🤖 Models & Approach

**Text summarization** (user-selectable):

- Gemini API
- BART-large-CNN — pretrained and fine-tuned with LoRA
- T5-small — fine-tuned with LoRA
- Pegasus-CNN/DailyMail — pretrained

Fine-tuning uses **LoRA (PEFT)** on the CNN/DailyMail dataset to adapt the models efficiently without updating all parameters.

**Document summarization & chatbot:** RAG pipeline with chunking, embeddings, a **Chroma** vector database (cosine similarity), and LangChain's _stuff_ chain feeding **Gemini**.

**Quiz generation:** LLM-driven question generation from the uploaded content.

---

## 🛠️ Tech Stack

- **Frontend:** Angular, Bootstrap 5, RxJS
- **Backend:** Flask + FastAPI, PostgreSQL, JWT auth
- **AI / NLP:** Hugging Face Transformers, PEFT/LoRA, LangChain, ChromaDB, Gemini API
- **TTS:** pyttsx3

---

## 📁 Repository Structure

```
SumGenQ/
├── Documentation/
│   └── SumGenQ_Documentation.pdf
├── Presentation/
│   └── SumGenQ_Presentation.pptx
├── Demo/
│   └── SumGenQ_Demo.mp4
└── README.md
```

- 📘 [Documentation (PDF)](Documentation/SumGenQ_Documentation.pdf)
- 📊 [Presentation (PPTX)](Presentation/SumGenQ_Presentation.pptx)
- 🎬 [Demo Video (MP4)](Demo/SumGenQ_Demo.mp4)

---

## 👥 Team

**Supervisor:**

- Dr. Asmaa Ahmed E. Osman — [LinkedIn](https://www.linkedin.com/in/asmaa-a-osman/)

**Members:**

- Mohamed Ahmed Abd El-aziz
- Mohamed Mahmoud Hussein
- Abdelkhalek Mohamed Ali
- Ahmed Osama Fawzy
- Noor Alain Khaled Almatari
