```markdown

\# PR Fixer Backend



An API that automatically reviews a GitHub Pull Request, fixes the issues it finds, and proves the fix works by running the actual test suite — then reports back or posts a comment on the PR.



\## How it works



1\. \*\*Fetch\*\* — pulls the PR's changed files from GitHub

2\. \*\*Review\*\* — runs `pylint` on the code, then an LLM (Groq/Llama 3.3) summarizes the issues in plain English

3\. \*\*Fix\*\* — the LLM rewrites the file to resolve the flagged issues

4\. \*\*Test\*\* — runs `pytest` in a sandboxed subprocess to check the fix actually works

5\. \*\*Retry\*\* — if tests fail, tries again (up to 3 times), using the test failure to inform the next attempt

6\. \*\*Report\*\* — writes a final Markdown summary, and can post it as a real comment on the PR (using the visitor's own GitHub login, not a shared credential)



Built with \*\*LangGraph\*\* (agent orchestration), \*\*FastAPI\*\* (API + WebSocket for live progress), and \*\*GitHub OAuth\*\* (per-user comment posting).



\## Setup



```bash

git clone https://github.com/Piyush-Sharma-1/pr-fixer-backend.git

cd pr-fixer-backend

python -m venv venv

venv\\Scripts\\activate      # Windows

pip install -r requirements.txt

```



Create a `.env` file in the project root:



```

GROQ\_API\_KEY=your\_groq\_key

GITHUB\_TOKEN=your\_github\_personal\_access\_token

GITHUB\_CLIENT\_ID=your\_oauth\_app\_client\_id

GITHUB\_CLIENT\_SECRET=your\_oauth\_app\_client\_secret

```



\- \*\*GROQ\_API\_KEY\*\* — get one free at console.groq.com

\- \*\*GITHUB\_TOKEN\*\* — a personal access token with `repo` scope, from github.com/settings/tokens

\- \*\*GITHUB\_CLIENT\_ID / SECRET\*\* — from a GitHub OAuth App you register at github.com/settings/developers (only needed if testing the comment-posting feature)



Run it:



```bash

uvicorn backend:app

```



\## Try the demo



With the server running, open `http://127.0.0.1:8000/docs` — this gives you an interactive API page.



1\. Expand \*\*POST /review\*\*

2\. Click \*\*Try it out\*\*

3\. Paste a public PR URL, e.g.:

```json

{ "pr\_url": "https://github.com/Piyush-Sharma-1/test-repo-ai-agent/pull/1" }

```

4\. Click \*\*Execute\*\*



You'll get back a JSON report: what issues were found, whether the fix worked, and the final summary — all from a real GitHub PR, fetched and processed live.



For live streaming progress (watch each step happen in real time) instead of waiting for one final response, connect to the WebSocket endpoint `ws://127.0.0.1:8000/ws/review` and send `{"pr\_url": "..."}` — this is what the paired frontend project uses.



\## Project structure



```

agents/          Reviewer, Fixer, and Summarizer — each wraps one LLM-driven step

tools/           GitHub API calls, pylint runner, sandboxed pytest runner

pipeline.py      LangGraph orchestration: wires the agents into a retry loop

backend.py       FastAPI app: REST endpoint, WebSocket, GitHub OAuth

```



See FUTURE\_WORK.md for what's planned next.

```

