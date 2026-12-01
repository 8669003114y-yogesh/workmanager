# My Work Manager (PWA)

Offline-first app: mail accounts, projects, files, notes (image + voice + version history), tasks (checklists, tags, Kanban board, bulk actions, saved filters), calendar, invoices (part-payments, discount, repeat, Marathi digits), expenses with GST + receipt photos, client pages, weekly review, income-vs-expense chart, project templates, password manager, fingerprint unlock, voice quick-add, statistics, ZIP maker, document scanner, export to PDF/Word/Excel/PowerPoint.
Data stays in your browser (IndexedDB). Nothing is uploaded.

## Publish (GitHub Pages)
1. New public repo -> upload ALL files in this folder (index.html, manifest.json, sw.js, icon-192.png, icon-512.png).
2. Settings -> Pages -> Branch main, folder / (root) -> Save.
3. Open https://<user>.github.io/<repo>/ in Chrome on Android -> menu (3 dots) -> Install app / Add to Home screen.

## Real APK (optional)
Paste your Pages URL into https://www.pwabuilder.com -> Package for Android.


## New in v6
- Share into the app from other apps (Android: Share -> My Work Manager) - needs the installed PWA.
- Long-press the app icon for shortcuts: New task, New note, Voice task, New expense, Scan.
- Fingerprint unlock needs https (GitHub Pages) and a phone with fingerprint/face lock.

## Pro tools (v8)
Profitability, cash-flow forecast, GST summary, automation rules, Gantt timeline, focus timer, document generator (agreement, quotation, reminder letter, certificate, NDA), signature, command palette (Ctrl+K), OCR on photos (receipt -> expense, visiting card -> client, searchable text). OCR needs internet the first time (it downloads the OCR engine).
