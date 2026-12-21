# 🔎 StudyFind

**A search engine for your own lecture slides.**
*Describe the idea you forgot, and get the exact slide.*

StudyFind indexes your lecture PDFs and answers questions in **English, Arabic or Franco-Arabic**. It returns the course, the lecture and the slide number. The retrieval engine (inverted index, BM25, TF-IDF and re-ranking) is written without a search library.

CS301 Information Retrieval Systems · December 2026

## Features

- **Three ways to ask:** `inverted index`, `فهرس معكوس`, `ya3ny eh tf-idf`
- **Exact slide viewer** with previous / next and highlighted words
- **BM25 or TF-IDF**, with course and lecture filters
- **Query understanding:** hand-written glossary and synonym expansion
- **Study tools:** fill-in-the-blank quiz, related slides, saved list (web app)
- **Evaluation:** MRR, Hit@3, Precision@3 and an ablation study
- **Offline web app:** the same search logic rewritten in JavaScript

## How it works

```
Lecture PDFs → Load and clean → Stem and remove stop words → Index (BM25, TF-IDF)
                                                                   ↓
Query → Normalise → Glossary → Synonyms →            Score → Re-rank → Slides
```

Each PDF page is one searchable slide. Titles count three times. BM25 uses `k1 = 1.5` and `b = 0.75`.

| Re-ranking rule | Effect on score |
|---|---|
| Coverage of the query words | × (0.6 + 0.4 × share matched) |
| Adjacent words found as a phrase | +20% per pair, up to × 1.4 |
| Recap, overview and similar slides, or slide 1 | × 0.65 |
| Definitions, theorems, formulas (exam hint) | × 1.15 |

## Getting started

### 1. Organise your slides

Use one folder per course. The lecture number is read from the file name.

```
My Drive/                      (or my_courses/ on your computer)
├── Information Retrieval/
│   ├── L1.pdf
│   └── L2.pdf
└── Operating Systems/
    └── Lecture 3.pdf
```

PDFs need a text layer. Scanned images are reported and skipped.

### 2a. Run in Google Colab

1. Upload `StudyFind.ipynb` to [Google Colab](https://colab.research.google.com).
2. Put your course folders in **My Drive**.
3. Choose **Runtime → Run all** and allow Drive access.
4. Click **Open StudyFind** under the *Open the app* cell.

The notebook installs what it needs on top of Colab's packages.

### 2b. Run locally

Tested with Python 3.12.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook StudyFind.ipynb
```

Put your course folders in `./my_courses` next to the notebook, then run all cells. To use another folder, set `STUDYFIND_ROOT` before starting Jupyter:

```bash
export STUDYFIND_ROOT="/path/to/courses"        # macOS / Linux
$env:STUDYFIND_ROOT = "C:\path\to\courses"      # Windows PowerShell
```

Google Drive links are only created in Colab. [Node.js](https://nodejs.org) is optional and lets the self-check validate the JavaScript.

## Configuration

Edit the **CONFIG** block in the first code cell.

| Setting | Default | Meaning |
|---|---|---|
| `SKIP_LOOSE` | `True` | Ignore PDFs that are not inside a course folder |
| `USE_SAMPLE_IR` | `False` | Download public Stanford CS276 slides as sample data |
| `DEMO_COURSES` | `["Information Retrieval"]` | Courses included in the public demo |
| `RENDER_SLIDES` | `True` | Create slide images for the viewer |
| `BUNDLE_PDFS` | `True` | Copy PDFs into the app packages |
| `LINK_DRIVE` | `True` | Link results to files in Google Drive (Colab) |
| `LIVE_LINK` | `False` | Create a temporary public link (Colab) |

To understand more Arabic or Franco words, add them to `GLOSS`. Synonyms go in `SYN_RAW`.

## Output

| Package | Audience | Contents |
|---|---|---|
| `StudyFind_full.zip` | Private | All courses, full text, PDFs, slide images |
| `StudyFind_demo.zip` | Public | Only `DEMO_COURSES`, text cut to 300 characters, no Drive IDs |

In Colab the zips are saved to `My Drive/StudyFind/app`. Locally they are in `./StudyFind_app`. **Extract the whole zip**, then open `index.html`.

To publish, drag the extracted **demo** folder into [Netlify Drop](https://app.netlify.com/drop) or use GitHub Pages.

> ⚠️ The demo package still contains the slide images and PDFs of the demo courses. Publish only material you are allowed to share. Never publish the full package.

## Evaluation

The test set has 20 queries (12 English, 4 Franco-Arabic, 4 Arabic), mostly matching an Information Retrieval course. Queries with no relevant slide in your files are skipped, so scores depend on your data. Section 7 of the notebook compares:

1. TF-IDF
2. BM25
3. BM25 + exam boost
4. + query expansion
5. + coverage, phrase and meta-slide rules (final)

## Limitations

- Scanned PDFs, PPTX and DOCX are not supported.
- The glossary is hand-written, so unknown words are not translated.
- Matching is by words, not meaning.
- The test set is small and written by the team.

## Future work

OCR, hybrid semantic search, a learned glossary, user feedback and query spelling correction.

## Team

- Romisaa Mohamed
- Judy Ahmed
- Khadija Hatem
- Mariam Mohamed Ahmed
- Mariam Mamdouh
- Rawan Adel
