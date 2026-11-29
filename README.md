# BAU Automation

A Python and Streamlit automation toolkit for website quality checks, form testing, link audits, SEO metadata validation, sentiment analysis, and browser-based business-as-usual (BAU) workflows.

## Features

- Automated tracking-link form testing with Playwright
- Bulk and manual Excel input workflows
- Website metadata and SEO checks
- Link and redirection audits
- Website sentiment analysis
- Streamlit web interfaces
- Docker support for a consistent runtime

## Main Interfaces

| File | Purpose |
|---|---|
| `app.py` | Streamlit tracking-link form tester |
| `app1.py` | Additional Streamlit automation interface |
| `meta_check_streamlit_UI.py` | Streamlit metadata-check interface |
| `form_automation.py` | Playwright form automation workflow |
| `Meta_check.py` | Website metadata checks |
| `Redirection check.py` | Redirection validation |
| `link_behavior_audit.py` | Link behavior and audit checks |
| `Website_Sentiment.py` | Website text sentiment analysis |
| `textextract.py` | Text extraction utilities |

Reusable code is organized under `modules/`.

## Requirements

- Python 3.10 or later
- Playwright/Chromium
- The packages listed in `requirements.txt`

## Local Setup

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m playwright install chromium
```

On Windows:

```powershell
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m playwright install chromium
```

## Environment Variables

Create or update `.env` with the credentials and services required by the scripts you use:

```dotenv
DEV_USERNAME=
DEV_PASSWORD=
GEMINI_API_KEY=
ASSEMBLY_API_KEY=
SSL_CERT_FILE=
REQUESTS_CA_BUNDLE=
GRPC_DEFAULT_SSL_ROOTS_FILE_PATH=
```

Never commit real credentials or API keys. The repository's `.env` file contains configuration names and should be kept free of secrets.

## Run the Streamlit App

For the tracking-link form tester:

```bash
streamlit run app.py
```

Open the local URL shown in the terminal, normally `http://localhost:8501`.

Other Streamlit interfaces can be started with:

```bash
streamlit run app1.py
streamlit run meta_check_streamlit_UI.py
```

## Docker

Build the image:

```bash
docker build -t bau-automation .
```

Run the main Streamlit interface:

```bash
docker run --rm -p 8501:8501 --env-file .env bau-automation
```

Open `http://localhost:8501`.

## Input and Output

Many automation scripts use Excel files:

- Upload an `.xlsx` file through the Streamlit bulk-upload interface, or
- Configure an input and output file path in the relevant script/UI.

Generated result files can be downloaded from the Streamlit interface or written to the configured output path.

## Project Structure

```text
BAU_Automation/
├── app.py                         # Main Streamlit form tester
├── app1.py                        # Additional Streamlit app
├── Meta_check.py                  # Metadata checks
├── Redirection check.py           # Redirection checks
├── Website_Sentiment.py           # Sentiment analysis
├── form_automation.py             # Playwright automation
├── link_behavior_audit.py         # Link audits
├── meta_check_streamlit_UI.py     # Metadata Streamlit UI
├── textextract.py                 # Text extraction
├── modules/                       # Reusable automation modules
├── requirements.txt               # Python dependencies
├── Dockerfile                     # Container configuration
└── .env                           # Environment variable template
```

## Security

- Do not share credentials or browser-session secrets.
- Use environment variables or a secret manager for production deployments.
- Review automation targets and access policies before running checks.

## License

No license has been specified for this repository.