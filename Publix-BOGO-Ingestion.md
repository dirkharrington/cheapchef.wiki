# Publix BOGO Ingestion

CheapChef supports three BOGO ingestion paths implemented across `server/services/bogoFetcher.ts`, `server/services/bogoParser.ts`, and `server/data/sampleBogos.ts`.

---

## 1. Live ZIP Code Lookup (`bogoFetcher.ts`)

Because Publix does not expose a public REST API for its weekly circulars, CheapChef queries Flipp's public circular backend (`https://backflipp.wishabi.com/flipp`) using a 5-digit US ZIP code (`/^\d{5}$/`).

### Discovery & Fallback Pipeline

```mermaid
flowchart TD
    Start["fetchPublixBogosByZip(zip)"] --> Cache{"30-min cache hit<br/>& !refresh?"}
    Cache -->|Yes| ReturnCached["Return cached BogoFetchResponse"]
    Cache -->|No| Flyers["GET /flipp/flyers?locale=en-us&postal_code={zip}"]
    Flyers --> Pick["pickPublixFlyer()<br/>Skip Liquor/Pharmacy/Catering/Aprons/Español<br/>Prefer 'Weekly Ad'"]
    Pick --> Detail1["GET /flipp/flyers/{id}"]
    Detail1 -->|Empty / Error| Detail2["GET /flipp/flyers/{id}/flyer_items"]
    Detail1 -->|Items found| Filter["Filter via isBogoText() + cleanFlippItemName()"]
    Detail2 -->|Items found| Filter
    Detail2 -->|Empty| Search["Fallback: GET /flipp/items/search?q=Publix"]
    Search --> Filter
    Filter --> Classify["classifyBogoItem() + deduplicate + sort cooking first"]
    Classify -->|">= 1 item"| SaveCache["Cache 30 min & return"]
    Classify -->|"0 items"| Notice["Return empty items[] with helpful notice"]
```

### Important Real-World Behaviors Handled
- **Spanish & Specialty Circular Filtering:** In regions like South/Central Florida (`33101`, `32801`), Flipp returns multiple Publix flyers (`Anuncio Semanal Español`, `Weekly Ad`, `Extra Savings`, `Liquor Ad`). `pickPublixFlyer()` excludes `liquor`, `pharmacy`, `catering`, `aprons`, `español`, and `spanish`, preferring the exact English `Weekly Ad`.
- **Name & Price Normalization:** `cleanFlippItemName()` strips trailing `BOGO*`, `BOGO`, `†`, and `*` markers (e.g., `"Perdue Boneless Skinless Chicken Breasts BOGO*"` becomes `"Perdue Boneless Skinless Chicken Breasts"`). Price text pulls numeric `current_price` or falls back to `sale_story` (e.g., `"BOGO · SAVE UP TO $6.49"`).
- **30-Minute TTL Cache & 8s Timeout:** Results are cached per ZIP in memory for `30 * 60 * 1000` ms unless `refresh=true` is passed. Network requests enforce an 8-second `AbortSignal.timeout(8000)`.
- **Browser Compatibility:** When running in static GitHub Pages mode (`typeof window !== "undefined"`), `User-Agent` is omitted so browser CORS requests to `backflipp.wishabi.com` succeed cleanly without forbidden header warnings.

---

## 2. BOGO Detection & Classification (`bogoParser.ts`)

### `isBogoText(text)`
Matches true 1-for-1 offers while explicitly rejecting multi-buy or half-off promotions:
- **Matches:** `BOGO`, `B1G1`, `Buy 1 Get 1`, `Buy 1, Get 1 Free`, `Buy One Get One Free`
- **Rejects:** `Buy 2 Get 1`, `Buy 3 Get 1`, `Buy 1 Get 1 50% Off`, `Half Off`, `Save $1.00 on 2`, `2 for $5`

### `classifyBogoItem(name, description)`
Assigns each deal a `BogoCategory` and `isCookingIngredient` boolean so non-dinner deals are unchecked by default:

| Category | `isCookingIngredient` | Examples |
| :--- | :--- | :--- |
| `protein` | `true` | Chicken, turkey, beef, steak, pork, sausage, shrimp, salmon, tofu |
| `produce` | `true` | Spinach, salad kits, bell peppers, grape tomatoes, mushrooms, potatoes, broccoli |
| `dairy` | `true` | Mozzarella, cheddar, parmesan, butter, sour cream, yogurt, milk, eggs |
| `bakery` | `true` | Brioche buns, sourdough loaf, bread, rolls, pita, naan |
| `frozen` | `true` (cooking) / `false` (desserts) | Steamfresh broccoli, ravioli, gnocchi (`true`); ice cream/frozen novelties (`false`) |
| `pantry` | `true` | Marinara, Alfredo, pasta, rice, black beans, broth, tortillas, salsa, olive oil |
| `snacks` | `false` | Chips, crackers, cookies, candy, ice cream, cereal |
| `beverage` | `false` | Soda, seltzer, energy drinks, coffee pods, beer, wine |
| `household` | `false` | Laundry detergent, paper towels, toilet paper, cleaners, pet food, batteries |
| `other` | `true` | Uncategorized items (kept available for user toggle) |

---

## 3. Manual Paste Parser (`parsePastedBogos`)

Designed for raw text copied straight from `publix.com/savings/weekly-ad/bogo` or typed manually:
- Splits on newlines or bullets (`•`), and supports single-line comma-separated lists (except `"Buy 1, Get 1"` phrases).
- Strips UI boilerplate lines (`Add to List`, `View Details`, `Buy 1 Get 1 Free`, `Valid ...`, `Limit ...`, `Clip Coupon`).
- Attaches standalone size lines (`16 oz tray`, `5 lb bag`) as `description` and standalone price lines (`Save up to $7.99`) as `price` / `priceText` onto the preceding item.
- Deduplicates case-insensitively and preserves cooking-ingredient selection defaults.

---

## 4. Sample Dataset (`server/data/sampleBogos.ts`)

`getSampleBogos()` returns 33 realistic Publix BOGO items (29 cooking ingredients across proteins, produce, pantry, dairy, bakery, and frozen, plus 4 non-dinner items—Tide Pods, Bounty Paper Towels, Coca-Cola, Ben & Jerry's—to demonstrate cooking-ingredient filtering).
