# Social Metrics Dashboard

A shareable, dependency-free dashboard for tracking current post metrics across IG-GJW, IG-One Pivot, Facebook, TikTok, YouTube, Threads, LinkedIn, and X. It includes a daily view, all-post history, manual editing, CSV import/export, and an optional read-only Google Sheets CSV connection.

## Run it

Open `index.html` in a browser, or publish the repository with GitHub Pages to share it as a website. In GitHub, go to **Settings → Pages**, choose the `main` branch and `/ (root)` folder, then save. The site URL will appear in the Pages settings. Anyone with the URL can use the dashboard.

## Update the metrics

- Use **Add post** or **Edit** to maintain records manually. The dashboard saves changes in the current browser using local storage.
- Use **Export CSV** for a backup, or **Import CSV** to replace the current records with a fresh export.
- To connect a sheet, publish it as CSV (or use a sheet link accessible to the viewer) and paste its URL into the Google Sheets field. The first row must be column headers. The sheet replaces the displayed records when connected; it is read-only from the dashboard.
- A useful sheet header row is: `platform,format,published,title,url,views,likes,comments,shares,updated`.
- Suggested formats: Carousel for IG-GJW/IG-GHJW and Facebook; IG-One Pivot can be Carousel or Standalone post; Video for TikTok, YouTube, Threads, LinkedIn, and X. Select the actual format per post when recording it.

> This starter stores manual records in each browser, not in a shared database. For multiple editors to see the same saved changes, use the Google Sheet as the source of truth and refresh/connect from each browser. Sheet access and CSV publishing settings determine who can read it. Do not put private credentials or API keys in this static site.

## Claude

Use **Share with Claude** to copy a prompt plus the dashboard’s current post data, then paste it into Claude. Alternatively export the CSV and upload it in Claude. This avoids embedding a Claude API key in a public website. It is a handoff, not a live Claude integration.

## Metric notes

The daily cards sum metrics for posts published on the selected date. Engagement is defined here as likes + comments + shares; engagement rate is engagements divided by views. These are consistent dashboard calculations, not necessarily each platform’s native engagement-rate definition. Views may be unavailable for standalone posts or some platform/API/account combinations; enter the metric available to you.

This dashboard does not fetch social platform metrics automatically. Automated syncing requires authorized platform API access (and may require reviews, account eligibility, or paid access); use a secure backend or a trusted connector rather than exposing tokens in browser code.
