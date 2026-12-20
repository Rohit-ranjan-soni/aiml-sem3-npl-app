# NLP Applications: Semester 3

Coursework for NLP Applications (S1-26_AIMLCZG519), M.Tech. AIML.

| Folder | Contents |
|---|---|
| [`Assignment-1`](Assignment-1/) | PS-1: Customer Feedback Intelligence System Using LLMs |

## Run Assignment 1 on Prayogshala

Work inside `~/workspace`: the lab permanently deletes everything else when the machine shuts down. Keep the portal tab open, because a session ends after 15 minutes without activity.

**1. Set up.** Open a terminal in the lab and run:

```bash
cd ~/workspace
git clone https://github.com/Rohit-ranjan-soni/aiml-sem3-npl-app.git
cd aiml-sem3-npl-app/Assignment-1
python --version                 # must be 3.10 or later
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m ipykernel install --user --name feedback-intelligence
cp .env.example .env
nano .env                        # add your own ANTHROPIC_API_KEY, then save
```

**2. Run.** This takes about 3 minutes and prints little while it works. Do not press Ctrl+C.

```bash
rm -f outputs/*
.venv/bin/jupyter nbconvert --to notebook --execute --inplace \
  --ExecutePreprocessor.kernel_name=feedback-intelligence feedback_intelligence.ipynb
date && ls -la outputs
```

The run worked if there is no error and `outputs` lists 16 files with the current time. Open the notebook to see the results.

**3. Save the results** and copy the file off the lab machine:

```bash
tar czf ~/workspace/lab-results.tar.gz feedback_intelligence.ipynb outputs data
```

**On a new lab machine,** the project in `~/workspace` is still there, but the kernel has to be registered again with the `ipykernel install` command. If `.venv` no longer works, delete it and repeat the setup.

The notebook is stored without results. The files in `Assignment-1/outputs/` come from a run on the Prayogshala Virtual Lab on 20 December 2026. See the [Assignment 1 README](Assignment-1/README.md) for details and troubleshooting.

## Rules for the team

- **Never commit an API key.** `.env` and `.local` are ignored by Git; keep keys there.
- **Do not commit lab screenshots.** They show student credentials. Files in `screenshots/` are ignored by Git; add them only to the final submission.
