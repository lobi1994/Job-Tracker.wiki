# Architecture

```
iOS Shortcut ----+
                 |  HTTPS POST with key
Web app ---------+----------------------->  Google Apps Script  -->  Google Sheet
(GitHub Pages,                              (web app)               tabs: Bewerbungen,
 one static page,                                |                        Anzeigen,
 service worker)                                 +-- Gmail (optional)     Profil,
                                                 +-- Drive (optional)     Profiltext,
                                                                          Lernplan
```

## The parts

1. **Web app** (`index.html`): a single file with HTML, CSS and vanilla JavaScript. No build, no framework. German with a translation layer into English.
2. **Service worker** (`sw.js`): starts the app from device storage. The cache name goes up with every app change so devices load the new version.
3. **Apps Script** (`google/Code.gs`, `google/Mail.gs`): the backend on your own sheet. It accepts POST calls, checks the key, reads and writes the sheet.
4. **Google Sheet**: the database. Columns are found by their names, so order does not matter.
5. **Shortcut** (`kurzbefehle/`): saves a posting from Safari or LinkedIn.
6. **Gmail and Drive**: optional. Gmail provides status suggestions, Drive holds tailored CVs.

## The tabs

| Tab | Content |
|---|---|
| Bewerbungen (applications) | One row per job: company, role, location, status, dates, salary, link, notes, ID |
| Anzeigen (postings) | Full text of the posting for each ID |
| Profil (profile) | Your skills with type (hard or soft skill) and hint |
| Profiltext (CV text) | Building blocks of your CV, basis for the ATS score |
| Lernplan (learning plan) | Learning paths for skill gaps |

## What happens when you save a posting

1. Open the posting in Safari and run the shortcut "Job speichern".
2. The shortcut sends link and text with the key to the Apps Script.
3. The script checks the key, looks for duplicates, creates the row and stores the text in the postings tab.
4. The app shows the posting in sections, extracts skills and looks for contact person and salary.

## Tests

`npm test` loads the app in jsdom and checks the functions. The tests also run in GitHub Actions.
