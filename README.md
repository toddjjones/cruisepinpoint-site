# CruisePinpoint website (privacy policy and terms)

Published at **https://cruisepinpoint.com**. `mycruisepin.com` forwards to it.

Three plain pages, no build step: `index.html`, `privacy.html`,
`terms.html`, plus `style.css` and `CNAME` (tells GitHub Pages the
domain name). Open any of them in a browser to preview.

**Have a lawyer review both documents before launch.** They are a
plain-language starting point written to match how the app works today.

## Before publishing: fill in the blanks

Search the files for `[` and replace:

| Placeholder | Example |
|---|---|
| `[DEVELOPER NAME]` | Your name, or your company if you make one (must match your App Store seller name) |
| `[CONTACT EMAIL]` | A support address, e.g. a free Gmail just for the app |
| `[STATE AND COUNTRY]` | e.g. the State of Texas, United States |

Keep the policy true: if the app starts sending anything off the phone
(weather, an online map, analytics, a login), update `privacy.html` and the
App Store privacy label first. Release builds must include the offline map
file, because without it the app falls back to an online demo map, which
the policy doesn't cover.

## Hosting on cruisepinpoint.com (GitHub Pages, free)

GitHub Pages is free only for **public** repositories (the app repo is
private), so the pages live in a small separate public repo that holds
only these files, never the app code.

1. On github.com, click **+ > New repository**. Name it
   `cruisepinpoint-site`, choose **Public**, and click **Create repository**.
2. Click **uploading an existing file**, drag in the five files from this
   `site` folder (including `CNAME`), and click **Commit changes**.
3. Go to **Settings > Pages**. Under **Branch**, pick `main` and `/ (root)`,
   then **Save**. **Custom domain** should already show `cruisepinpoint.com`.
4. At your domain registrar, open the DNS settings for `cruisepinpoint.com`,
   delete any existing **A** records for `@` (often a "parked" page), and add:

   | Type | Name | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | toddjjones.github.io |

5. Wait (usually under an hour, up to a day). Back in **Settings > Pages**,
   when the DNS check is green, tick **Enforce HTTPS**.
6. Recommended: verify the domain under your GitHub profile **Settings >
   Pages > Add a domain**, so nobody else can point it at their site.
7. Paste `https://cruisepinpoint.com/privacy.html` into App Store Connect
   (App Privacy > Privacy Policy URL) and put
   `https://cruisepinpoint.com/terms.html` in the app description.

The app already links to these addresses (`AppLinks.website` in
`App/Sources/App/AppLinks.swift`).

### Forward mycruisepin.com

At the registrar, use its **Forwarding** / **URL redirect** feature for
`mycruisepin.com` (and `www`): destination `https://cruisepinpoint.com`,
type **Permanent (301)**, no masking/framing.

## App Store Connect privacy label

Answer **"No, we do not collect data from this app"**. Data that stays on
the device, Apple's opt-in crash reports, and your own iCloud data are not
"collected" under Apple's definitions. Revisit this if anything above changes.
