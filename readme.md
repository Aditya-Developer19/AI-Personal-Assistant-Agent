# 🤖 AlterEgo — Your AI-Powered Portfolio Assistant

> *"Don't just show who you are. Let them talk to who you are."*

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Gradio](https://img.shields.io/badge/Gradio-UI-FF7C00?style=flat&logo=gradio&logoColor=white)](https://gradio.app)
[![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?style=flat&logo=openai&logoColor=white)](https://openai.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🌟 What is AlterEgo?

Traditional portfolios are static. You scroll, you read, you forget.

**AlterEgo** is a conversational AI agent that represents *you* — answering questions about your background, projects, skills, and experience in your voice, 24/7. It reads your resume and LinkedIn profile as its knowledge base and responds like you would, using the power of LLMs.

And the best part? **The moment someone drops their contact info, you get a push notification on your phone. Instantly.**

No missed opportunities. Ever.

---

## ✨ Features

- 🧠 **Talks in your voice** — powered by your resume + LinkedIn PDF as context
- 💬 **Answers anything** — projects, skills, experience, tech stack, availability
- 📲 **Real-time phone alerts** — push notification the moment someone shares contact info
- ⚡ **Dual frontend** — FastAPI web interface + Gradio for local deployment
- 🎯 **Carefully crafted system prompt** — keeps responses accurate and in-character
- 🔌 **Easy to embed** — plug into any portfolio website

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Language** | Python 3.10+ |
| **AI / LLM** | OpenAI API / Gemini API |
| **Backend** | FastAPI |
| **Frontend** | Gradio + HTML/CSS/JS |
| **PDF Parsing** | PyPDF2 |
| **Notifications** | Push Notification Service (Pushover / Ntfy) |
| **Package Manager** | uv |

---

## 📁 Project Structure

```
alterEgo/
├── myself/
│   ├── resume.pdf               # Your resume (knowledge base)
│   └── linkedin profile pdf.pdf # Your LinkedIn export
├── app.py                       # Main application
├── .env                         # API keys (never commit this!)
├── .gitignore
├── pyproject.toml
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/alterEgo.git
cd alterEgo
```

### 2. Add your documents

Place your resume and LinkedIn PDF inside the `myself/` folder:

```
myself/
├── resume.pdf
└── linkedin profile pdf.pdf
```

> 💡 Export your LinkedIn profile as PDF from: LinkedIn → Me → View Profile → More → Save to PDF

### 3. Set up environment variables

Create a `.env` file in the root:

```env
OPENAI_API_KEY=your_openai_api_key_here
# or
GEMINI_API_KEY=your_gemini_api_key_here

# For push notifications
PUSH_NOTIFICATION_KEY=your_key_here
```

### 4. Install dependencies & run

```bash
uv sync
uv run app.py
```

---

## 💬 Example Conversations

```
User:  What projects has Aditya worked on?
Agent: Aditya has built TaskFlow Pro, a full-stack project management SaaS...

User:  What's his tech stack?
Agent: He's proficient in React, Node.js, FastAPI, MongoDB, PostgreSQL...

User:  Is he available for freelance work?
Agent: Yes! You can reach him at connect.adityachauhan@gmail.com...

User:  Here's my email — jane@company.com, would love to connect!
Agent: Perfect, I've noted that down! Aditya will get back to you soon. 🔔
       [Aditya receives a push notification on his phone instantly]
```

---

## 🔔 Push Notification Flow

```
Visitor shares contact info
         ↓
   Agent detects it
         ↓
 Triggers notification API
         ↓
  📲 Your phone buzzes
         ↓
  You never miss a lead
```

---

## 🗺️ Roadmap

- [x] Core conversational AI agent
- [x] Resume + LinkedIn as context
- [x] FastAPI + Gradio frontend
- [x] Real-time push notifications
- [ ] Full UI redesign
- [ ] Embed into portfolio website
- [ ] Chat history & analytics dashboard
- [ ] Voice mode support

---

## 🤝 Connect with Me

If you found this interesting or want to build something similar — let's talk.

- 📧 connect.adityachauhan@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/aditya-chauhan-96a360248)
- 🌐 Portfolio — coming soon with AlterEgo embedded!

---

## 📄 License

MIT License — feel free to fork and build your own AlterEgo.

---

<p align="center">
  <i>Built with curiosity, caffeine, and a belief that portfolios deserve better.</i> ☕
</p>