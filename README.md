# NLP Applications: Semester 3

Coursework for NLP Applications (S1-26_AIMLCZG519), M.Tech. AIML.

| Folder | Contents |
|---|---|
| [`Assignment-1`](Assignment-1/) | PS-1: Customer Feedback Intelligence System Using LLMs |

## Run Assignment 1 on Prayogshala

Only one file is needed: [`feedback_intelligence.ipynb`](Assignment-1/feedback_intelligence.ipynb). Download it, open it in Jupyter in the lab, choose **Run > Run All Cells** and paste your own Anthropic API key into the hidden box when asked.

### Alternative: full setup with Git

Python 3.10 or later and internet access to `api.anthropic.com` and `github.com` are required.

```bash
git clone https://github.com/Rohit-ranjan-soni/aiml-sem3-npl-app.git
cd aiml-sem3-npl-app/Assignment-1
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m ipykernel install --user --name feedback-intelligence
cp .env.example .env
```

Add your own `ANTHROPIC_API_KEY` to `.env`, open `feedback_intelligence.ipynb`, choose the `feedback-intelligence` kernel and run all cells. See the [Assignment 1 README](Assignment-1/README.md) for details and troubleshooting.

The notebook is stored without results. The files in `Assignment-1/outputs/` come from a test run outside the lab, and running the notebook in this folder replaces them. That run used a stricter rule for flagging ambiguous feedback than the current prompt, so the saved ambiguity flags do not match the code until the notebook is run again.

## Rules for the team

- **Never commit an API key.** `.env` and `.local` are ignored by Git; keep keys there.
- **Do not commit lab screenshots.** They show student credentials. Files in `screenshots/` are ignored by Git; add them only to the final submission.
