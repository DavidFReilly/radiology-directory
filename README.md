# Radiology directory

A searchable phone directory for the UCLA Department of Radiology, built from the 2024–25 pocket card.

Live site: https://davidfreilly.github.io/radiology-directory/

## How it works
- `index.html` is the whole app. It loads the directory from the "web feed" tab of the Google Sheet, published to the web as CSV (`SHEET_CSV_URL` near the top of the script).
- "web feed" is a FILTER formula over the "directory" tab that keeps only rows with `visibility = public` and only the columns the app uses. Never publish the "directory" tab itself: it holds restricted rows and review notes.
- If the feed can't be reached, the page shows the snapshot built into the file.
- Edit the sheet to update the site. Google refreshes the published CSV within a few minutes.
