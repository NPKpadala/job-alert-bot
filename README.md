# Job Alert Bot

AI-assisted job-alert service: a secured FastAPI backend that uses Google Gemini to understand job content and notify the right people.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white)

## Highlights

- **Google Gemini integration** for understanding and matching job content.
- **Security first** — bearer-token auth, trusted-host middleware, CORS control, and per-client rate limiting (slowapi).
- **Async FastAPI** application with lifespan management and image handling (Pillow).
- **Deploy-ready** — Procfile and `render.yaml` included.

## Run it

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

---

Part of my portfolio — more at [npkpadala.com](https://npkpadala.com).
