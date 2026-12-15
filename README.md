
# Smart Campus AI

## Project Introduction
Smart Campus AI is an intelligent college enquiry assistant
that helps students find college-related information using
Retrieval-Augmented Generation (RAG) and Large Language Models.

## Features
- Student & Admin login (bcrypt password hashing + session)
- Student enquiry chatbot (RAG + Gemini) with source (PDF name + page)
- Hindi / Hinglish / English questions, follow-up question support
- Multiple college PDFs (upload, delete, re-index)
- Chat history saved in database
- Admin dashboard: add/delete students, top questions, unanswered questions
- Mobile-friendly interface (PWA)

## Technology Stack
- Python
- FastAPI
- HTML
- CSS
- JavaScript
- ChromaDB
- LangChain
- LLM API
- SQLite / MySQL (SQLAlchemy)

## Installation

Install dependencies:

    py -3.12 -m pip install -r requirements.txt

Run the application:

    py -3.12 -m uvicorn app.main:app --reload

MySQL: run setup_mysql.sql once, fill DB_* values in .env, then test:

    py -3.12 -m app.check_db

First time setup (creates tables + demo student):

    py -3.12 -m app.create_tables

Open in browser:

    http://127.0.0.1:8000

## Project Modules
1. Authentication Module
2. Admin Module
3. Student Module
4. Document Management Module
5. RAG Module
6. LLM Module
7. Chat History Module
