# Setup, versions and outlook

## Set up your own copy

About 15 minutes; you need a Google account. The detailed guide is in [ANLEITUNG.md](https://github.com/lobi1994/Job-Tracker/blob/main/ANLEITUNG.md) (German). In short:

1. Create a new Google Sheet.
2. Open Extensions, then Apps Script, and paste in `google/Code.gs`. Set the time zone to Berlin.
3. Reload the sheet, choose "Careerway" then "Einrichten" in the menu, and accept the permissions.
4. Deploy as a web app, run as "Me", access "Anyone". Without your key nobody can read anything.
5. Open the setup link via "App-Link anzeigen" and add the page to your home screen.
6. Set up the shortcut "Job speichern".

## Versions

App and script share one version number (major.feature.fix). Every [CHANGELOG](https://github.com/lobi1994/Job-Tracker/blob/main/CHANGELOG.md) entry says whether the script has to be redeployed.

| Version | Content |
|---|---|
| 1.0 | First list with status, sheet as storage |
| 1.6.36 | Security: key out of the address bar, formula protection |
| 1.6.37 | Instant saving, even offline |
| 1.6.38 | Fast start from device storage |
| 1.6.41 | Follow-up, dates, statistics, interview preparation |
| 1.6.42 | Duplicate warning |
| 1.6.44 | Edit skill gaps |
| 1.6.47 | ATS score with Apple Intelligence |
| 1.6.50 | Mail hint right on opening |
| 1.6.52 to 1.6.54 | Contact person and salary at the top of the posting |
| 1.6.55 | Demo shows contact person and salary |

## Development

```
npm install
npm test
```

All tests must pass before every release. For interface changes the demo is also checked at 320 and 390 pixel width, in German and English.

## Outlook

1. Follow-up reminders as notifications
2. More statistics and a CSV export
3. Two-column layout on desktop
