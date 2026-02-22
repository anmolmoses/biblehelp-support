# BibleHelp Support Page

Support page for the BibleHelp iOS app. Hosted on GitHub Pages.

## Setup: Google Sheets Integration

### Step 1: Create a Google Sheet

1. Go to [Google Sheets](https://sheets.google.com) and create a new spreadsheet
2. Name it "BibleHelp Support"
3. In Row 1, add these headers: `Timestamp | Name | Email | Category | Message`

### Step 2: Add the Apps Script

1. In your Google Sheet, go to **Extensions > Apps Script**
2. Delete any existing code and paste this:

```javascript
function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = JSON.parse(e.postData.contents);

  sheet.appendRow([
    data.timestamp || new Date().toISOString(),
    data.name || '',
    data.email || '',
    data.category || '',
    data.message || ''
  ]);

  return ContentService
    .createTextOutput(JSON.stringify({ status: 'success' }))
    .setMimeType(ContentService.MimeType.JSON);
}
```

3. Click **Save** (Ctrl+S)

### Step 3: Deploy the Apps Script

1. Click **Deploy > New deployment**
2. Click the gear icon next to "Select type" and choose **Web app**
3. Set:
   - Description: "BibleHelp Support Form"
   - Execute as: **Me**
   - Who has access: **Anyone**
4. Click **Deploy**
5. Authorize the app when prompted
6. Copy the **Web app URL**

### Step 4: Update the Support Page

1. Open `index.html`
2. Find `REPLACE_WITH_YOUR_APPS_SCRIPT_URL` and replace it with the URL from Step 3
3. Find `REPLACE_WITH_YOUR_EMAIL` and replace it with your email address
4. Commit and push

### Step 5: Enable GitHub Pages

1. Push this repo to GitHub
2. Go to repo **Settings > Pages**
3. Set Source to **Deploy from a branch**
4. Select **main** branch, **/ (root)** folder
5. Click Save
6. Your site will be live at `https://yourusername.github.io/biblehelp-support/`

Use that URL as your **Support URL** in App Store Connect.
