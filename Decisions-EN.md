# Decisions

For each decision: what was chosen, why, and what it costs.

## 1. A Google Sheet as the database

**Decision:** All data lives in a Google Sheet in your own account.
**Why:** It is free, and the data stays easy to read and use even without the app. Privacy: the data is directly with me and nowhere else.
**Cost:** A sheet is slower than a real database. So the app saves in the background and shows changes at once (decision 5).

## 2. Apps Script as the backend

**Decision:** A Google Apps Script on the sheet receives all calls.
**Why:** It runs for free in the same account as the sheet, needs no server and uses Gmail and Drive without another login. Privacy: here too the data stays with me.
**Cost:** A new script version has to be deployed by hand. That is why every changelog entry says whether this is needed.

## 3. A single HTML file, no build

**Decision:** The whole app is one file in vanilla JavaScript.
**Why:** Chosen on purpose for simplicity and kept because it works. No build step means that what is in the repo runs. Changes are live on GitHub Pages right away, and little can break.
**Cost:** The file is long. That is why tests check the functions one by one.

## 4. A shortcut instead of a browser extension

**Decision:** Postings are saved with an iOS shortcut.
**Why:** I search mostly on my phone. The shortcut starts from the Safari share menu and needs neither an app of its own nor an extension.
**Consequence:** LinkedIn postings open in Safari again instead of the LinkedIn app (version 1.6.51), because the shortcut only works in Safari.

## 5. Save instantly, network second

**Decision:** Changes appear at once and are saved in the background. Without a network they wait on the device.
**Why:** Waiting after a tap breaks the flow, and the network is often poor on the go. If Google rejects a change, it is rolled back and you get a message.

## 6. Fast start from device storage

**Decision:** If the network does not answer within 0.7 seconds, the app starts from the device. A newer version loads in the background.
**Why:** I often open the app just for a moment, and the start used to wait up to four seconds. Waiting long for an app looks unprofessional. The app also starts if GitHub Pages is down.

## 7. Show the posting in sections, keep the original

**Decision:** Only the display sorts the posting. The saved text stays unchanged.
**Why:** The sections should make it easier to compare different postings. Some postings name their sections differently, and then the structure is off. That is why the original is always one tap away. In my estimate the app reads about 98 % of postings correctly; it is not perfect yet. Every line ends up in exactly one section, so no text is lost.

## 8. Show contact and salary only if written verbatim

**Decision:** The app looks for both with fixed patterns in the posting text and your notes. It invents nothing and does not fetch LinkedIn profiles.
**Why:** My principle is: rather nothing than something wrong. A wrong name would be worse than no name. LinkedIn requires a login for profiles, so there is either the link from the text or a LinkedIn search with name and company.
**Salary:** Only "salary" and the numbers are shown, without the surrounding sentence, so it is readable at a glance.

## 9. An ATS score with fixed rules

**Decision:** The percentage comes from a list of requirements and your profile, with a fixed calculation. See [ATS scoring](ATS-scoring-EN).
**Why:** Scores like this are widely used in HR. I want to see at a glance how well a job fits before reading details. I also wanted to compare an online language model with a local one: if such an app went to market, could it score locally without depending on a paid model or using many tokens? With fixed rules, the same input gives the same value.

## 10. One version counter for app and script

**Decision:** App and script share one version number. Only the part that changes gets the new one.
**Why:** It keeps changes in view and lets me trace later how the system grew step by step. I want to learn from that what I should have defined earlier (see [Lessons learned](Lessons-learned-EN)). The changelog also says for every version whether the script needs redeploying.

## 11. A public repository without private data

**Decision:** The repo contains no keys, no sheet or Drive IDs and no companies I applied to. Demo and examples use made-up companies.
**Why:** Others should see what I work on and how I approach things. I never wanted to share personal data, such as which jobs interest me. Anyone who uses the app should know their data is protected too: neither I nor anyone else has access. The key serves privacy as well. Private values live in a file that only exists on my own computer. Version 1.6.36 also removed company names from the changelog.

## 12. AI helps, a human applies

**Decision:** The assistant helps with scoring and CVs. Every application is sent by hand.
**Why:** Not every CV building block matters for every job, so AI helps choose. It does not replace the human: every CV is checked individually so no mistakes slip through. Nothing false, no untruths. Content only comes from confirmed building blocks, and accounts, passwords and sending stay with the human. Claude (Anthropic) helped build the app as an assistant. Concept, requirements and testing on real applications are mine.
