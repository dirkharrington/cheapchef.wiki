# CheapChef Wiki

Welcome to the **CheapChef** documentation wiki! CheapChef is a full-stack TypeScript web application that fetches weekly **Publix Buy One, Get One (BOGO)** grocery deals and builds a cohesive **7-day dinner menu** with scaled recipes and a categorized shopping list.

- **Live App (GitHub Pages):** https://dirkharrington.github.io/cheapchef/
- **Repository:** https://github.com/dirkharrington/cheapchef

---

## How CheapChef Works

1. **Ingest BOGOs:** Enter a 5-digit Publix ZIP code (live Flipp feed), paste deals directly from `publix.com`, or load the built-in 33-item sample dataset.
2. **Filter Cooking Ingredients:** CheapChef automatically separates dinner-ready ingredients from household/beverage/snack BOGOs and lets you toggle individual deals.
3. **Generate 7 Dinners:** Customize servings (`2`, `4`, or `6`), max prep + cook time, and dietary tags (`Vegetarian`, `Gluten-Free`, `Dairy-Free`, `Kid-Friendly`). CheapChef uses **Gemini (`gemini-2.5-flash`)** when `GEMINI_API_KEY` is configured or its **Local Recipe Matcher** (26 curated recipes) out of the box.
4. **Shop Smarter:** View your consolidated grocery list grouped into **Publix BOGO Deals** (reusing 2-for-1 packs across the week), **Filler Items (by aisle)**, and **Pantry Check**.

---

## Wiki Contents

| Page | Description |
| :--- | :--- |
| [Getting Started](Getting-Started) | Prerequisites, local install, `.env` setup for Gemini AI, and troubleshooting |
| [Architecture](Architecture) | Dual-mode design (Express + Vite vs. GitHub Pages static mode), schemas, and `localStorage` |
| [Publix BOGO Ingestion](Publix-BOGO-Ingestion) | Flipp circular API discovery, BOGO filtering, category classifier, and paste parser |
| [Menu Generation Engine](Menu-Generation-Engine) | Hybrid Gemini + Local Recipe Matcher scoring, variety rules, and scaling |
| [API Reference](API-Reference) | Complete Express REST API endpoints, payloads, and error responses |
| [Deployment and GitHub Pages](Deployment-and-GitHub-Pages) | Automated GitHub Pages builds, self-hosting, and GitHub Wiki sync |
| [Testing and Contributing](Testing-and-Contributing) | Vitest + Supertest suites and how to add new recipes or classification rules |
