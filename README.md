# 🧠 TextSummarizerAI

A FastAPI-based web application for automatic text summarization using a fine-tuned **T5 Transformer model**. The application accepts long text input and generates concise, meaningful summaries through an interactive web interface.

---

## 🚀 Features

- ✅ Transformer-based text summarization (T5 Model)
- ✅ FastAPI backend
- ✅ Jinja2 HTML templating
- ✅ Clean web interface
- ✅ Real-time summary generation
- ✅ Lightweight deployment-ready structure

---

## 🏗️ Tech Stack

- **Backend:** FastAPI
- **Model:** T5 Transformer
- **NLP Library:** Hugging Face Transformers
- **Deep Learning:** PyTorch
- **Frontend:** HTML + Jinja2 Templates
- **Server:** Uvicorn

---

## 📂 Project Structure
TextSummarizerAI/
│
├── app.py
├── templates/
│ └── index.html
├── summary_model/ # (model files - excluded from GitHub)
└── .gitignore

## Install Dependencies
pip install fastapi uvicorn transformers torch jinja2

## ▶️ Run the Application
uvicorn app:app --reload

## 🧠 Model Information

The project uses a fine-tuned T5 Transformer model for abstractive text summarization.

⚠️ Model weights are excluded from GitHub due to size limits.

You can:

Download pretrained T5 from Hugging Face, or
Add your own fine-tuned model inside summary_model/.

## 📸 Application Demo

![Text Summarizer Demo](demo.png)