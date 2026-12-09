# Cruise Tracker website (privacy policy and terms)

Three plain pages, no build step: `index.html`, `privacy.html`,
`terms.html`, plus `style.css`. Open any of them in a browser to preview.

**Have a lawyer review both documents before launch.** They are a
plain-language starting point written to match how the app works today.

## Before publishing: fill in the blanks

Search the files for `[` and replace:

| Placeholder | Example |
|---|---|
| `[DEVELOPER NAME]` | Your name, or your company if you make one (must match your App Store seller name) |
| `[CONTACT EMAIL]` | A support address, e.g. a free Gmail just for the app |
| `[STATE AND COUNTRY]` | e.g. the State of Texas, United States |
| `[GEBCO YEAR]` | The year of the GEBCO grid you downloaded, e.g. 2025 |

Keep the policy true: if the app starts sending anything off the phone
(weather, an online map, analytics, a login), update `privacy.html` and the
App Store privacy label first. Release builds must include the offline map
file, because without it the app falls back to an online demo map, which
the policy doesn't cover.

## Hosting: no domain needed

Apple only needs a public web address. Free GitHub Pages gives you one like
`https://toddjjones.github.io/cruise-tracker-legal/privacy.html`.

GitHub Pages is free only for **public** repositories (the app repo is
private, and Pages on a private repo needs a paid GitHub plan). So the
simplest free setup is a small separate public repo that holds only these
pages, never the app code:

1. On github.com, click **+ > New repository**. Name it
   `cruise-tracker-legal`, choose **Public**, and click **Create repository**.
2. Click **uploading an existing file**, drag in the four files from this
   `site` folder, and click **Commit changes**.
3. Go to **Settings > Pages**. Under **Branch**, pick `main` and `/ (root)`,
   then **Save**. After a minute or two the page shows your address.
4. Paste the privacy address into App Store Connect (App Privacy > Privacy
   Policy URL) and put the terms address in the app description.

Later, if you buy a domain, point it at the same repo (Settings > Pages >
Custom domain) and change one line in the app:
`AppLinks.website` in `App/Sources/App/AppLinks.swift`.

## App Store Connect privacy label

Answer **"No, we do not collect data from this app"**. Data that stays on
the device, Apple's opt-in crash reports, and your own iCloud data are not
"collected" under Apple's definitions. Revisit this if anything above changes.
