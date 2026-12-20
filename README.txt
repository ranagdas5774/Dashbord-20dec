NORTHSTAR BUSINESS DASHBOARD — VERCEL DEPLOYMENT

1. Extract this ZIP.
2. In Vercel, select Add New → Project.
3. Import the extracted folder (or push it to Git and import the repository).
4. Set Framework Preset to Other. No build command is required; this is a static HTML site.
5. Deploy.

Notes:
- Chart.js loads from jsDelivr CDN, so charts need an internet connection.
- Records are stored in each visitor's browser localStorage; they are not shared across devices/users.
- Shared multi-user storage requires a backend/database.
