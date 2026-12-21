<p align="center">
  <img src="https://raw.githubusercontent.com/Rimagination/scansci-portal/main/assets/covers/citation-integrity-lab-cover.webp" alt="Citation Lab" width="600">
</p>

<div align="center">

# Citation Lab

[简体中文](./README.md) · **English**

**[Open Citation Lab](https://citation.scansci.com/)** to match in-text citations to references, check bibliographic metadata and compare a claim with the cited abstract.

</div>

## Try a sample

The app sends input to a server for analysis. Metadata checks also query external databases. Try the built-in sample before using your own text, and submit only material you may share.

1. Select **正文+参考文献** (Text and references), click **示例** (Sample), then **开始** (Start).
2. Click a highlighted marker such as `[1]` or an author–year citation to see the matching record and diagnostics.
3. Compare the title, authors, year and DOI. Check whether the wording of the claim goes beyond the evidence in the abstract.

## Two ways to check citations

| Input | Mode | What to review |
| --- | --- | --- |
| Bibliography only | 仅参考文献 | Compare source records and conflicts before copying or exporting formatted references. |
| Passage and bibliography | 正文+参考文献 | Trace each citation to a reference and identify claims that need a full-text check. |

For example, an abstract might report an association while the passage claims a causal effect. Even with a valid DOI, check the study design and original results before accepting the claim.

## Limits

The backend can query Crossref, OpenAlex, DataCite and Semantic Scholar. For missing matches, check the title and DOI first. Lightweight heuristics compare a claim with an abstract without a model download. Check the full paper for subgroup findings, effect sizes and study design.

## Run locally

From the repository root, create a Python virtual environment.

```bash
python -m venv .venv
```

Activate it with `.\.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS or Linux.

```bash
python -m pip install -r requirements.txt
uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Open the [local app](http://localhost:8000) or the [health endpoint](http://localhost:8000/health). A healthy server returns `{"ok":true}`.

## API and deployment

| Local endpoint | Task |
| --- | --- |
| `POST /api/parse` | Parse text, references and citation markers. |
| `POST /api/verify/metadata` | Check bibliographic records. |
| `POST /api/verify/support` | Compare a claim with an abstract. |
| `POST /api/analyze` | Run the full analysis. |

The [frontend](frontend/app.js) uses same-origin routes on localhost and `.onrender.com`. Other domains default to `www.scansci.com/api/citation/analyze`. Check routing when deploying your own instance. To extend the support check, start with `evaluate_support` in [`backend/verification.py`](backend/verification.py).

### Render example

Connect the repository to a Render Web Service with `.` as the root. Use the build command `pip install -r requirements.txt` and start command `uvicorn backend.main:app --host 0.0.0.0 --port $PORT` from [render.yaml](render.yaml). Check `/health` on the service URL and run a sample. Other deployment options include Railway, Fly.io and your own server.

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fcitation-lab&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fcitation-lab&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fcitation-lab&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/citation-lab">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Fcitation-lab&type=date&legend=top-left)
