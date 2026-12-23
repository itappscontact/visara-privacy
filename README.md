# visara-privacy

> **24 December 2026:** only English and Turkish are maintained; `de`, `es`, `fr` and `pt-br` forward to English.
> The notes below about six languages and a cloud (Gemini) path are out of date.

Public Privacy Policy site for the **Visara** mobile app.
Operated by **IT Apps** · contact: [itapps.contact@gmail.com](mailto:itapps.contact@gmail.com).

Live URLs (after GitHub Pages is enabled, see below):

- Picker / auto-redirect: <https://itappscontact.github.io/visara-privacy/>
- English: <https://itappscontact.github.io/visara-privacy/en/>
- Türkçe: <https://itappscontact.github.io/visara-privacy/tr/>
- Deutsch: <https://itappscontact.github.io/visara-privacy/de/>
- Español: <https://itappscontact.github.io/visara-privacy/es/>
- Français: <https://itappscontact.github.io/visara-privacy/fr/>
- Português (Brasil): <https://itappscontact.github.io/visara-privacy/pt-br/>

The locale list mirrors the app's `composeResources/values-*` folders:
`en` (default), `tr`, `de`, `es`, `fr`, `pt-rBR`.
**English is the binding legal text** — see §13 of every translated page.

---

## Repo layout

```
privacy/
  index.html              # language picker + JS browser-locale auto-redirect
  .nojekyll               # bypass Jekyll on GitHub Pages
  _build.py               # builds all HTML pages from src/*.md
  src/
    privacy.en.md         # canonical English source
    privacy.tr.md         # Turkish
    privacy.de.md         # German
    privacy.es.md         # Spanish
    privacy.fr.md         # French
    privacy.pt-br.md      # Brazilian Portuguese
  en/index.html           # rendered HTML — DO NOT edit by hand
  tr/index.html
  de/index.html
  es/index.html
  fr/index.html
  pt-br/index.html
```

Edit `src/*.md`, then re-run `python3 _build.py` from this folder. The generated
HTML uses the Visara brand palette (`#0B0B10` obsidian, `#C9A87C` champagne,
Fraunces + Inter fonts) inlined as a single `<style>` block — no external CSS.

---

## How to push to the GitHub repo

This site lives in its own public repo:
<https://github.com/itappscontact/visara-privacy>

Inside the main Visara monorepo, this folder is the **whole site**. Push only
the contents of `privacy/` (not the path `privacy/`) into the repo root.

### One-time setup

```bash
# from the Visara repo root
cd privacy

# initialise a fresh repo whose root is this folder
git init
git checkout -b main
git remote add origin https://github.com/itappscontact/visara-privacy.git

# stage everything in this folder (sources + built HTML + .nojekyll)
git add .
git commit -m "Initial Privacy Policy site (EN/TR/DE/ES/FR/PT-BR)"

# push as the new repo's main branch
git push -u origin main
```

### Subsequent updates

```bash
# from the Visara repo root
cd privacy
python3 _build.py        # rebuild HTML from sources

git add .
git commit -m "Update Privacy Policy"
git push origin main
```

### Enable GitHub Pages

After the first push:

1. Go to <https://github.com/itappscontact/visara-privacy/settings/pages>.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select branch **`main`** and folder **`/ (root)`**, then **Save**.
4. Wait ~30 seconds; the site will appear at
   <https://itappscontact.github.io/visara-privacy/>.

The repo includes a `.nojekyll` file so GitHub Pages serves files literally
without running them through the default Jekyll theme (which would mangle the
brand styling and ignore folders starting with `_`).

---

## In-app integration

The Visara app links to this site from two places:

- `composeApp/src/commonMain/kotlin/com/itapps/visara/feature/settings/SettingsScreen.kt`
  → Privacy controls + Legal section
- `composeApp/src/commonMain/kotlin/com/itapps/visara/feature/paywall/PaywallScreen.kt`
  → iOS auto-renew legal footer

Both call `LegalUrls.privacy()` from `commonMain/kotlin/com/itapps/visara/i18n/LegalUrls.kt`,
which appends the active locale (e.g. `…/visara-privacy/tr/`).
Locales the app picker doesn't expose (DE/ES/FR/PT-BR for users whose
**device** language is set to one of those) still get the right page because
`index.html` runs a tiny JS snippet that reads `navigator.languages` and
redirects on entry.

---

## Updating the policy

1. Edit the canonical English copy in `src/privacy.en.md`.
2. Mirror the change across the other five files.
3. Bump the **Effective date** and **Last updated** lines at the top of every
   file (currently `29 April 2026`).
4. Run `python3 _build.py`.
5. Commit and push. GitHub Pages serves the new HTML within ~30 s.

If the change is **material** (new processor, new data category, retention
change, etc.), surface an in-app notice on next app launch. The Privacy Policy
itself describes this commitment in §12.

---

## Compliance notes (so the next reviewer doesn't re-derive them)

- **GDPR Art. 9 / KVKK Art. 6** — biometric data is special-category, processed
  under explicit consent. We collect that consent in-app before the first scan.
- **CCPA / CPRA** — we do not sell or "share" personal data; GPC honoured.
- **LGPD (Brazil)** — covered in the PT-BR translation (§7) with the right to
  request anonymisation/blocking added to the data-subject-rights list.
- **App Store November 2025 AI disclosure** — explicit consent before any
  selfie is sent to Gemini. The cloud path defaults to `USE_GEMINI=false`, so
  the disclosure surface is dormant until the toggle flips.
- **Apple Privacy Manifest** — see `docs/DATA_SAFETY.md` in the main repo for
  the full `PrivacyInfo.xcprivacy` template.

If processors change (Sentry, analytics, new AI provider, etc.), update **§5**
of every translation and the corresponding `Data Safety` form on Apple/Google.

---

## Local preview

```bash
cd privacy
python3 -m http.server 8080
# open http://localhost:8080/
```

The picker auto-redirects to your system language. Append `?stay=1` to stay
on the picker (e.g. `http://localhost:8080/?stay=1`).
