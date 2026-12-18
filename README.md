# Grounded 2 Trinket Effect and Recipe Finder

A static, single-page tool for Grounded 2 players: what a trinket's effect is,
how to get it, and its crafting recipe, with a reverse lookup for which
trinkets use a given recipe ingredient.

## Data

37 trinkets parsed from `source.html` (Bloxodes Grounded 2 wiki, "Trinkets"
page, fetched 2026-12-17, HTTP 200), matching the page's own section counters:

- Crafted Trinkets: 7
- Creature Trinkets: 15
- Resource Trinkets: 6
- Unique Trinkets: 1
- Ominent Tokens: 5
- Stranger Trinkets: 3

Fields parsed by label from the page's embedded JSON: `name`, `section`,
`effect`, `howToGetIt`, `recipe`. `recipe` is `null` for any trinket without
one (never invented). The ingredient reverse-lookup strips quantities and the
trailing "at a Forbidden Workbench" suffix some Stranger Trinkets recipes
carry.

Single source; verify in game before relying on any number.

This is an unofficial fan tool, not affiliated with the Grounded 2 developers.
No game assets or logos are used.

## Files

- `index.html` / `data.js` — the product, served as static files.
- `test.js` — known-answer tests (`node test.js`).
- `../extract.py`, `../gen_data.py`, `../parsed.json` — the parser that
  produced `data.js`, kept outside `product/` for audit.

## Running

```
cd product
node test.js
python3 -m http.server 8000   # then open http://127.0.0.1:8000/
```
