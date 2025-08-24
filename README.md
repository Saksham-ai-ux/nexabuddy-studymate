# StudyMate (NexaBuddy) — Web Study Buddy (MVP)

A lightweight Next.js site with a **friendly study companion** for Indian board students.
No paid APIs required for this version — everything is mocked so you can launch & test fast.

## ✨ Features (MVP)
- Chat-like interface (friendly, stress‑free tone)
- Commands: **plan**, **quiz**, **streak**, **break**, **focus**
- Quick Quiz (seeded with Class 10 & 12 items)
- Mini study plan & streaks
- JSON import for your own quiz bank (`/data/boards.json`)

## 🛠 How to Deploy (No coding required)
1. Create **GitHub** account and a new repository (e.g., `nexabuddy-studymate`).
2. Upload all files from this folder to the repo (use GitHub web UI → *Add files* → *Upload files*).
3. Create a **Vercel** account → *New Project* → Import your GitHub repo → Deploy.
4. You’ll get a live link like `https://yourname.vercel.app` to share.

## 🧪 Local (optional)
```bash
npm install
npm run dev
# open http://localhost:3000
```

## 📚 Add Your Content
- Edit `data/boards.json` to add your own questions and answers.
- On the website, the Quick Quiz uses items from this file.

## 🚀 Upgrade Later
- Replace the `mockSolve()` function in `pages/index.js` with a real LLM call (OpenAI).
- Add image OCR and text-to-speech when ready.
- Add login/payments for ₹99/month Pro plan.

---

© 2025 StudyMate by Saksham Verma
