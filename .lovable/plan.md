

# Serve Sitemap from Root Domain

## Problem
Google Search Console requires the sitemap to be hosted on the same domain being indexed. A Supabase edge function URL won't work — it needs to be at `https://dentistsdeals.lovable.app/sitemap.xml`.

## Solution
Since this is a Vite SPA, we can serve a static `sitemap.xml` from the `public/` folder. However, with ~987 dentists across ~210 cities, we need a dynamically generated sitemap. The approach:

1. **Create the sitemap edge function** — same as before, queries `dentist_scrapes` for all cities and dentist `place_id`s, outputs XML.

2. **Add a static redirect/proxy** — Place a `public/sitemap.xml` that redirects isn't possible in a static SPA. Instead, we'll use a **build-time script** approach OR a simpler method:

   **Recommended approach**: Add a Vite plugin that generates `sitemap.xml` at build time by calling the edge function during the build, placing the output in `dist/sitemap.xml`. But since data changes infrequently (scraping stopped), a simpler option works:

   **Simplest approach**: Create a script that queries the database and generates a static `public/sitemap.xml` file. Run it once now and whenever data changes.

   **Alternative**: Create a `/sitemap.xml` route in the React app that fetches from the edge function and returns XML. But SPAs can't serve raw XML on a path — crawlers won't execute JS.

3. **Best viable approach**: Generate the sitemap as a static file now (since scraping has stopped and data is stable), place it in `public/sitemap.xml`, and update `public/robots.txt`.

## Implementation

### Step 1: Create edge function `sitemap`
- `supabase/functions/sitemap/index.ts`
- Queries `dentist_scrapes` for distinct cities and place_ids
- Returns XML sitemap with proper priorities
- Base URL: `https://dentistsdeals.lovable.app`

### Step 2: Generate static `public/sitemap.xml`
- Run a one-time script that calls the edge function and saves the output to `public/sitemap.xml`
- This gets deployed with the app at the root domain

### Step 3: Update `public/robots.txt`
Add:
```
Sitemap: https://dentistsdeals.lovable.app/sitemap.xml
```

## Changes Summary

| File | Change |
|------|--------|
| `supabase/functions/sitemap/index.ts` | New edge function for dynamic sitemap generation |
| `public/sitemap.xml` | Static sitemap generated from database |
| `public/robots.txt` | Add Sitemap directive pointing to root domain |

## Notes
- Since scraping has stopped, the data is stable — a static file works perfectly
- If data changes in the future, just re-run the generation script
- The sitemap will include ~210 city pages + ~987 dentist profile pages + homepage

