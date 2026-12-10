# Set up the dashboard with Google Sheets

The dashboard already has a Google Sheets connection field. This guide and the CSV template make it easier to create and organize the sheet. I can't create files inside your Google Drive from this repository, so download the template below and upload it to Drive.

## 1. Create your sheet

1. Download [`social-media-posts-template.csv`](../templates/social-media-posts-template.csv) from this repository.
2. In Google Drive, choose **New → File upload** and upload the CSV.
3. Open the uploaded file with Google Sheets. Rename the spreadsheet something clear, such as **Social Media Post Tracker**.
4. Keep one tab named **Posts** and put the column headers in row 1. The template includes the exact headers the dashboard expects:

   `platform, format, published, title, url, views, likes, comments, shares, updated`

5. Add one post per row. Use dates as `YYYY-MM-DD`; use numbers (or `0`) for metrics. Platform values supported by the dashboard are `IG-GJW`, `IG-One Pivot`, `Facebook`, `TikTok`, `YouTube`, `Threads`, `LinkedIn`, and `X`.

Example row:

```csv
IG-GJW,Carousel,2026-12-10,December campaign,https://example.com/post,1200,85,9,4,2026-12-10
```

Keep all posts together on the **Posts** tab. Avoid merged cells, blank header names, and totals/formula rows in the data range. You can use additional tabs for notes or planning; the dashboard reads the selected tab only.

## 2. Make the sheet readable to the dashboard

The current dashboard loads the sheet as CSV in the browser; it does not sign in to Google. The spreadsheet must be publicly readable in a way that permits CSV export. For **Publish to web**, publish only the **Posts** tab as CSV, then use its published CSV URL. Alternatively, use the spreadsheet's share link if the file is accessible to anyone with the link as a viewer and CSV export is allowed.

**Privacy:** anyone who can access that published CSV or link may be able to read the post data. Do not put passwords, private notes, customer details, or other sensitive information in a sheet published this way. If the sheet cannot be public, this static dashboard needs a properly authenticated integration (for example, Google OAuth or a backend); a share URL alone does not provide sign-in.

## 3. Connect it

1. Open the dashboard website or `index.html`.
2. Paste the published CSV URL or accessible Google Sheets link into the **Google Sheets** field.
3. Choose **Connect**. The sheet rows replace the dashboard's current rows in that browser.
4. Reconnect after editing the sheet to load the latest data. Manual edits in the dashboard are stored locally in that browser and are not written back to Google Sheets.

If loading fails, check that the first row contains the exact headers, the sheet has at least one post row, the URL is correct, and the published/access permissions allow CSV access. The dashboard's Google Sheets field remembers the URL in that browser only.
