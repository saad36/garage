Garage v39.0 — chart update

Files included:
- index.html
- app.js

What changed:
- Added a monthly kilometres chart comparing the Audi and VISTIQ.
- Added an average daily kilometres chart comparing the Audi and VISTIQ.
- Improved monthly odometer allocation by spreading each reading interval across the calendar months it spans.

Install:
1. Back up your current repository files.
2. Replace index.html and app.js at the repository root with these files.
3. Keep the filenames exactly as shown.
4. Commit/push the two files, then refresh the app.

Your local Garage records are stored in browser localStorage. These code updates do not intentionally alter or delete those records.

Note:
Your supplied v38.9 README specifies replacing index.html and app.js only. No sw.js was supplied, and the supplied index.html does not register a service worker, so this package does not invent or include a third service-worker file.
