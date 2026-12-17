# Menu Generation Engine

CheapChef's planner (`server/services/menuGenerator.ts`) orchestrates two complementary engines so weekly meal planning works both with **Gemini AI** and completely offline/zero-key via the **Local Recipe Matcher**.

---

## Hybrid Orchestration Flow

```mermaid
flowchart TD
    Req["POST /api/menu/generate<br/>(or static client call)"] --> Mode{"mode != 'local'<br/>&& GEMINI_API_KEY set?"}
    Mode -->|Yes| Gemini["generateGeminiWeeklyMenu()<br/>gemini-2.5-flash + MENU_RESPONSE_SCHEMA"]
    Gemini -->|Valid Zod JSON| ReturnGemini["Return { menu } (generator: 'gemini')"]
    Gemini -->|Error / Invalid JSON| Fallback["Log warning & call generateLocalWeeklyMenu()"]
    Fallback --> ReturnFallback["Return { menu, fallbackNotice }"]
    Mode -->|No| Local["generateLocalWeeklyMenu()"]
    Local --> ReturnLocal["Return { menu } (generator: 'local')"]
```

---

## 1. Gemini AI Engine (`geminiMenuService.ts`)

When `GEMINI_API_KEY` is configured on the Express server and `mode` is `"auto"` or `"gemini"`:
- Initializes `GoogleGenAI` from `@google/genai` using `GEMINI_MODEL` (defaults to `gemini-2.5-flash`).
- Enforces **structured JSON output** at the token layer via `responseMimeType: "application/json"` and `MENU_RESPONSE_SCHEMA` (built with `Type` from `@google/genai`).
- Prompts Gemini with all selected BOGO deals (including categories and price notes), household `servings`, `dietaryTags`, `maxPrepMinutes`, and `pantryStaples`.
- Instructs the model to:
  1. Build 7 cohesive dinners ordered `Monday` through `Sunday`.
  2. Reuse 2-for-1 BOGO packages across multiple cuisines/dishes in the week so nothing spoils.
  3. Minimize non-BOGO `filler` groceries and share them across nights.
  4. Include `prepMinutes`, `cookMinutes`, `totalMinutes`, `steps`, and a `chefTip` for each day.
- Parses and validates the output against `WeeklyMenuOutputSchema` (Zod) before returning.

---

## 2. Local Recipe Matcher (`localMenuService.ts` + `recipeCatalog.ts`)

Used automatically in GitHub Pages static mode, when `GEMINI_API_KEY` is unset, when `mode: "local"` is selected, or as a seamless fallback on Gemini errors.

### Catalog (`server/data/recipeCatalog.ts`)
Contains **26 curated weeknight recipes** spanning Italian, Tex-Mex, American, Asian, Mediterranean, Comfort, Seafood, and Vegetarian cuisines—including **10 vegetarian**, **10+ gluten-free**, **7 dairy-free**, and **10+ quick (≤ 30 min)** dinners so every filter combination can assemble a full 7-day menu.

### Filtering & Scoring Algorithm
1. **Dietary & Time Filtering:** Filters `RECIPE_CATALOG` to recipes matching all requested `dietaryTags`, then filters by `maxPrepMinutes` (falling back gracefully only if fewer than 7 recipes qualify). When `"vegetarian"` is active, meat/seafood BOGO deals are also stripped from the matching pool so items like `"Swanson Chicken Broth"` never match vegetarian broth ingredients.
2. **Ingredient Matching & False-Positive Guards:**
   - Expands recipe `matchKeywords` using exact `SYNONYM_GROUPS` (e.g., `["marinara", "tomato sauce"]`, `["pasta", "penne", "spaghetti", "rigatoni", "linguine", "fettuccine"]`, `["bell pepper", "peppers", "sweet pepper"]`).
   - Prevents common grocery false positives:
     - `Meat & Seafood` ingredients skip BOGO items containing `dip`, `broth`, `stock`, `seasoning`, `flavor`, `soup`, `crackers`, or `chips`.
     - `Produce` ingredients skip `ketchup`, `soup`, `juice`, `chips`, `dip`, `sauce`, `jam`, or `jelly`.
     - `marinara` keywords skip `alfredo` sauces.
   - Awards `ing.weight * 10` points for the first match of each BOGO item (`weight = 5` for primary proteins/bases, `2–4` for supporting produce/sauces/cheese).
3. **Greedy 7-Day Selection with Variety & BOGO Reuse:**
   - Picks 7 distinct recipes for Monday–Sunday.
   - **2-for-1 Reuse Bonus (`+8`):** Encourages using a BOGO item on a second night so both units of a BOGO pack are consumed; penalizes (`-4`) a 3rd+ reuse.
   - **Consecutive Variety Penalties:** Penalizes back-to-back nights with the same `primaryProtein` (`-18`) or `cuisine` (`-8`), and discourages using the same protein more than twice all week (`-12`).
4. **Servings Scaling:** Scales ingredient quantities relative to `baseServings = 4` (clean fractions like `1/4`, `1/2`, `3/4` for bulk weights/volumes, and whole-pack counts for jars/boxes/cans).
5. **Shopping List Consolidation:**
   - **`bogo`:** Deduplicated matched BOGO items sorted by how many dinners use them (`2 packs/units (BOGO 1+1)` when used 2+ nights).
   - **`filler`:** Non-BOGO, non-pantry items grouped and sorted by grocery aisle (`Meat & Seafood`, `Produce`, `Dairy & Eggs`, `Bakery`, `Pantry & Pasta`, `Frozen`, `Spices & Condiments`, `Other`).
   - **`pantry`:** Items marked `isPantryStaple` or matching user `pantryStaples`.
