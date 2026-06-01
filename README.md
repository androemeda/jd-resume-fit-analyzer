# JD-Resume Fit Analyzer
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

## Tech Stack
- n8n (self-hosted)
- OpenAI GPT-4o-mini
- JavaScript (Code nodes)