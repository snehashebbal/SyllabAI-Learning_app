# Syllab AI - Your Syllabus. Understood

**A Syllabus-Aligned AI Learning and Exam-Preparation Platform**

Upload your own notes or textbooks, pick your exam, and get answers in the format *your* school, board or university expects, grounded only in *your* study material.

> Second-year-style academic project, Dept. of AI & Data Science, CMR Institute of Technology, Bengaluru (VTU), 2026-2027.

---

## The Problem

Students preparing for school boards, NEET, or university exams (like VTU) rarely get answers that match their institution's expected format and depth. Generic internet answers and general-purpose AI tools:

- are not linked to the student's own notes,
- are often written at the wrong depth or beyond the syllabus,
- give students no secure, exam-like place to practise,
- explain doubts in plain text only, which doesn't always help retention.

## Features

| Feature | What it does |
|---|---|
| **Secure accounts** | Login via Supabase Auth. Every student's files and results are stored separately and never mixed. |
| **Grade / exam selection** | Choose a grade or exam (e.g. NEET, VTU UG) so answers follow the right format. |
| **Upload study material** | Supports PDF, DOCX and image files. |
| **Syllabus-grounded Q&A** | Answers generated from your uploaded material, with typeset equations for maths and physics. |
| **Locked quiz mode** | Exam-like conditions: no going back, restricted navigation, warnings if you leave the window. |
| **Doubt explainer** | Explains concepts with flowcharts and mind maps, plus an analogy, key points and "Test yourself" recall questions. |

## How It Works: "Extract Once, Retrieve Many Times"

Early versions sent the whole uploaded file to the AI on every question, which was slow and caused more errors. The final design reads the file **once**, stores it in small chunks, and sends only the relevant chunks per question.

```
 UPLOAD (once)                          ASK (every time)
 ─────────────                          ────────────────
 Student uploads file                   Student asks a question
        │                                      │
        ▼                                      ▼
 Extract text                           Fetch relevant chunks
 (unpdf / mammoth / multimodal)         from Supabase
        │                                      │
        ▼                                      ▼
 Split into chunks                      Build prompt:
        │                               question + chunks + subject + exam format
        ▼                                      │
 Save in Supabase                              ▼
 (materials + material_chunks)          Groq LLM generates answer
                                               │
                                               ▼
                                        Display answer with typeset equations
```

### Doubt explainer pipeline

1. Student types a doubt and picks flowchart, mind map, or "let AI choose".
2. Server route `/api/doubt/explain` asks the LLM for a **fixed JSON** reply: title, explanation, analogy, key points, recall questions, and Mermaid diagram code.
3. The browser renders the diagram with **Mermaid**, so no images are generated or stored.
4. If the diagram code fails to render, the error is sent back to the model to fix it (up to 2 retries). If it still fails, the text explanation is shown so the student always gets an answer.
5. Every doubt is saved in the `doubts` table so it can be reopened without calling the AI again.

## Architecture

Layered web architecture:

- **Presentation layer:** Next.js + React (login, upload, Q&A, quiz, doubt explainer, dashboard)
- **Application layer:** auth handler, file processor, text chunker, chunk retriever, prompt and quiz builder
- **AI layer:** Groq API (large language model with text and image input)
- **Data layer:** Supabase (auth, `materials`, `material_chunks`, quizzes, attempts, doubts)

### Database (simplified)

```
students ──1:N── materials ──1:N── material_chunks
                     │
                     └──1:N── quizzes ──1:N── quiz_attempts
```

Every record is linked to the student who created it, and access rules ensure one student can never read another student's data.

## Tech Stack

| Area | Technology |
|---|---|
| Language | TypeScript |
| Framework | Next.js with React |
| Database and Auth | Supabase (hosted PostgreSQL) |
| LLM provider | Groq API |
| PDF extraction | [unpdf](https://github.com/unjs/unpdf) |
| DOCX extraction | [mammoth.js](https://github.com/mwilliamson/mammoth.js) |
| Image input | Multimodal model input |
| Diagrams | [Mermaid](https://mermaid.js.org) |

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- A [Supabase](https://supabase.com) project
- A [Groq](https://console.groq.com) API key

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/snehashebbal/SyllabAI-Learning_app.git
cd SyllabAI-Learning_app

# 2. Install dependencies
npm install

# 3. Create your environment file
cp .env.example .env.local
```

### Environment variables

Add your keys to `.env.local`. (Variable names below are the usual ones; match them to your `.env.example`.)

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
GROQ_API_KEY=your_groq_api_key
```


### Database setup

Create the tables in your Supabase project (students, `materials`, `material_chunks`, `quizzes`, `quiz_attempts`, `doubts`) and enable row-level access rules so each student can only read their own rows.

### Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).



## Results

Measured during development on a small test group:

| Metric | Value |
|---|---|
| Average answer generation time | 5-7 seconds |
| Text extraction success (PDF / DOCX / image) | 13/15 (87%) |
| Answer relevance (student rating) | 4.2 / 5 |
| Quiz question quality (student rating) | 4.0 / 5 |

## Known Limitations

- Not yet tested with many students at the same time; AI provider limits and the database plan also affect scale.
- Metrics come from a small sample.
- The locked quiz is exam-*like* (it warns when you leave the window), not a fully proctored exam.

## Future Scope

- **Competency-gap diagnostic quiz** that recommends what to study next
- **AI-generated video and audio explanations**


## Research Background

- Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*, NeurIPS 2020, the basis for chunk retrieval
- Roediger and Karpicke, *Test-Enhanced Learning*, 2006, the basis for the quiz module
- Mayer, *Multimedia Learning*, 2009, the basis for the visual doubt explainer
- Bloom, *The 2 Sigma Problem*, 1984, the case for on-demand personal tutoring
- Kasneci et al., *ChatGPT for Good?*, 2023, the opportunities and risks of LLMs in education

## Team

| Name | USN |
|---|---|
| Preethi | 1CR25AD080 |
| Sneha S Hebbal | 1CR25AD118 |
| Soumya | 1CR25AD120 |

**Guide:** Prof. Roma Kudale, Assistant Professor, Dept. of AI & DS, CMRIT

**Institution:** CMR Institute of Technology, Bengaluru, affiliated to Visvesvaraya Technological University (VTU), Belagavi

---

<p align="center">Made by students, for students.</p>
