AI Career Prep Agent

"AI Career Prep Agent" (logo.png)

An AI-powered career preparation assistant that helps job seekers prepare for company-specific interviews.

Upload your resume and enter a company name and job role. The agent researches the company, analyzes your resume, calculates a skill match score, and generates a personalized preparation plan.

Live Demo

"Try AI Career Prep Agent" (https://career-prep-agent-kxbxpmfc7mufslaw3c95i5.streamlit.app/)

Built With

- Python
- Streamlit
- LangGraph
- LangChain
- Groq
- Tavily
- ChromaDB
- PyPDF

Features

- Resume PDF analysis
- Company research using web search
- Job skill identification
- Resume and job skill matching
- Skill match score with supporting evidence
- Personalized 7-day preparation plan
- Five likely interview questions
- Recruiter message generation

How It Works

flowchart TD
    A[Upload Resume PDF] --> B[Reader]
    B --> C[Researcher]
    C --> D[Matcher]
    D --> E[Planner]
    E --> F[Final Career Preparation Report]

Agent Workflow

1. Reader: Reads the resume PDF and extracts the candidate's name and skills.
2. Researcher: Searches the web for company information and required skills.
3. Matcher: Compares resume skills with company requirements and calculates a match score.
4. Planner: Creates a 7-day preparation plan, interview questions and recruiter message.

LangGraph connects the four stages into one AI agent, while Streamlit provides the user interface.

What I Added

- Integrated multiple AI components into one workflow.
- Used company research to identify relevant job skills.
- Added resume-based skill matching.
- Generated personalized interview preparation plans.
- Built a simple interface using Streamlit.

Installation and Setup

1. Clone the repository

git clone https://github.com/kishore12ak-svg/career-prep-agent.git
cd career-prep-agent

2. Create a virtual environment

python -m venv .venv

3. Activate the environment

Windows:

.venv\Scripts\activate

Mac/Linux:

source .venv/bin/activate

4. Install dependencies

python -m pip install -r requirements.txt

5. Configure environment variables

Copy ".env.example" to ".env".

Windows PowerShell:

Copy-Item .env.example .env

Add your own API keys and name in the ".env" file:

MY_NAME=Your Name
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
TAVILY_API_KEY=your_tavily_api_key

Never upload your actual ".env" file or API keys to GitHub.

6. Run the application

python -m streamlit run app.py

API Services

- "Groq" (https://console.groq.com/) – AI model access.
- "Tavily" (https://tavily.com/) – Web research.

Project Structure

career-prep-agent/
│
├── app.py
├── graph.py
├── reader.py
├── researcher.py
├── matcher.py
├── planner.py
├── requirements.txt
├── .env.example
├── .gitignore
├── logo.png
└── README.md

Privacy

Uploaded resumes are processed in memory and are not intentionally stored by the application. Avoid uploading sensitive personal information unnecessarily.

---

Developed by Kishore A

Built at the Intellea × IET CLN GenAI Workshop, December 2026.
