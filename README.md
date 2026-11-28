# MediLife AI — Şəfa
Hackathon demo. All medication schedules, pharmacy partners and payment data are synthetic. Not a clinical system.

## Windows / local
1. Extract ZIP. Open `.env` and replace `YOUR_API_KEY` with your Google AI Studio Gemini key. Never commit it.
2. Open terminal inside this folder.
```powershell
py -m pip install -r requirements.txt
py -m uvicorn main:app --host 0.0.0.0 --port 8000
```
Open http://localhost:8000 (not the HTML file directly). Python 3.10+ required.

## Render
Upload this directory to a private or public Git repository WITHOUT `.env`. Create a Python Web Service, set build command `pip install -r requirements.txt`, start command `uvicorn main:app --host 0.0.0.0 --port $PORT`, and set GEMINI_API_KEY in Environment. Open HTTPS URL on your phone. Microphone and camera require permission. Render ephemeral storage may reset on redeploy; use persistent disk and DB_PATH if needed. This public demo has no authentication/rate limits; keep URL private and use synthetic data only.

## Voice demo
Open Voice, tap the crystal, speak, tap again to submit recording. Gemini transcribes it, performs tool calling for clear explicit intake reports and generates audio (if model/quota/language supports it); otherwise text/browser voice fallback. Say: “Bu gün hansı dərmanları qəbul etməliyəm?” Then: “Amlodipin və Vitamin D3 qəbul etmişəm.” Home and Calendar update using backend SQLite. Double-click logo to reset. Fixed demo day is November 28, 2026. Pharmacy, Auto-Pay, notifications are existing frontend simulations; real push not implemented. OCR extracts visible fields for review, does not prescribe or change plan. Mini RAG uses keyword retrieval over three reference entries. No real prescription/patient data.

Default Gemini models: gemini-2.5-flash and gemini-2.5-flash-preview-tts. If not available for your key, configure GEMINI_MODEL and GEMINI_TTS_MODEL in .env/Render. Voice is turn-based (not streaming Live API). Audio quality, TTS language support, quotas and actual Gemini calls require your key and real-device verification.

Sources: https://ai.google.dev/gemini-api/docs/audio ; https://ai.google.dev/gemini-api/docs/function-calling ; https://ai.google.dev/gemini-api/docs/speech-generation ; https://ai.google.dev/gemini-api/docs/image-understanding
