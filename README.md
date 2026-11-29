# Abdelalim Toum — Personal Portfolio & AI Twin

[![Deployed on Vercel](https://img.shields.io/badge/Vercel-Deployed-black.svg)]()
[![Backend](https://img.shields.io/badge/Backend-alim--cv--bot-blue.svg)](https://github.com/HAROUNTOUM/alim-cv-bot)
[![License](https://img.shields.io/badge/License-MIT-green.svg)]()

Interactive portfolio of **Abdelalim Toum** — AI & Systems Engineer. Featuring a neo-brutalist interactive UI, GSAP scroll-driven transitions, and **3_alim**, an embedded multilingual AI twin assistant.

---

## 🌟 Features

- **🎨 Modern Neo-Brutalist Design:** High-contrast typography, interactive cards, smooth GSAP curtain wipes, and interactive WebGL canvas scenes.
- **🤖 3_alim Embedded AI Twin:** An interactive AI assistant avatar that responds to visitors in English, French, and Arabic, intelligently navigating the portfolio sections.
- **🌐 Multilingual & Freelance Directory:** Direct access to Abdelalim's verified Upwork, Fiverr, Mostaql, and Khamsat profiles.
- **🚀 Static Export Architecture:** Optimized for lightning-fast edge delivery on **Vercel** with zero server overhead.

---

## 📂 Repository Structure

- `index.html`: Main landing page with interactive chapters, GSAP animations, and 3_alim widget trigger.
- `chat.html`: Dedicated 3_alim conversation interface with custom GeistMono and Archivo typography.
- `_next/`: Static production chunks, CSS stylesheets, and pre-rendered web fonts.
- `alim-anime-avatar.png`: AI Twin illustration avatar.
- `portrait-cutout.webp`: Hero section photography.
- `vercel.json`: Edge routing, cache-control, and security headers configuration.

---

## 🚀 Deployment on Vercel

1. Import this repository in [Vercel](https://vercel.com).
2. Set **Framework Preset** to **Other** (Static Site).
3. The root directory is `./`.
4. Click **Deploy**.

To connect the live **3_alim** AI backend, deploy [HAROUNTOUM/alim-cv-bot](https://github.com/HAROUNTOUM/alim-cv-bot) on Render and point the backend URL in `chat.html` or widget settings.

---

## 📜 License

MIT License © 2026 [Abdelalim Toum](https://github.com/HAROUNTOUM).
