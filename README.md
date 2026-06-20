# SAHOSH — AI Drug Repurposing Platform

A fully static, client-side web app for rare-disease drug repurposing research.
No backend, no server, no API keys, no build step — just open `index.html`
or host it on GitHub Pages.

## What it does

Enter a **disease name**, **symptoms**, a **file** (PDF/TXT/CSV/MD), or any
combination of the three. The app will:

- Predict likely rare diseases from symptom text (rule-based matching)
- Pull live literature from **PubMed**
- Pull live phenotype terms from the **Human Phenotype Ontology (HPO)**
- Pull live trial data from **ClinicalTrials.gov**
- Verify top drug candidates against **OpenFDA** drug labels
- Suggest repurposing drug candidates from a built-in reference database
- Extract text from uploaded PDFs (via pdf.js) or text files, right in your browser

All API calls are made directly from the browser to public, CORS-enabled
endpoints. Nothing is sent to any server you control — there isn't one.

## Run it

**Option A — just open it:**
Double-click `index.html`, or open it in any browser.

**Option B — local server (recommended, avoids any `file://` quirks):**
```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a new GitHub repository and push these files to the `main` branch.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Branch: `main`, folder: `/ (root)`. Save.
5. Wait a minute, then your site is live at:
   `https://<your-username>.github.io/<repo-name>/`

That URL works on desktop and mobile — the layout is responsive.

## Limitations of the static build

- **Image files (.jpg/.png) and Word docs (.doc/.docx) can't be text-extracted
  in the browser** — there's no OCR or document parser running client-side.
  Paste their text into the Symptoms box instead if you need that content
  analyzed.
- Disease prediction and the drug database are rule-based reference data
  embedded in the page, not a trained ML model.
- This tool is for research/informational exploration only — it is **not**
  a diagnostic tool and does not replace clinical judgment.

## File extraction support (in-browser)

| Format | Supported | Method |
|---|---|---|
| `.pdf` | ✅ | pdf.js text layer extraction |
| `.txt` / `.csv` / `.md` | ✅ | native browser text decode |
| `.jpg` / `.png` / `.tiff` | ❌ | needs server-side OCR |
| `.doc` / `.docx` | ❌ | needs server-side parser |

## Tech

Single HTML file. Vanilla JS, Chart.js, D3.js (both loaded from CDN), pdf.js
(loaded on demand only when a PDF is uploaded). No npm install, no framework,
no transpilation.
