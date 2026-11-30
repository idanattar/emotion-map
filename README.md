# מפת הרגש — שלושה ימים בין בית, משפחה וזיכרון

Personal data-visualization project: 12 emotional events over three days.

- `flow.html` — unified flowing layers on a shared intensity axis, with playback and harmonic, data-driven sound.
- `score.html` — per-emotion "score" view.
- `whatsapp/` — מד רגשות לווטסאפ: drop exported WhatsApp chats (.txt / .zip) to count emojis by emotion, per chat and person, by month and as a combined 24-hour day. Runs fully in the browser; no chat data leaves the device.

Open either file through a local server, for example `python -m http.server 8765`, then visit `http://localhost:8765/flow.html`.
