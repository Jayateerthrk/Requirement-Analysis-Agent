# TPM Requirements Crew

A multi-agent system that analyses user stories before sprint planning.
Flags ambiguity, identifies risks, and gives a Definition of Ready verdict
per story — saving 2-3 hours of manual BA/QA review per sprint.

Built with CrewAI + Groq free tier. No local model. Runs on 8GB RAM.

---

## What problem does this solve

Before a story enters a sprint, a TPM or QA lead has to manually check:
- Is the language testable or full of vague words like "quickly" and "easily"?
- What are the delivery, technical, and business risks?
- Does this story meet Definition of Ready — or will it cause churn mid-sprint?

This crew does all three automatically. You paste a story, the agents
reason across it, and you get a structured report in under 60 seconds.

---

## Architecture

```
User pastes story
        |
        v
+-----------------------------------------------+
|           REQUIREMENTS CREW                   |
|                                               |
|  [Ambiguity Agent]                            |
|   - Detects vague qualifiers                  |
|   - Flags missing acceptance criteria         |
|   - Identifies undefined actors               |
|   - Spots missing error paths                 |
|   - Scores ambiguity 0-100                    |
|        |                                      |
|        v                                      |
|  [Risk Agent]  <-- reads ambiguity output     |
|   - Delivery risks (will it ship on time?)    |
|   - Technical risks (will it work?)           |
|   - Business risks (what breaks if wrong?)    |
|   - Identifies cross-story dependencies       |
|        |                                      |
|        v                                      |
|  [DoR Agent]  <-- reads ambiguity + risk      |
|   - Evaluates 9-point DoR checklist           |
|   - Scores readiness 0-100                    |
|   - Verdict: READY / NOT_READY /              |
|              CONDITIONALLY_READY              |
|        |                                      |
|        v                                      |
|  [Manager Agent]  <-- reads all three         |
|   - Picks top 3 blockers                      |
|   - Picks top 3 risks                         |
|   - Lists immediate actions for BA/PO         |
|   - Writes plain-English TPM summary          |
+-----------------------------------------------+
        |
        v
  Console report + JSON file + HTML file
```

### How agents communicate

Agents run sequentially. Each agent receives the previous agent's
full JSON output as context before it starts. The manager agent
reads all three specialist outputs before synthesising.

This means:
- The risk agent knows what ambiguities were found before assessing risk
- The DoR agent uses both ambiguity score and risk level in its verdict
- The manager agent never has to re-analyse — it only synthesises

### Technology stack

| Component     | Tool                          | Why                              |
|---------------|-------------------------------|----------------------------------|
| Agent framework | CrewAI 0.80               | Multi-agent orchestration        |
| LLM           | Groq — llama-3.3-70b-versatile | Free tier, fast inference        |
| LLM routing   | LiteLLM                       | CrewAI uses this to call Groq    |
| Console output | Rich                         | Colour-coded readable reports    |
| Python        | 3.13                          | CrewAI compatibility             |

---

## File structure

```
RequirementsAgent/
|
├── agents/
│   ├── __init__.py
│   ├── ambiguity_agent.py      # Specialist: ambiguity detection
│   ├── risk_agent.py           # Specialist: risk assessment
│   ├── dor_agent.py            # Specialist: DoR evaluation
│   └── manager_agent.py        # Synthesiser: consolidated report
│
├── tasks/
│   ├── __init__.py
│   └── requirements_tasks.py   # Prompts and JSON output schemas
│                                # per agent task
│
├── output/                      # Auto-created on first run
│   ├── PROJ-101_20250101_....json
│   └── PROJ-101_20250101_....html
│
├── schema.py                    # Shared data structures used by
│                                # all agents and future crews
├── crew.py                      # Wires agents + tasks, runs crew
├── reporter.py                  # Console output (Rich)
├── html_reporter.py             # HTML report generator
├── main.py                      # Entry point, handles user input
├── requirements.txt             # Python dependencies
├── .env.example                 # API key template
└── .env                         # Your actual API key (never commit)
```

---

## Prerequisites

- Windows 10/11 (instructions below are for Windows)
- Python 3.13 — download from https://python.org/downloads
  During install: check "Add Python to PATH"
- A free Groq API key — sign up at https://console.groq.com

---

## Installation — step by step

### Step 1 — Download or clone the project

Place the project folder at a path with no spaces, for example:
```
D:\Jay\RequirementsAgent\
```

### Step 2 — Open Command Prompt

Press Win + R, type `cmd`, press Enter.

Navigate to the project folder:
```cmd
cd D:\Jay\RequirementsAgent
```

### Step 3 — Create a virtual environment

```cmd
python -m venv venv
```

This creates a `venv\` folder inside your project. It isolates
all packages so they don't affect your system Python.

### Step 4 — Activate the virtual environment

```cmd
venv\Scripts\activate.bat
```

Your prompt should now show `(venv)` at the start:
```
(venv) D:\Jay\RequirementsAgent>
```

You must do this every time you open a new terminal window.

If PowerShell blocks the activation script, either:
- Use Command Prompt (cmd) instead of PowerShell, or
- Run this once in PowerShell as Administrator:
  ```
  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
  ```

### Step 5 — Install dependencies

```cmd
python -m pip install -r requirements.txt
python -m pip install litellm
```

This will take 2-3 minutes. Let it complete fully.

Verify installation:
```cmd
python -m pip list | findstr crewai
python -m pip list | findstr groq
```

### Step 6 — Set up your API key

Copy the example env file:
```cmd
copy .env.example .env
```

Open `.env` in Notepad:
```cmd
notepad .env
```

Replace `your_groq_api_key_here` with your actual Groq key:
```
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxx
```

Save and close. Never commit this file to Git.

To get a Groq API key:
1. Go to https://console.groq.com
2. Sign up for a free account
3. Go to API Keys → Create API Key
4. Copy the key and paste into .env

### Step 7 — Run

```cmd
python main.py
```

---

## Usage

### Single story mode

Run `python main.py`, choose `single` when prompted.

Paste your story in this format:
```
Story ID    : PROJ-101
Title       : User login with social auth
Description : As a registered user I want to login using my social
              media account so that I can access the platform.
AC          : Login completes within 3 seconds
AC          : Failed OAuth shows error message with retry option
AC          : Session persists for 24 hours
Points      : 3
Sprint      : Sprint 1
END
```

Type `END` on a new line and press Enter to submit.

Required fields: Story ID, Title, Description
Optional fields: AC (one per line), Points, Sprint

The more fields you provide, the better the analysis quality.

### Batch mode (multiple stories)

Run `python main.py`, choose `batch` when prompted.

You will be asked for a sprint name, then prompted to paste
stories one by one. After each story, you choose whether to
add another. At the end, all stories are analysed and a
sprint-level summary table is printed.

---

## Output

### Console

Colour-coded report per story showing:
- DoR status badge (green = READY, yellow = CONDITIONAL, red = NOT_READY)
- Readiness score and ambiguity score
- Top 3 blockers in red
- Top 3 risks in yellow
- Immediate actions in cyan
- Plain-English TPM summary in green

### JSON file

Saved to `output/` automatically after every run.
Filename format: `output/{story_id}_{timestamp}.json`

Contains full structured output from all four agents.
Can be imported into other tools or used as input for future crews.

### HTML file

Saved to `output/` alongside the JSON, same timestamp.
Filename format: `output/{story_id}_{timestamp}.html`

Open in any browser. Contains:
- Sprint summary table with colour-coded status (batch mode)
- Score bars for readiness and ambiguity per story
- Blocker, risk, and action sections per story
- TPM summary paragraph

---

## Sample stories for testing

Use these to validate the crew is working correctly.

**Story that should score NOT_READY (high ambiguity):**
```
Story ID    : TEST-001
Title       : User login with social auth
Description : As a user I want to quickly login using my social media
              account so that I can easily access the platform.
AC          : Login should work fast
AC          : User should see their profile after login
Points      : 3
Sprint      : Sprint 1
END
```

**Story that should score READY (well written):**
```
Story ID    : TEST-002
Title       : Password reset via email
Description : As a registered user with a verified email address I
              want to reset my password so that I can regain access
              if I forget my credentials.
AC          : Reset link sent within 60 seconds of request
AC          : Reset link expires after 15 minutes
AC          : Confirmation message shown after successful reset
AC          : Unregistered email shows generic message to prevent
              account enumeration
AC          : User cannot reuse last 3 passwords
Points      : 5
Sprint      : Sprint 1
END
```

**Story with HIGH business risk (payment):**
```
Story ID    : TEST-003
Title       : Payment processing at checkout
Description : As a shopper I want to pay for my order using my
              credit card so that I can complete my purchase.
AC          : Payment should be processed successfully
AC          : User receives confirmation after payment
AC          : Order status should update after payment
Points      : 8
Sprint      : Sprint 1
END
```

Run TEST-002 first. If it comes back READY with a high readiness
score, the crew is calibrated correctly. Then run TEST-001 and
TEST-003 to see the contrast.

---

## Troubleshooting

**`ModuleNotFoundError: No module named 'rich'`**
Virtual environment is not active. Run:
```cmd
venv\Scripts\activate.bat
```

**`pip is not recognized`**
Use `python -m pip` instead of `pip` directly.

**`running scripts is disabled on this system`**
You are in PowerShell. Either switch to cmd, or run:
```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**`model decommissioned` error**
Groq retired the model. Open `crew.py` and update:
```python
LLM_MODEL = "groq/llama-3.3-70b-versatile"
```

**`Crew Kickoff Failed` with JSON parse error**
The LLM returned malformed JSON. Run again — this is rare and
usually resolves on retry. If it persists, set `verbose=True`
in `crew.py` to see raw agent output.

**`cannot import name 'save_html_report'`**
Old version of `html_reporter.py` is in your folder.
Replace it with the latest version.

---

## Swapping the LLM

Open `crew.py` and change `LLM_MODEL`:

```python
# Current (Groq free tier)
LLM_MODEL = "groq/llama-3.3-70b-versatile"

# Gemini free tier (larger context window — good for batch mode)
# pip install langchain-google-genai
# Add GEMINI_API_KEY to .env
LLM_MODEL = "gemini/gemini-1.5-flash"

# Claude (if you have an Anthropic API key)
# Add ANTHROPIC_API_KEY to .env
LLM_MODEL = "anthropic/claude-3-5-sonnet-20241022"
```

No other code changes needed. CrewAI handles the rest via LiteLLM.

---

## Roadmap — future crews

This is Crew 1 of a planned TPM agent system.
Each crew follows the same pattern — individual specialist agents,
one manager agent, one consolidated output.

```
requirements-crew/    DONE  — ambiguity, risk, DoR
sprint-crew/          NEXT  — estimation, capacity, dependency check
execution-crew/              — test triage, defect analysis, coverage gaps
release-crew/                — go/no-go, exit criteria, release readiness
stakeholder-crew/            — RAID log, status narrative, meeting intel
```

The `schema.py` file is the shared contract between all crews.
Do not rename fields once other crews start importing from it.

---

## Notes

- Each crew run makes 4 LLM calls (one per agent). Takes 30-60 seconds.
- Groq free tier allows 14,400 requests per day — sufficient for
  a full sprint batch without hitting limits.
- All output is saved locally. Nothing is sent anywhere except
  the story text to Groq's API for inference.
- The `.env` file contains your API key. Never commit it to Git.
  Add `.env` to your `.gitignore` file.
