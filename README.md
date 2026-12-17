
<h1 align="center">BuildMentor AI</h1>

<h3 align="center">
AI-Powered Project Planning, Evaluation & Technical Mentorship
</h3>

<p align="center">
Transform project ideas into structured, actionable development roadmaps.
</p>

<p align="center">
  <a href="https://buildmentor-ai.streamlit.app/">
    <img src="https://img.shields.io/badge/Live_Application-Launch-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/nishant-kumar-80b8a1260/">
    <img src="https://img.shields.io/badge/Developer-LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Google_Gemini-4285F4?style=flat-square"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/Generative_AI-512BD4?style=flat-square"/>
  <img src="https://img.shields.io/badge/Status-Prototype-orange?style=flat-square"/>
</p>

---

## Project Overview

BuildMentor AI is an independent AI-powered project mentorship prototype designed to help students and aspiring developers plan, evaluate and improve their technical projects.

The application combines structured project planning, automated evaluation and interactive technical guidance through a bounded agentic workflow powered by Google Gemini.

## Problem Statement

Students often have interesting project ideas but struggle with:

- Converting ideas into actionable development plans.
- Selecting appropriate technologies and architectures.
- Breaking complex projects into manageable milestones.
- Identifying technical risks and knowledge gaps.
- Evaluating the quality and feasibility of project plans.
- Finding structured technical guidance during development.

General-purpose AI assistants can provide useful answers, but students may still need a consistent, structured project development workflow.

## Proposed Solution

BuildMentor AI provides a dedicated interface that guides users from project ideation to technical planning and evaluation.

The application adapts its guidance according to the user's project idea, skill level and available timeline.

---

## Key Features

| Feature | Description |
|---|---|
| Project Planner | Generates structured development roadmaps |
| Project Evaluator | Reviews the quality of generated plans |
| Automated Revision | Revises and reviews plans once when the evaluation score is below the configured threshold |
| Technical Mentor | Provides AI-generated technical guidance |
| Architecture Recommendations | Suggests suitable technical components and approaches |
| Personalised Planning | Adapts guidance to skill level and timeline |
| Model Fallback | Supports alternative Gemini models |
| JSON Export | Enables structured project output export |

---

## System Architecture

```mermaid
flowchart TD
    A[Student Project Idea] --> B[Streamlit Interface]
    B --> C[Skill Level and Timeline]
    C --> D[Gemini Project Planner]
    D --> E[Validated Project Plan]
    E --> F[Gemini Project Reviewer]
    F --> G{Score below 80?}
    G -->|Yes| H[Revise Plan Once]
    H --> I[Review Revised Plan]
    G -->|No| J[Final Project Roadmap]
    I --> J
    J --> K[Display and JSON Export]

    L[Technical Question] --> M[Technical Mentor]
    M --> N[Gemini API]
    N --> O[Technical Guidance]
```

### How the Workflow Works

1. The user enters a project idea.
2. The user selects their skill level and timeline.
3. The Gemini planner generates a structured project plan.
4. The generated plan is validated against a defined schema.
5. The reviewer evaluates the plan and provides feedback.
6. If the score is below 80, the application revises the plan once and evaluates it again.
7. The final result is displayed to the user and can be exported.

The technical mentor operates through a separate LLM call.

This is a bounded agentic workflow rather than a fully autonomous multi-agent system.

---

## Application Screenshots

### 1. AI Project Planner

Students enter their project idea, skill level and preferred timeline to generate a structured development plan.

![AI Project Planner](screenshots/project-planner.png)

### 2. Generated Project Roadmap

A step-by-step development roadmap with milestones and implementation guidance.

![Project Roadmap](screenshots/project-roadmap.png)

### 3. AI Project Evaluation

An AI-powered review dashboard highlighting project strengths, suggested improvements and indicative quality scores.

![Project Evaluation](screenshots/project-evaluation.png)

### 4. Technical Mentor

Students can ask technical questions, submit code snippets and describe development errors.

![Technical Mentor](screenshots/technical-mentor.png)

### 5. Technical Guidance and Debugging

AI-generated explanations, diagnostic steps and suggested solutions to technical problems.

![Technical Guidance](screenshots/technical-guidance.png)

## Application Modules

### 1. Project Planner & Evaluator

Converts project ideas into structured development plans and provides AI-generated evaluation and improvement suggestions.

### 2. Technical Mentor

Allows users to ask technical questions related to project development, architecture, implementation and troubleshooting.

### 3. How It Works

Provides an explanation of the application workflow and its underlying approach.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application logic and workflow implementation |
| Streamlit | Interactive web application interface |
| Google Gemini API | AI-powered planning, evaluation and mentoring |
| Prompt Engineering | Structured instructions for language models |
| Schema Validation | Validation of generated structured outputs |
| JSON | Structured data representation and export |
| Git | Version control |
| GitHub | Source code hosting |
| Streamlit Community Cloud | Application hosting |

---

## Repository Structure

```text
BuildMentor-AI/
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

| File | Purpose |
|---|---|
| app.py | Main application and AI workflow |
| requirements.txt | Python dependencies |
| README.md | Project documentation |
| .gitignore | Excludes selected local files from version control |

---

## Getting Started

### Prerequisites

- Python
- Git
- Internet connection
- Google Gemini API key

Obtain a Gemini API key from:

https://aistudio.google.com/apikey

### Step 1: Clone the Repository

```bash
git clone https://github.com/NishantKumarTech/BuildMentor-AI.git
cd BuildMentor-AI
```

### Step 2: Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 3: Run the Application

```bash
python -m streamlit run app.py
```

### Step 4: Configure the API Key

Enter your Gemini API key in the application sidebar.

Select an available Gemini model and enable model fallback if required.

---

## Live Demonstration

Access the deployed application:

**https://buildmentor-ai.streamlit.app/**

### Example Project Idea

Build a RAG assistant that answers questions about course PDFs with citations.

- Skill level: Beginner
- Timeline: 2 weeks

The application generates a development roadmap for the proposed project and evaluates its quality.

Note: BuildMentor AI provides guidance for building a RAG application. It does not itself implement a RAG retrieval pipeline.

---

## Deployment

The application is hosted using Streamlit Community Cloud.

Deployment components:

- GitHub repository
- Main branch
- app.py entry point
- requirements.txt dependencies

API credentials must never be committed to the public repository.

---

## Testing & Verification

Recommended test scenarios:

- Valid project idea
- Empty project input
- Missing or invalid API key
- API quota and model availability errors
- Project evaluation and revision branches
- Technical mentor questions
- JSON export functionality
- Model fallback behaviour

---

## Security & Responsible AI

- Never commit API keys to GitHub.
- Use non-sensitive sample project information.
- API keys and inputs are processed by the application server for Gemini requests.
- Shared API credentials may consume the owner's API quota.
- AI-generated recommendations require human verification.
- Evaluation scores are AI-generated feedback, not verified academic grades.

---

## Current Limitations

- AI responses depend on model availability and output quality.
- The application requires access to a Gemini API.
- Evaluation scores are subjective.
- No persistent database or user authentication is implemented.
- No RAG retrieval pipeline is implemented.
- No autonomous code execution is implemented.
- The application is an independent prototype, not an official educational institution product.

---

## Future Development Roadmap

Potential improvements include:

- User authentication and personalised accounts
- Persistent project history
- Interactive milestone tracking
- Project progress dashboards
- Document-based technical guidance using RAG
- Additional model integrations
- Enhanced evaluation and testing
- Improved user experience

These features represent future development possibilities and are not currently implemented.

---

## Developer

**Nishant Kumar**

AI & Data Science | Generative AI | Technology & Project Management

Interested in developing practical AI applications and connecting technology with real-world problems.

- [LinkedIn](https://www.linkedin.com/in/nishant-kumar-80b8a1260/)
- [GitHub](https://github.com/NishantKumarTech)
- [Live Application](https://buildmentor-ai.streamlit.app/)

---

<p align="center">
  <b>BuildMentor AI</b><br/>
  From project ideas to structured execution.
</p>
