# Requested NYT recipe import — November 30, 2026

- Added 14 recipes to `src/data/recipes.ts` and the homepage target list (437 → 451).
- Skipped existing Chicken, Eggplant and Basil Stir-Fry (NYT 784903295); all prior recipe entries and target-list rows preserved.
- Retrieved titles, images, times, yields, 187 ingredient lines and 66 preparation steps from NYT Recipe JSON-LD. Card descriptions are concise summaries.
- Corrected the supplied farro URL to `https://cooking.nytimes.com/recipes/791401712-farro-stew-chicken-meatballs-peas` after the supplied slug returned 404.
- Added dates use November 30 (Pacific time). New target positions are appended in reverse request order so newest-first rendering follows the requested order.
- Production build and TypeScript checks passed.

## Repeat-import notes

Deduplicate by numeric NYT source ID as well as recipe slug. Never regenerate the target list from scratch: it contains curated existing entries. Add both the library entry and target-list row, updating `count`, `position` and `addedAt`.

NYT JSON-LD can nest preparation under `HowToSection.itemListElement`, which can be either an object or an array. Recursively flatten it rather than assuming every top-level instruction has `text`. Fail on missing ingredients or steps. Preserve every original recipe and target row, run the production build, and verify new recipe detail links and images on the live site after pushing.
