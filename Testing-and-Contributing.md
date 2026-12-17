# Testing and Contributing

---

## Running Checks

```bash
# Strict TypeScript check across shared/, server/, client/, and tests/
npm run typecheck

# Unit & Supertest API integration suite
npm test

# Production Vite build
npm run build
```

---

## Test Suite Overview (`tests/`)

| File | Coverage |
| :--- | :--- |
| `tests/bogoParser.test.ts` | Positive/negative BOGO regex detection, cooking vs. household classification, boilerplate-stripping paste parser |
| `tests/bogoFetcher.test.ts` | Mocked Flipp `flyers` + `flyers/{id}` responses, skipping Spanish circulars, `BOGO*` name cleanup, 30-min cache hits, out-of-footprint & network timeout notices |
| `tests/localMenuService.test.ts` | 7-day (`Monday`–`Sunday`) generation, distinct dinner titles, `bogo`/`filler`/`pantry` shopping list separation, `vegetarian` filtering, and servings scaling |
| `tests/api.test.ts` | Supertest integration tests against `createApp()` for `/api/health`, `/api/bogos`, `/api/bogos/sample`, `/api/bogos/parse`, and `/api/menu/generate` |

---

## Adding Recipes to the Local Catalog

Recipes live in `server/data/recipeCatalog.ts`. Each `CatalogRecipe` follows this structure:

```ts
{
  id: "unique-kebab-id",
  title: "Sheet-Pan Herb Chicken & Veggies",
  summary: "Short appetizing summary shown on the day card.",
  cuisine: "Mediterranean",       // Used to vary consecutive nights
  primaryProtein: "chicken",      // Used to vary consecutive nights
  baseServings: 4,
  prepMinutes: 10,
  cookMinutes: 20,
  dietaryTags: ["gluten-free", "dairy-free", "kid-friendly"],
  ingredients: [
    {
      name: "Boneless skinless chicken breasts",
      quantityNum: 1.5,
      unit: "lbs",
      aisle: "Meat & Seafood",
      isPantryStaple: false,
      matchKeywords: ["chicken breast", "chicken"],
      weight: 5                   // 5 = hero ingredient, 2-3 = supporting
    }
  ],
  steps: [
    "Step 1...",
    "Step 2..."
  ],
  chefTip: "Helpful note on reusing the 2nd BOGO pack."
}
```

### Guidelines for New Recipes
- Keep `dietaryTags` accurate so filters (`vegetarian`, `gluten-free`, `dairy-free`, `kid-friendly`) never return mismatched ingredients.
- Keep `matchKeywords` specific enough to avoid false positives (e.g., use `"chicken breast"` rather than bare `"chicken"` when matching raw poultry).
- Run `npm run typecheck && npm test` before opening a pull request.
