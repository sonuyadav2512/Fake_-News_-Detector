# Veritable — Real-Time Fake News Detector

A real-time claim, article URL, and video verification web application powered by a Python FastAPI backend and an interactive editorial UI.

## What It Does
- **Real-Time News Corroboration**: Queries live Google News RSS feeds to check whether reputable wire services and newsrooms are reporting matching stories.
- **Live Fact-Check Search**: Checks live fact-checking outlets (Snopes, PolitiFact, FactCheck.org, Reuters Fact Check, Full Fact, Alt News, BOOM) for matching debunks or verifications.
- **Wikipedia Entity Grounding**: Fetches neutral context summaries for named entities and topics in the claim.
- **Article URL Scraper & Domain Reputation**: Scrapes article headlines, authors, dates, and body text from any public URL while scoring publisher credibility (wire services, public broadcasters, satire outlets, known low-credibility domains).
- **Python NLP & Rhetorical Forensics**: Scores language objectivity, sourcing quality, claim specificity, and rhetorical restraint.
- **Video Link & File Inspection**: Extracts YouTube/Vimeo/OpenGraph metadata on the server (no CORS failures) and supports local video frame preview extraction.
- **Optional AI Boost**: Works 100% with no API key out of the box, with optional Gemini, OpenAI, or Anthropic hybrid synthesis in UI settings or `.env`.

## Run Locally
```powershell
cd C:\Users\LENOVO\Desktop\veritable-fake-news-detector\veritable-fake-news-detector
.\.venv\Scripts\python.exe -m uvicorn app:app --host 127.0.0.1 --port 8000
```
Or double-click `start_veritable.bat`, then open `http://127.0.0.1:8000`.
