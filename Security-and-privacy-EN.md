# Security and privacy

## Where the data lives

Only in your Google account: in the sheet, optionally in Gmail and Drive. Careerway has no server of its own.

## Access

1. The Apps Script is publicly reachable, but without the key it reads and changes nothing.
2. The key is random and 24 characters long. It is stored in the script, not in the repository.
3. After setup the key is removed from the browser address bar so it does not end up in screenshots, history or the share menu.
4. You can create a new key from the sheet menu at any time.

## Protection against mistakes and abuse

1. Text from web pages and mails that starts with "=" or "+" is not run as a formula.
2. Links are only opened if they start with http or https.
3. The CV search in Drive only finds files that are registered as the CV file of a job.
4. Writes happen under a lock so two simultaneous changes do not overwrite each other.

## Public repository

The repository contains no keys, no sheet or Drive IDs, no script links and no companies from real applications. The demo uses made-up data.

## Mail and third parties

The Gmail check is optional. The script only reads in order to suggest a status. If you use Apple Intelligence in the shortcut, the posting text goes to Apple's Private Cloud Compute, and to no other third party.
