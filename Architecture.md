# Architecture

CheapChef is a strict TypeScript monorepo sharing domain types, Zod validation schemas, and core grocery/planning services across both a full-stack Express + Vite runtime and a zero-backend static browser mode for GitHub Pages.

---

## Dual-Mode Execution Model

```mermaid
flowchart TB
    subgraph Browser["Browser (React 19 + Vite)"]
        App["App.tsx + Components"]
        ApiClient["client/src/api.ts"]
        Storage["localStorage (cheapchef:*)"]
        App <--> ApiClient
        App <--> Storage
    end

    subgraph FullStack["Full-Stack Mode (VITE_STATIC_MODE != true)"]
        Express["Express 5 Server (server/index.ts)"]
        Routes["/api/bogos & /api/menu"]
        GeminiSvc["geminiMenuService.ts"]
        Express --> Routes
        Routes --> GeminiSvc
    end

    subgraph SharedCore["Shared TypeScript Modules (Browser & Node Safe)"]
        Fetcher["bogoFetcher.ts"]
        Parser["bogoParser.ts"]
        LocalMenu["localMenuService.ts"]
        Catalog["recipeCatalog.ts + sampleBogos.ts"]
    end

    ApiClient -->|"HTTP /api/*"| Express
    ApiClient -->|"Static Mode (GitHub Pages)"| SharedCore
    Routes --> SharedCore
    Fetcher -->|"HTTPS JSON"| Flipp["backflipp.wishabi.com"]
    GeminiSvc -->|"@google/genai"| GeminiAPI["Gemini API (gemini-2.5-flash)"]
```

### Why Dual Mode?
- **Local / Self-Hosted (`npm run dev`, `npm start`)** runs the Express 5 server so `GEMINI_API_KEY` stays private on the server, `/api/bogos` caches Flipp responses in memory, and `dist/client/` is served from the same origin.
- **GitHub Pages (`VITE_STATIC_MODE=true`)** runs 100% in the browser. Because Flipp's `backflipp.wishabi.com` endpoints return `Access-Control-Allow-Origin: *`, `client/src/api.ts` invokes `bogoFetcher.ts`, `bogoParser.ts`, and `localMenuService.ts` directly inside the client bundle without needing an API server.

---

## Shared Contracts (`shared/`)

Both client and server import directly from `shared/`:

- **`shared/types.ts`** defines canonical interfaces:
  - `BogoItem`, `BogoFetchResponse`, `BogoCategory`, `BogoSource`
  - `MealPlanPreferences`, `DayRecipe`, `RecipeIngredient`, `DayOfWeek`
  - `ShoppingListItem`, `ShoppingAisle`, `WeeklyMenu`, `GenerateMenuResponse`, `HealthResponse`
- **`shared/schemas.ts`** defines Zod schemas:
  - `ParseBogosRequestSchema` — validates `{ rawText }` (trimmed, min length 2)
  - `GenerateMenuRequestSchema` — validates `bogoItems`, `preferences`, optional `zipCode` (`/^\d{5}$/`), `validRange`, and `mode` (`"auto" | "gemini" | "local"`)
  - `WeeklyMenuOutputSchema` — enforces exact 7-day (`Monday`–`Sunday`) structure and categorized shopping list shape on Gemini JSON responses

---

## Client State & Persistence

All user state lives in `client/src/App.tsx` and persists automatically to `localStorage`:

| Key | Type | Purpose |
| :--- | :--- | :--- |
| `cheapchef:zip` | `string` | Last entered 5-digit ZIP code (defaults to `"33101"`) |
| `cheapchef:bogos` | `BogoItem[]` | Currently loaded BOGO items and per-item `selected` flags |
| `cheapchef:meta` | `{ storeName?, validRange? }` | Active circular metadata badge |
| `cheapchef:prefs` | `MealPlanPreferences` | Servings, dietary tags, max prep time, and pantry staples |
| `cheapchef:menu` | `WeeklyMenu \| null` | Most recently generated 7-day dinner menu |
| `cheapchef:checks` | `Record<string, boolean>` | Checked/unchecked state for Shopping List items (`"${kind}:${name}"`) |

Whenever a new menu is generated, `cheapchef:checks` resets cleanly while `cheapchef:bogos` and `cheapchef:prefs` remain preserved.
