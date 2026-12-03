# AI-Powered ATS Resume Analyzer

A Streamlit app that extracts text from PDF/DOCX resumes and uses Google's Gemini 2.5 Flash model to provide an estimated ATS-readiness score, score breakdown, strengths, weaknesses, potential keyword gaps, and practical improvements.

> **Important:** The score is an AI-generated estimate based on the text provided. It is not a score from a specific employer's applicant tracking system and cannot guarantee an interview. Always verify recommendations and never add skills or achievements you do not have.

## Features

- Upload PDF and DOCX resumes (10 MB maximum).
- Optionally provide a target job description for more relevant keyword feedback.
- Gemini 2.5 Flash analysis with structured JSON output.
- Score out of 100 with four transparent 25-point categories.
- Strengths, weaknesses, potential missing keywords, ATS checklist, and rewrite examples.
- Downloadable Markdown analysis report.
- API key loaded from Streamlit secrets or an environment variable; it is never hard-coded.

## Project structure

```text
ats-resume-analyzer/
├── app.py
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.10 or newer.
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).
- Internet access when calling the Gemini API.

## Run locally

1. Clone your repository or download these three files.
2. Open a terminal in the project folder.
3. Create and activate a virtual environment:

   **Windows (PowerShell)**
   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **macOS/Linux**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

4. Install dependencies:
   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

5. Set your API key. For a local Streamlit secrets file, create `.streamlit/secrets.toml`:
   ```toml
   GEMINI_API_KEY = "paste-your-real-key-here"
   ```

   Alternatively, set an environment variable:
   ```powershell
   # Windows PowerShell
   $env:GEMINI_API_KEY = "paste-your-real-key-here"
   ```
   ```bash
   # macOS/Linux
   export GEMINI_API_KEY="paste-your-real-key-here"
   ```

6. Start the app:
   ```bash
   streamlit run app.py
   ```

The local app normally opens at `http://localhost:8501`.

## Push to GitHub

Create an empty repository on GitHub (for example, `ats-resume-analyzer`). In the terminal, from this project folder, run:

```bash
git init
git add app.py README.md requirements.txt
git commit -m "Initial ATS resume analyzer app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/ats-resume-analyzer.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. If Git says the remote already exists, use `git remote set-url origin https://github.com/YOUR-USERNAME/ats-resume-analyzer.git` and push again.

**Never commit your API key.** Do not upload `.streamlit/secrets.toml`, `.env`, or other files containing credentials. If you create a local secrets file, add it to `.gitignore` before running `git add`:

```gitignore
.streamlit/secrets.toml
.env
.venv/
__pycache__/
```

## Deploy on Streamlit Community Cloud

1. Push the project to GitHub as described above.
2. Visit [Streamlit Community Cloud](https://share.streamlit.io/) and sign in with GitHub.
3. Select **Create app**.
4. Choose your repository, the `main` branch, and `app.py` as the main file path.
5. Open **Advanced settings** (or the app's **Secrets** settings, depending on the interface) and add:
   ```toml
   GEMINI_API_KEY = "paste-your-real-key-here"
   ```
6. Select **Deploy**. Streamlit installs packages from `requirements.txt` and builds the app.
7. Open the generated `*.streamlit.app` URL and test a sample PDF/DOCX resume.

When you push later changes to the connected GitHub branch, Community Cloud automatically updates the app. Dependency changes in `requirements.txt` trigger a package reinstall.

## Supported files and limitations

- PDF: text must be selectable. Image-only/scanned PDFs need OCR before upload; OCR is not included.
- DOCX: paragraphs and tables are extracted.
- Maximum upload size: 10 MB.
- Only the first 45,000 extracted characters are sent for analysis.
- The optional job description is limited to 12,000 characters in the prompt.
- Resume text is sent to Google's Gemini API. The app does not persist uploads in a database, but API processing is subject to Google's applicable terms and data policies. Avoid uploading sensitive documents unless you have permission to share them.
- This starter app is not a hiring decision system. It can make mistakes; human review is essential.

## Troubleshooting

- **Gemini API key not found:** Check the `GEMINI_API_KEY` name and ensure the key is configured in local secrets/environment or Community Cloud Secrets.
- **Invalid API key / API error:** Confirm the key is active, API access is enabled, and your project has available quota.
- **No text extracted:** The PDF may be scanned or image-only. Run OCR with a trusted tool and upload a searchable PDF, or use DOCX.
- **Dependency installation fails:** Use Python 3.10+ locally and check the Streamlit Cloud build logs.

## License

Add a license before distributing this project if you want to specify reuse terms.
