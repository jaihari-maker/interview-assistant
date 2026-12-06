# Parakeet AI — Live Interview Copilot

A mobile-first single-page interview assistant with live browser transcription and Gemini answers.

## Run

Open `index.html` locally, or serve the repository with GitHub Pages or any static server.

## Use

1. Open the app in Chrome or Edge.
2. Add a Gemini API key in **Context**.
3. Allow microphone access.
4. Tap **Listen** while the interviewer speaks, then tap **Get Answer**.

The API key is stored only in browser local storage. For public deployment, a browser API key can be restricted in Google Cloud and is still visible to users; prefer a backend proxy for production.
