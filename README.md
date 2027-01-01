# News Classifier

## Content

- **Dark UI** — cyan-on-black, with result cards and a confidence chart
- **Confidence threshold slider** — filter results dynamically (sidebar)
- **Export results** — JSON and CSV download per scan
- **Session stats** — scan count and total inference time tracked live

## Manual:
```bash
python -m venv venv
# Windows: venv\Scripts\activate
# Mac/Linux: source venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Notes
- First run downloads the BART-large-MNLI model (~1.6 GB) once; cached after that
- GPU auto-detected if available (CUDA)
