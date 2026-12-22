# Hi, I'm Praveen 👋

Computer Science graduate from Bengaluru, looking for my first role as a **Software Engineer** (Python / Backend / AI). I like building small, working things end to end: an API, a database behind it, and an LLM when it actually helps.

📍 Bengaluru, India (open to Onsite, Hybrid, Remote)
🎓 B.E. Computer Science & Engineering, Atria Institute of Technology (VTU), 2026, CGPA 8.2/10
🗣️ English, Kannada
💼 Open to: Software Engineer · Python / Backend Developer · AI Engineer · Apprenticeships

---

## Featured projects

### [Sourcewise](https://github.com/Praveen-bhadakambi/sourcewise): permission-aware Q&A over internal documents
A RAG assistant for company knowledge bases. Employees ask questions and get answers with citations, and they only see answers drawn from documents they're allowed to access.
- Hybrid retrieval over PostgreSQL with pgvector, running in Docker
- Answers generated through Groq, with source citations (including PDF page numbers)
- Says "not found" when the documents don't cover the question, instead of guessing
- JWT login with role checks, so retrieval respects each user's department and permissions
- 119 automated tests, including tests for the permission rules
- Chat-style web interface with dark mode and a mobile layout

`Python` `FastAPI` `PostgreSQL` `pgvector` `Docker` `Groq` `JWT`

*Still in progress. Evaluation set and documentation are next.*

### [AI Accountant](https://github.com/Praveen-bhadakambi/ai-accountant): finance Q&A on Telegram
A Telegram bot that answers plain-English financial questions about a restaurant chain, using a dataset of 8 Bengaluru outlets (Sep–Nov 2026).
- Ingestion pipeline that loads and validates the raw data into SQLite
- Calculation engine for the numbers, with money handled using Decimal to avoid rounding errors
- LLM layer (Groq) that works out what the user is asking
- Tested with Pytest

`Python` `FastAPI` `Pandas` `SQLAlchemy` `SQLite` `Telegram Bot API` `Groq` `Pydantic` `Pytest`

---

## Other projects

### [Text-to-SQL Query Agent](https://github.com/Praveen-bhadakambi/text-to-sql-agent)
Ask a question in plain English, get back a SQL query and its results.
- FastAPI backend with 9 endpoints, Groq LLaMA 3.1 for query generation, SQLite for storage
- Reads the database schema dynamically so the model always sees the current tables
- SQL safety validator that blocks 8 destructive operations and allows SELECT only
- Per-IP rate limiting, query history, CSV export, and a usage analytics endpoint

`Python` `FastAPI` `Groq` `SQLite` `Pydantic`

### [Resume Keyword Matcher](https://github.com/Praveen-bhadakambi/resume-keyword-matcher)
Compares a resume against a job description and scores how well they match. Built during my internship at SuprMentr.
- Combines TF-IDF with SentenceTransformer embeddings and cosine similarity
- Handles multiple resume file formats
- FastAPI service with a Streamlit front end

`Python` `FastAPI` `Streamlit` `SentenceTransformers` `scikit-learn`

### [URL Shortener](https://github.com/Praveen-bhadakambi/url-shortener-flask)
A Flask and SQLite URL shortener, built as part of my final-year coursework.

`Python` `Flask` `SQLite`

---

## Open source contributions

- [foundf #12](https://github.com/chengfengxu1994/foundf/pull/12): migrated the FastAPI app to the lifespan event handler (issue #5)
- [inptdesk #8](https://github.com/Anaximandr0s/inptdesk/pull/8): fixed the ticket ID parser and added tests (issue #4)

---

## Tech I work with

| | |
|---|---|
| **Languages** | Python, SQL |
| **Backend** | FastAPI, Flask, REST APIs, JWT auth |
| **AI / ML** | LLM APIs (Groq), RAG, SentenceTransformers, spaCy, scikit-learn |
| **Data** | PostgreSQL (pgvector), SQLite, SQLAlchemy, Pandas |
| **Tools** | Git, GitHub, Docker, VS Code, Pytest, Telegram Bot API |

---

## Currently

- Building and documenting **Sourcewise**
- Sharpening **SQL** and **data structures & algorithms** with regular practice on [LeetCode](https://leetcode.com/u/praveenb_dev/)

---

## Background

- Intern at SuprMentr, where I built the Resume Keyword Matcher
- Participated in a hackathon during college
- Optum STEM Scholarship recipient

---

## Certifications

- Oracle Cloud Infrastructure AI Foundations Associate
- Google AI Essentials
- Google / Kaggle 5-Day Gen AI Agents Intensive
- Infosys Springboard: Applied Generative AI
- Anthropic AI Fluency Framework Foundations

---

## Let's connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-praveen--bhadakambi-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/praveen-bhadakambi/)
[![Email](https://img.shields.io/badge/Email-praveenbhadakambi@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:praveenbhadakambi@gmail.com)
[![LeetCode](https://img.shields.io/badge/LeetCode-praveenb__dev-FFA116?style=flat-square&logo=leetcode&logoColor=white)](https://leetcode.com/u/praveenb_dev/)

Happy to talk about backend work, AI engineering, or anything I could learn from. Feel free to reach out.
