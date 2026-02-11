
# IPCS Placement Portal

Lightweight serverless placement portal — static frontend reads rows from a Google Sheet Web App (JSON) and shows live placement & internship opportunities.

Files

- `index.html` — frontend. Update `apiURL` with your Apps Script Web App URL and optionally `submitFormURL` with a Google Form link.

Google Sheet (exact columns)

- Required columns (first row / headers): `ID`, `Company`, `Role`, `Location`, `Salary`, `ApplyLink`, `LastDate`, `PostedDate`, `Type`
- Date formats: `LastDate` and `PostedDate` must be `YYYY-MM-DD`.
- `Type` values: use `Placement` or `Internship` for filtering.

Sample CSV row

1,TCS,Data Analyst,Bangalore,4.5 LPA,https://example.com/apply,2026-02-20,2026-02-10,Placement

Apps Script — create public JSON endpoint

1. Open the Google Sheet. Extensions → Apps Script.
2. Delete existing code and paste this function:

```javascript
function doGet() {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  const data = sheet.getDataRange().getValues();
  const headers = data.shift();
  const output = data.map(row => {
    const obj = {};
    headers.forEach((h, i) => obj[h] = row[i]);
    return obj;
  });
  return ContentService.createTextOutput(JSON.stringify(output))
    .setMimeType(ContentService.MimeType.JSON);
}
```

3. Deploy → New deployment → select **Web app**.
4. Execute as: **Me**. Who has access: **Anyone**.
5. Deploy and copy the **Web App URL**. Paste it into `index.html` as the value of `apiURL`.

Notes: If your sheet has multiple sheets, make sure the active sheet is the one with the data or modify the script to open by name.

Optional: Student submissions via Google Form

- Create a Google Form for job submissions and set it to write responses into the same sheet (or another sheet). Put the form URL into `index.html` as `submitFormURL`.

Test locally

- You can preview `index.html` by opening it in a browser. For a local HTTP server (recommended), run from the folder containing `index.html`:

```powershell
# Windows PowerShell
python -m http.server 8000

# then open http://localhost:8000 in a browser
```

Deployment to GitHub Pages (free)

1. Create a new GitHub repository (e.g. `placement-portal`).
2. Commit and push the project files (`index.html`, `README.md`) to the `main` branch.
3. In GitHub: Settings → Pages → Source → select branch `main` and folder `/ (root)` → Save.
4. GitHub will give you a URL like `https://<yourusername>.github.io/<repo>/`.

Quick Git commands

```bash
git init
git add index.html README.md
git commit -m "IPCS placement portal"
git branch -M main
git remote add origin https://github.com/<yourusername>/<repo>.git
git push -u origin main
```

Troubleshooting

- If `index.html` shows "Failed to load opportunities", verify the `apiURL` is the Apps Script Web App URL and it's deployed with access set to **Anyone**.
- If dates don't parse, ensure `LastDate` and `PostedDate` are `YYYY-MM-DD` strings (no time zone).
- If sheet headers have extra spaces, trim header names or update the Apps Script to normalize them.

Next steps I can help with (pick any):

- Create a sample Google Sheet with the exact headers and a sample row.
- Create the Google Form and wire it to the sheet.
- Push this repo to GitHub Pages for you (you'll provide the GitHub repo or token).

