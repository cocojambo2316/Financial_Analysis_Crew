# Financial Analysis Crew

A Streamlit application that loads market data for selected tickers into a local DuckDB database and runs three AI analysis agents (risk, technical/quant and news) on top of it, presenting the results as charts and written summaries.

## What it does / Architecture

```
yfinance (market data) ──► extract pipeline ──► DuckDB (data/risk_database.duckdb)
                                                       │
                                     ┌─────────────────┼─────────────────┐
                                     ▼                 ▼                 ▼
                                Risk agent     Technical/Quant agent   News agent
                                     └─────────────────┼─────────────────┘
                                                       ▼
                                   Streamlit UI: charts + summaries per ticker
```

- **Data ingestion:** `src/pipeline/extract.py` downloads market data with `yfinance` and loads it into a local **DuckDB** database, with schema validation before loading.
- **Analysis agents:** three independent agents powered by **Vertex AI** generative models:
  - **Risk agent** – calculates risk for the selected ticker,
  - **Technical/Quant agent** – performs technical analysis of price data,
  - **News agent** – searches for recent news about the ticker and summarises it.
- **User interface:** a **Streamlit** app (`src/ui/app.py`) where the user selects tickers and sees charts and the agents' summaries in one place.

**Tech stack:** Python 3.11 · yfinance · DuckDB · Vertex AI · Streamlit · Streamlit Cloud

<!-- Add a screenshot of the app here, e.g. save it as docs/screenshot.png -->
<!-- ![App screenshot](docs/screenshot.png) -->

## Requirements

- Python 3.10–3.11 (3.11 recommended)
- Git
- Internet access (yfinance downloads, Vertex AI calls)

## Install dependencies

1. Clone the repository and change into the project folder:

```bash
git clone https://github.com/cocojambo2316/Financial_Analysis_Crew.git
cd Financial_Analysis_Crew
```

2. Create and activate a virtual environment:

Windows (PowerShell):

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python -m venv venv
source venv/bin/activate
```

3. Install Python dependencies:

```bash
pip install -r requirements.txt
```

## Local configuration (Vertex AI)

If you want the agents to use Vertex AI generative models, obtain a service-account JSON key with the required roles and set the environment variable:

Windows (PowerShell):

```powershell
$env:GOOGLE_APPLICATION_CREDENTIALS = 'C:\path\to\service-account.json'
```

Or store the path in a `.env` file and load it locally.

## Database initialization

The app uses `data/risk_database.duckdb`. The database is not committed. On first run, populate it:

```bash
python src/pipeline/extract.py
# or
python main.py --run-extract
```

## Run the app locally

```bash
streamlit run src/ui/app.py
```

If the agents fail to import because of missing credentials or package issues, the UI shows warnings and logs.

## Deploy to Streamlit Cloud

1. Push your repository to GitHub (make sure secrets and keys are not committed).
2. On Streamlit Cloud, create a new app and connect the repo `cocojambo2316/Financial_Analysis_Crew`.
3. In app settings, choose the Python 3.11 runtime (recommended for compatibility with dependencies).
4. Add the following secrets under **Settings → Secrets**:
   - `gcp_service_account` – paste the service-account JSON (multiline). The app can write it to a file at runtime and set `GOOGLE_APPLICATION_CREDENTIALS`.
   - `gcp_project` – (optional) your GCP project ID.
5. Set the app's main file to `app.py` in the repository root (a small wrapper that runs `src/ui/app.py`).

## Security notes

- Never commit `keys/`, `.env` or `venv/` to the repository.
- Use Streamlit Secrets or environment variables in production.

## Troubleshooting

- If you encounter `pydantic`/`chromadb` errors in the cloud, set Python to 3.11 and pin `pydantic==1.10.12` in `requirements.txt`.
- If the Streamlit app reports missing Vertex credentials, add the service-account JSON to Streamlit Secrets.
