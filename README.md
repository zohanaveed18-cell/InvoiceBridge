# InvoiceBridge — University Demo

InvoiceBridge is an educational prototype of a proposed invoice-financing marketplace concept.
It demonstrates how an SME could submit an unpaid invoice and how potential funders might view
illustrative opportunities.

## Files
- `app.py` — Streamlit application
- `requirements.txt` — Python dependencies
- `.streamlit/config.toml` — visual theme and server settings

## Run locally
1. Install Python.
2. Open a terminal in this project folder.
3. Install dependencies:

   `pip install -r requirements.txt`

4. Start the app:

   `streamlit run app.py`

## Deploy with Streamlit Community Cloud
1. Upload these project files to a GitHub repository.
2. Open https://share.streamlit.io/ and sign in with GitHub.
3. Select **Create app**.
4. Choose your repository, branch (usually `main`), and main file path `app.py`.
5. Select **Deploy**. Streamlit will provide a public app URL when deployment completes.

## Important
This is a demonstration only. It uses sample data and browser session state. It does not provide
real invoice verification, lending, investment, payments, or settlement. A real service would need
appropriate legal and regulatory review, approvals, compliance controls, and secure infrastructure.
