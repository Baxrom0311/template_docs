# Imtihon Varaqasi — Exam Sheet Generator

Fill in a form, get a formatted exam sheet as a DOCX. A Flask backend writes the
document with `python-docx` against a fixed template; a React front-end collects
the fields and offers the download.

[![Flask](https://img.shields.io/badge/Flask-backend-000000?logo=flask&logoColor=white)](app.py)
[![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)](frontend/)
[![python-docx](https://img.shields.io/badge/python--docx-DOCX-2B579A?logo=microsoftword&logoColor=white)](app.py)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Flow

```
FormPage.tsx  ──POST /api/generate──>  Flask + python-docx  ──>  DOCX in storage
DownloadPage.tsx  <──GET /api/download/<id>──  send_file
```

Generated documents are tracked in a SQLAlchemy table keyed by UUID, so a sheet can
be re-downloaded from its link without being regenerated. Several sheets can be
pulled down together as a zip.

## Run

```bash
# backend
cp .env.example .env            # set DATABASE_URL
pip install flask flask-cors sqlalchemy python-docx python-dotenv
python migrate.py               # create tables
python app.py

# frontend
cd frontend && npm ci && npm run dev
```

A pre-built front-end is also served from `static/` by Flask directly, so the
backend alone is enough in production.

> **Note** — a `.env` holding a live `DATABASE_URL` was committed to this repo in
> an earlier revision. It has been removed and is now ignored; if you reuse those
> credentials anywhere, rotate them.

## License

MIT — see [LICENSE](LICENSE).
