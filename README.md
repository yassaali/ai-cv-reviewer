# AI CV Reviewer

AI CV Reviewer is a Streamlit app that reviews a text-based PDF CV against a target job role using Google's Gemini API. It provides practical feedback and can suggest clearer wording for weak CV bullet points without adding experience or skills.

**Live app:** [Open AI CV Reviewer](https://ai-cv-reviewer-fwpgdrvc8lcgdf6tyaw59p.streamlit.app/)

**Project slides:** [Download the PowerPoint overview](docs/AI-CV-Reviewer-Project-Overview.pptx)

## Features

- Extracts selectable text from uploaded PDFs with `pypdf`.
- Scores the CV out of 100 and identifies strengths, weaknesses, missing keywords, and five prioritized improvements.
- Calculates a job-description match percentage when a description is provided.
- Rewrites weak bullet points with instructions to preserve the original facts and meaning.
- Downloads the review as a plain-text file.
- Accepts a Gemini API key from Streamlit secrets, the `GEMINI_API_KEY` environment variable, or a password field in the app.
- Does not save uploaded CVs; CV content is sent to Gemini for analysis.

> **Privacy:** Do not upload sensitive personal details. Review Google's Gemini API data-use terms before sending CV content to the service.

## Local setup

1. Install Python 3.10 or newer.
2. Clone this repository and open its directory.
3. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

   On Windows PowerShell, activate it with `.venv\Scripts\Activate.ps1`.

4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Set the API key in your shell:

   ```bash
   export GEMINI_API_KEY="your-gemini-api-key"
   ```

   On Windows PowerShell, use `$env:GEMINI_API_KEY = "your-gemini-api-key"`. Alternatively, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and replace its placeholder with your key. The secrets file is ignored by Git.

6. Start the app:

   ```bash
   streamlit run app.py
   ```

   If no key is configured, enter one in the password field in the sidebar.

## Deploy on Streamlit Community Cloud

1. Push this repository to GitHub.
2. Sign in to [Streamlit Community Cloud](https://share.streamlit.io/) and choose **Create app**.
3. Select this repository, the `main` branch, and `app.py` as the entry point.
4. Open the app's **Advanced settings** and add a secret named `GEMINI_API_KEY` with your Gemini API key, in TOML format:

   ```toml
   GEMINI_API_KEY = "your-gemini-api-key"
   ```

5. Deploy the app. Streamlit Cloud installs packages from `requirements.txt`.

Never commit a real API key. The example secrets file contains only a placeholder.
