# ai-news-agent

## Overview
AI news agent that collects articles, summarizes them, checks each summary against its source and emails a ranked digest after human approval. Built with LangGraph, LangChain and PostgreSQL.

### Roadmap
- [ ] Collect articles from RSS feeds and store them without duplicates
- [ ] Summarize and rank articles with LangChain
- [ ] Check and rewrite summaries with LangGraph
- [ ] Ask for human approval before sending the email
- [ ] Evaluate the ranking and the summary checker
- [ ] Answer questions about past articles, with sources (RAG)
- [ ] Deploy with Docker


## Getting started
### Prerequisites

- [Git](https://git-scm.com/downloads)
- [uv](https://docs.astral.sh/uv/), which manages Python, the virtual environment and the dependencies
 
You don't need to install Python yourself: uv downloads version 3.12 if it is missing.

### 1. Install uv
 
Windows:
 
```bash
winget install --id=astral-sh.uv -e
```
 
macOS or Linux:
 
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
 
Open a new terminal, then check the installation:
 
```bash
uv --version
```

### 2. Clone the repository
 
```bash
git clone git@github.com:najwabelarbi2/ai-news-agent.git
cd ai-news-agent
```

### 3. Create the virtual environment
 
```bash
uv venv
```
 
This creates a `.venv` folder that keeps the project's packages separate from the rest of your computer.

### 4. Install the dependencies
 
```bash
uv sync
```
 
This installs the exact versions recorded in `uv.lock`, so everyone gets the same setup.
 
Then check the installation
```bash
uv run python -c "import feedparser, trafilatura; print('ok')"
```
 
`uv run` uses the virtual environment automatically, so there is no need to activate it.

### 5. Start the database

Copy the example settings and choose a password in `.env`:

```bash
cp .env.example .env
```

With Docker Desktop running, start PostgreSQL:

```bash
docker compose up -d
```

## Dependencies
 
| Package | What it is for |
| --- | --- |
| `feedparser` | Reads the RSS feeds |
| `httpx` | Downloads the article pages |
| `trafilatura` | Extracts the main text of a page, without menus and ads |
| `pydantic` | Defines the article format and validates the data |
| `sqlalchemy` | Defines the database tables and runs the queries |
| `psycopg` | Connects Python to PostgreSQL |
| `python-dotenv` | Loads settings and API keys from the `.env` file |
| `pytest` | Runs the tests (development only) |

## Credits
 
Inspired by Dave Ebbelaar's video [Build a Complete End-to-End GenAI Project in 3 Hours](https://www.youtube.com/watch?v=E8zpgNPx8jE). This is my own implementation, extended with summary checking, human approval, evaluation and RAG.