<img width="633" height="307" alt="Screenshot 2026-06-03 at 12 42 35 AM" src="https://github.com/user-attachments/assets/00a39470-b75e-413e-8ef8-c63a77e86221" /># JD-Resume Fit Analyzer
An agentic n8n workflow that analyzes how well a resume matches a job description using AI scoring and deterministic routing.

## Problem Statement
**User:** Students and job seekers applying for roles without knowing their actual fit.

**Pain Point:** People apply blindly, waste time, and get rejected without understanding why.

**Solution:** Paste a job description and resume and get an AI-generated fit score, gap analysis, and personalized career coaching feedback instantly.

**Output:** Fit category (Strong/Moderate/Weak), matched and missing skills, experience gap analysis, and actionable improvement suggestions.

## Workflow Overview

Form Input → AI Scoring → JSON Parser → IF Router (>=75) → IF Router (>=50) → Feedback Generator → Form Response

## Nodes Breakdown

| Node | Type | Purpose |
|---|---|---|
| On Form Submission | Trigger | Collects Name, Job Description, Resume from user |
| Message a Model (OpenAI) | AI | Scores resume vs JD, returns structured JSON with score, matched/missing skills, summary |
| Code in JavaScript | Deterministic | Parses raw JSON text from OpenAI into structured fields |
| IF (score >= 75) | Deterministic | Routes Strong Fit vs rest |
| IF1 (score >= 50) | Deterministic | Routes Moderate Fit vs Weak Fit |
| Strong/Moderate/Weak Fit Feedback | AI | Generates personalized coaching message based on fit category |
| Format Strong/Moderate/Weak Output | Deterministic | Extracts feedback text from OpenAI response |
| Show Strong/Moderate/Weak Result | Deterministic | Displays final result page to user |

## AI vs Deterministic Steps

**AI is used for:**
- Scoring the resume against the JD (0-100) with reasoning
- Extracting matched and missing skills
- Generating personalized coaching feedback per fit category

**Deterministic logic handles:**
- Parsing the JSON output from AI
- Routing based on score thresholds (>=75 = Strong, 50-74 = Moderate, less than 50 = Weak)
- Displaying the final response to the user

## Agentic Practices Demonstrated

- **Structured outputs:** AI returns strict JSON schema with score, matched_skills, missing_skills, experience_gap, summary
- **Role definition:** AI acts as a resume screening expert then as a career coach
- **Branching/routing:** Deterministic IF nodes route based on AI score
- **Tool use:** n8n Form trigger, OpenAI API, JavaScript Code nodes
- **Fallback handling:** Score thresholds ensure every submission lands in exactly one branch

## Sample Input and Output

**Input:**
- JD: Python Backend Developer, 2+ years, FastAPI/Django, PostgreSQL, Docker
- Resume: 1 year Flask experience, Python, REST APIs, Git, MySQL

**Output:**
- Score: 40/100 - Weak Fit
- Matched: Python, REST APIs, Git
- Missing: FastAPI, Django, PostgreSQL, Docker, AWS
- Feedback: Personalized 3-step learning plan to become job-ready in 3-6 months

## Screenshots

### Full Workflow Canvas
<img width="1149" height="339" alt="Screenshot 2026-06-03 at 12 39 51 AM" src="https://github.com/user-attachments/assets/8ee41771-f74a-4e11-aa71-d16f422f0e28" />
The complete n8n workflow showing all nodes from form trigger through AI scoring, deterministic routing, feedback generation, and final response.

### Form Input
<img width="954" height="684" alt="Screenshot 2026-06-03 at 12 41 58 AM" src="https://github.com/user-attachments/assets/a76c8f67-6fa0-4b79-aa55-0d6563617e15" />
The user-facing form where candidates enter their name, job description, and resume text.

### Strong Fit Result
<img width="635" height="303" alt="Screenshot 2026-06-03 at 12 42 50 AM" src="https://github.com/user-attachments/assets/3c5f9342-ca5f-4bd0-9eb6-ea2b51a6013b" />
Output for a candidate who scored above 75 — personalized encouraging feedback highlighting strengths and one improvement suggestion.

### Weak Fit Result
<img width="992" height="715" alt="Screenshot 2026-06-03 at 12 40 42 AM" src="https://github.com/user-attachments/assets/71a2742a-4463-474e-b7d7-916976066a16" />
Output for a candidate who scored below 50 — honest feedback with a concrete 3-step learning plan to become job-ready in 3-6 months.

## Tech Stack
- n8n (self-hosted)
- OpenAI GPT-4o-mini
- JavaScript (Code nodes)
