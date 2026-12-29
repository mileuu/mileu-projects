# mileu projects

Website: https://mileuu.github.io/mileu-projects/

The start page lets you choose a project. Direct links:

- one-eyed starfish: https://mileuu.github.io/mileu-projects/?starfish (Red = Bárbara, Purple = Mileu, Green = Jonathan)
- i swallow noise to stay quiet: https://mileuu.github.io/mileu-projects/?noise (Red = Bárbara, Purple = Mileu)

How it works:

- The page is `index.html` on `main`; projects are listed in `PROJECTS` near the top of its script.
- Content lives on the `data` branch, and every save is a commit. Starfish uses the root (`doc.json`, `vault.json`, `files/`), noise uses the same files inside `noise/`.
- `vault.json` is the encrypted `_important` page. `keys.json` holds the GitHub key, encrypted once per passkey, and is shared by both projects.
- Add `&local` to a link (`?noise&local`) for a test mode that only saves in your browser.
