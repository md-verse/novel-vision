# Novel Library

A small responsive HTML/CSS/JavaScript library for novels, written chapters and web links. No packages, server, or API keys required.

## Run locally
Open `index.html` in a modern browser. Add a novel, then add written chapters or links. The browser may block loading the adjacent JSON over `file://`; this does not prevent local editing. Use Library tools > Import to open the JSON manually, or serve the folder using `python -m http.server 8000` and visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a repository called `novel-library` on GitHub.
2. Upload `index.html` and `library-data.json` to the repository root (optionally include this README).
3. In repository Settings > Pages, choose Deploy from a branch, select `main` and `/ (root)`, and save.
4. Open the published site at `https://YOUR-USERNAME.github.io/novel-library/` once GitHub finishes deploying.

## Add and publish content
- Click **+ Novel**, fill the title, and save.
- Select the novel, then click **+ Add**. Choose written text or a web page link.
- Written chapters are stored as plain text, including paragraphs. Links can use HTTPS or repository-relative paths such as `chapters/chapter-1.html`. Upload those linked HTML files separately if you use relative paths.
- Use **Edit**, **Delete**, and the up/down controls to manage chapters. Search novels or chapters and navigate with Previous/Next.
- Edits are saved to localStorage in the current browser, not to GitHub. Use **Library tools > Export backup / publishing file**, then upload the exported `library-data.json` to the repository root, replacing the previous version. Commit the change. The published site then uses the new JSON for visitors without local edits.
- A browser with an existing local library will retain its own copy. To load the published version instead, export a backup first, then use **Library tools > Replace local copy with published library**. Importing a backup also replaces the local collection.

## Privacy and limitations
GitHub Pages is static hosting. This project has no login, server-side database, automatic multi-device sync, or remote writes. All controls operate on the local browser copy. Publishing a JSON file makes its contents accessible to visitors to a public site. Browser storage has a limited, browser-dependent quota and can be cleared; export regularly. If saving fails, the app retains the current content in memory and warns you to export before leaving. The project does not scrape external pages or bypass site restrictions. External sites open in a separate tab.

## Files
- `index.html`: entire app (HTML, CSS, JS).
- `library-data.json`: initial empty library and published data file.
- `README.md`: usage and hosting instructions.
