# Udhaar Awaaz

A voice-first udhaar (credit) bookkeeper for kirana shopkeepers in India. The shopkeeper speaks in Hindi or Hinglish, the app confirms aloud, and the ledger updates. No typing or forms are needed.

## Run it

```
git clone <this repo>
cd udhaar-awaaz
docker compose up
```

Open http://localhost:8080 in Chrome.

Environment variables: none. API keys: none. Voice input uses the browser's built-in speech recognition (Chrome on Android or desktop, language hi-IN), so no key is needed. Microphone access needs https or localhost.

## What works

- Add udhaar: "Ramesh ne 450 ka saaman liya, udhaar". The app asks "Ramesh, 450 rupaye udhaar, sahi hai?" and saves after "haan".
- Record a payment: "Ramesh ne 200 diye".
- Check a balance: "Ramesh ka kitna baaki hai".
- Daily summary: "Aaj ka hisaab".
- Low-confidence or unclear speech is never saved. The app says "Awaaz saaf nahi aayi, phir se boliye".
- A new name is announced as "Naya customer" before it is saved.
- Data is stored in the browser (localStorage). Five demo customers are included.
- If the browser has no speech support, a text box and example buttons run the same flow.

## Not built yet

- WhatsApp and SMS reminders
- Asking which customer when two names sound alike
- Spoken number words such as "paanch sau" (digits work, as Chrome usually returns digits)
- Offline sync and a backend
