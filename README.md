# Personal Inventory v2

Static GitHub Pages inventory with:
- items, owners, locations and containers
- hierarchical locations
- nested containers
- Data Matrix generation
- Data Matrix camera scanning
- search and categories
- local editing
- JSON import/export
- mobile-friendly UI

GitHub Pages cannot securely write to its own repository. Edits are therefore stored in browser localStorage. Use **Export database**, replace `data/inventory.json` in GitHub, and commit/push.

Keep Data Matrix labels limited to permanent IDs such as `ITM-000183` or `BOX-000012`; mutable data stays in the JSON database.

Setup: copy files into a repository, then GitHub Settings → Pages → Deploy from branch → root. Use the HTTPS Pages URL on your phone because camera access requires HTTPS.

External browser libraries are loaded from unpkg: ZXing Browser for Data Matrix scanning and bwip-js for Data Matrix generation.
