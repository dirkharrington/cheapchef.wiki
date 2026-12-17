# API Reference

When running the Express server (`npm run dev` or `npm start`), CheapChef exposes a JSON REST API under `/api`.

---

## `GET /api/health`

Reports server readiness and whether Gemini AI is enabled via `GEMINI_API_KEY`.

### Response `200 OK`
```json
{
  "status": "ok",
  "geminiAvailable": false,
  "defaultModel": "gemini-2.5-flash"
}
```

---

## `GET /api/bogos`

Fetches active Publix Weekly Ad BOGO deals for a 5-digit US ZIP code via Flipp (cached for 30 minutes per ZIP).

### Query Parameters
| Parameter | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `zip` | Yes | — | 5-digit US postal code (`/^\d{5}$/`) |
| `refresh` | No | `false` | Pass `true` to bypass the 30-minute in-memory cache |

### Response `200 OK`
```json
{
  "zipCode": "33101",
  "storeName": "Publix",
  "validRange": "Dec 17 – Dec 24",
  "source": "flipp",
  "items": [
    {
      "id": "flipp-1059952711",
      "name": "Perdue Boneless Skinless Chicken Breasts",
      "saleStory": "Buy 1 Get 1 Free",
      "price": null,
      "priceText": "BOGO",
      "category": "protein",
      "isCookingIngredient": true,
      "imageUrl": "https://...",
      "source": "flipp",
      "selected": true
    }
  ]
}
```
If no Publix flyer exists for that ZIP or the upstream feed is unreachable, the endpoint still returns `200 OK` with `items: []` and a user-facing `notice` string.

### Error `400 Bad Request`
```json
{
  "error": "Please provide a valid 5-digit US ZIP code (e.g., 33101)."
}
```

---

## `GET /api/bogos/sample`

Returns the built-in 33-item sample Publix BOGO dataset.

### Response `200 OK`
```json
{
  "storeName": "Publix (Sample Weekly Ad)",
  "validRange": "Wed Dec 16 – Tue Dec 22",
  "source": "sample",
  "items": [ "..." ]
}
```

---

## `POST /api/bogos/parse`

Parses raw copied Publix BOGO text or line-by-line grocery items into structured `BogoItem[]`.

### Request Body
```json
{
  "rawText": "GreenWise Boneless Chicken Breasts\nSave up to $7.99\nRao's Marinara Sauce"
}
```

### Response `200 OK`
```json
{
  "storeName": "Publix (Pasted Deals)",
  "source": "manual",
  "items": [
    {
      "id": "manual-greenwise-boneless-chicken-breasts-1",
      "name": "GreenWise Boneless Chicken Breasts",
      "price": 7.99,
      "priceText": "BOGO · Save up to $7.99",
      "saleStory": "Buy 1 Get 1 Free",
      "category": "protein",
      "isCookingIngredient": true,
      "source": "manual",
      "selected": true
    }
  ]
}
```

### Error `400 Bad Request`
Returned when `rawText` is shorter than 2 characters or contains no recognizable item lines.

---

## `POST /api/menu/generate`

Generates a 7-day dinner menu (`Monday`–`Sunday`) and categorized shopping list from selected BOGO items.

### Request Body
```json
{
  "bogoItems": [ "..." ],
  "preferences": {
    "servings": 4,
    "dietaryTags": ["gluten-free"],
    "maxPrepMinutes": 45,
    "pantryStaples": ["olive oil", "garlic"]
  },
  "zipCode": "33101",
  "validRange": "Dec 17 – Dec 24",
  "mode": "auto"
}
```
- `mode`: `"auto"` (default — uses Gemini if `GEMINI_API_KEY` is set, else local matcher), `"gemini"`, or `"local"`.
- At least one item in `bogoItems` must have `selected: true`; otherwise returns `400 Bad Request`.

### Response `200 OK`
```json
{
  "menu": {
    "id": "uuid",
    "createdAt": "2026-12-17T17:00:00.000Z",
    "zipCode": "33101",
    "validRange": "Dec 17 – Dec 24",
    "generator": "local",
    "summary": "Built a 7-night dinner menu for 4 using 18 Publix BOGO deals...",
    "estimatedBogoCount": 18,
    "days": [ "..." ],
    "shoppingList": {
      "bogo": [ "..." ],
      "filler": [ "..." ],
      "pantry": [ "..." ]
    }
  },
  "fallbackNotice": "Optional notice if Gemini fell back to local mode"
}
```
