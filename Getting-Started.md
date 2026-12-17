# Getting Started

This guide covers setting up **CheapChef** locally for development, production self-hosting, or optional Gemini AI menu generation.

---

## Prerequisites

- **Node.js 20 or newer** (CI runs on Node 22; tested up to Node 25)
- **npm** (bundled with Node.js)

Verify your environment:

```bash
node -v
npm -v
```

---

## Installation

```bash
git clone https://github.com/dirkharrington/cheapchef.git
cd cheapchef
npm install
```

---

## Running Locally

### Development Mode (Hot Reload)
Starts both the Express backend (`tsx watch server/index.ts` on port `3001`) and the Vite dev server (`http://localhost:5173`, proxying `/api/*` to `http://localhost:3001`):

```bash
npm run dev
```

Open **http://localhost:5173** in your browser.

### Production Single-Server Mode
Builds the optimized React bundle into `dist/client/` and serves both static assets and `/api/*` routes from Express on port `3001`:

```bash
npm run build
npm start
```

Open **http://localhost:3001** in your browser.

---

## Optional: Configuring Gemini AI

Out of the box, CheapChef runs with **zero external API keys** using its built-in deterministic **Local Recipe Matcher**. If you want AI-crafted recipes tailored dynamically to each week's exact BOGO combinations:

1. Copy the template file:
   ```bash
   cp .env.example .env
   ```
2. Add your Google Gemini API key to `.env`:
   ```env
   GEMINI_API_KEY=your_gemini_api_key
   GEMINI_MODEL=gemini-2.5-flash
   PORT=3001
   ```
3. Restart the server (`npm run dev` or `npm start`).

In the UI under **Step 3**, the status badge will switch from `Local Recipe Matcher` to `Gemini AI Ready`. You can still switch the engine toggle between **Auto (AI)** and **Local** at any time.

---

## First-Run Walkthrough

1. **Load Deals (Step 1):**
   - Enter a 5-digit Southeast US ZIP code (e.g., `33101` Miami, `32801` Orlando, `33602` Tampa, or `30309` Atlanta) and click **Fetch Publix BOGOs**.
   - Alternatively, switch to **Paste BOGO List** (paste text copied from `publix.com/savings/weekly-ad/bogo`) or **Sample Deals** (`Load Sample Publix BOGOs`).
2. **Select Ingredients (Step 2):**
   - By default, **Cooking Ingredients Only** is active so household items (detergent, paper towels, soda) are excluded automatically.
   - Use the search box, category pills (`Protein`, `Produce`, `Pantry`, `Dairy`, `Bakery`, `Frozen`), or checkboxes to fine-tune what goes into your menu.
3. **Configure & Build (Step 3):**
   - Choose **Servings** (`2`, `4`, or `6`), **Max Time** (`Any`, `≤ 30m`, `≤ 45m`), and optional **Dietary Filters** (`Vegetarian`, `Gluten-Free`, `Dairy-Free`, `Kid-Friendly`).
   - Click **Build 7-Day Menu**.
4. **Cook & Shop:**
   - Click **Recipe** on any Monday–Sunday card to inspect scaled ingredients (tagged `BOGO`, `Filler`, or `Pantry`), step-by-step instructions, and BOGO reuse tips.
   - Switch to the **Shopping List** tab to check off items in-store, copy Markdown text to your clipboard, or print a clean shopping sheet.

---

## Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| "No active Publix BOGO deals were found for ZIP ..." | Publix operates primarily in the Southeast US (`FL, GA, AL, SC, NC, TN, VA, KY`). | Try a Southeast ZIP like `33101`, paste deals from `publix.com`, or load **Sample Deals**. |
| "Could not reach the live Publix circular feed right now." | Upstream Flipp rate limit, timeout (8s), or offline environment. | Use **Paste BOGO List** or **Sample Deals**, or retry with **Refresh**. |
| Menu generated with Local Matcher despite `GEMINI_API_KEY` | Gemini API quota/network error or invalid key; `fallbackNotice` explains the exact error. | Check `.env` key validity and server console logs; Local Matcher ensures uninterrupted planning. |
