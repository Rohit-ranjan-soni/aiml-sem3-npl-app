# Customer Feedback Intelligence System Using LLMs

NLP Applications (S1-26_AIMLCZG519), Assignment 1, PS-1

The notebook cleans customer feedback, uses Claude (through the Anthropic API) to classify it, find its sentiment and extract themes, then produces an insight report and charts.

## Files

| Path | Contents |
|---|---|
| `feedback_intelligence.ipynb` | Source code, prompts, results and discussion |
| `data/customer_feedback_raw.csv` | Input dataset: 78 raw entries, 69 after cleaning. The notebook also contains a copy and uses it if this file is missing |
| `data/reference_labels.csv` | Expected labels, used only for evaluation |
| `outputs/` | Created by the run: charts, results, and all prompts and LLM responses |
| `screenshots/` | Prayogshala Virtual Lab screenshot |
| `.env.example` | Template for the configuration properties |

The dataset is synthetic. It was created for this assignment and contains no real customer data.

## Quick start: one file

`feedback_intelligence.ipynb` works on its own, with no other files.

1. Open it in Jupyter and choose **Run > Run All Cells**.
2. Paste the Anthropic API key into the hidden box when asked.

The notebook installs its packages, creates the dataset and writes the results to `outputs/`. Python 3.10 or later is required. If the machine does not allow packages to be installed into its default Python, use the steps below.

## 1. Install

Python 3.10 or later and internet access to `api.anthropic.com` are required.

```bash
cd Assignment-1
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m ipykernel install --user --name feedback-intelligence
```

## 2. Configure the API key

The key is read from the `ANTHROPIC_API_KEY` environment variable and is never written in the code. Use either option:

**Option A: `.env` file**

```bash
cp .env.example .env             # skip if .env already exists
```

Then open `.env` and fill in the key:

```properties
ANTHROPIC_API_KEY=your-key-here
ANTHROPIC_MODEL=claude-opus-5-5
```

**Option B: environment variable**

```bash
export ANTHROPIC_API_KEY="your-key-here"
```

An environment variable takes priority over `.env`. `ANTHROPIC_MODEL` is optional. Keys are created in the Claude Console (<https://platform.claude.com>).

## 3. Run

```bash
jupyter notebook feedback_intelligence.ipynb
```

Choose the `feedback-intelligence` kernel, then **Run > Run All Cells**. A full run makes 29 API calls, plus a few more if the LLM leaves entries out and they are sent again. The run on Prayogshala took about 2.5 minutes and cost about $0.73.

To run it without opening the notebook:

```bash
jupyter nbconvert --to notebook --execute --inplace \
  --ExecutePreprocessor.kernel_name=feedback-intelligence feedback_intelligence.ipynb
```

## Troubleshooting

| Message | What to do |
|---|---|
| `ANTHROPIC_API_KEY is not set` | Run the cell again and paste the key, or fill in `.env` |
| `No matching distribution found for anthropic` | Python is older than 3.10. Create the environment with a newer version |
| `No module named 'anthropic'` | Run the first code cell, which installs the packages, then restart the kernel and run all cells |
| `The API key was rejected` | The key is wrong or has been revoked |
| `credit balance is too low` | Add credits under Billing in the Claude Console |
| `The request to the Anthropic API failed` | The message gives the cause. `ConnectError` or a timeout means that the machine cannot reach `api.anthropic.com` |
| Cells stay on `[*]` with no progress | Check that Jupyter is still running in the terminal. If it was stopped, start it again and choose **Run > Run All Cells** |
| `no result for ... after 3 attempts` | The LLM kept leaving out an entry; run the cell again |
