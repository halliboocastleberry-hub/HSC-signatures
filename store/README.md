# HSC Signatures digital store (preview, not live)

- `catalog.mjs` is the shelf. Add a product by adding one entry.
- `pink-butterflies/` is the demo. What people type stays in their own browser.
- `../worker.mjs` keeps the Notify me list and support messages (Cloudflare Worker with a D1 database bound as `DB` and the `store` folder bound as `ASSETS`). It is not deployed.
- To look at it on a computer: `node serve.mjs` from the top folder, then open http://localhost:8930

Nothing can be bought here yet. The original page at the top of this repo has not been changed. `index.html` pages carry `noindex` until launch.

The `../shop` folder is the second version: a regular online shop with real screenshots of the apps. Look at it with `node serve.mjs shop`.
