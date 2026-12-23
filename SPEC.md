# SPEC — Stompai Apps Website (TribeViewWeb)

_Derived from the codebase on 2026-12-23. Describes what exists, not aspirations._

## 1. Purpose

A static marketing site for the **Stompai** developer brand. It lists the
Stompai apps (TribeView, BellaLingua, Vitality Clock) with links to their
store pages, and hosts the shared Privacy Policy and Terms & Conditions that
the store listings reference.

- Production domain: `apps.veloplay.us` (`CNAME`).
- No backend, no JS, no build step, no dependencies.

## 2. Repository layout

| Path | Role |
|---|---|
| `index.html` | Landing page (nav, hero, app grid, principles, CTA, footer) |
| `privacy.html` | Privacy Policy (applies to all Stompai apps) |
| `terms.html` | Terms & Conditions (applies to all Stompai apps) |
| `styles.css` | Single stylesheet shared by all pages (~500 lines) |
| `images/` | App icons: `tribeview-icon.png`, `bellalingua-icon.png`, `vitalityclock-icon.png` |
| `CNAME` | Custom domain for GitHub Pages |
| `.gitlab-ci.yml` | GitLab Pages job: copies the 4 pages, CSS and `images/` into `public/` on `main` |
| `README.md` | Hosting notes (partly stale, see §8) |
| `_bmad/`, `_bmad-output/`, `.agents/`, `.claude/` | Tooling and planning artifacts, not part of the site |

## 3. Pages and content

### 3.1 `index.html`
- Title `Stompai | Apps`; meta description mentions Android and Garmin.
- **Topbar**: brand (`S` mark + "stompai"), links `#apps`, `privacy.html`, `terms.html`.
- **Hero**: eyebrow, H1 "Apps that respect your time & your data.", lede, buttons (Explore apps → `#apps`, Privacy policy).
- **Apps section** (`#apps`), three `article.app-card`s:
  | App | Tagline | Store link |
  |---|---|---|
  | TribeView | See what matters. Act without the noise. | Google Play developer page (`?id=Stompai`) |
  | BellaLingua | Language learning, beautifully simple. | Google Play developer page (same) |
  | Vitality Clock (Garmin watch face; round icon) | Your health stats, right on your wrist. | Garmin Connect IQ app page (`btn-garmin`) |
- **Principles section**: Privacy first, Respect your time, Always improving.
- **CTA**: "Find us on Google Play" → developer page.
- **Footer**: Privacy, Terms, `mailto:support@stompai.com`.
- External links use `target="_blank" rel="noreferrer"`.

### 3.2 `privacy.html` (effective March 27, 2026)
Sections: Overview, Information We Collect (Firebase Analytics, Firebase
Crashlytics), Data Storage, Third-Party Services, Children's Privacy, Changes,
Contact.

### 3.3 `terms.html` (effective March 27, 2026)
Sections: Agreement, Use of Apps, Intellectual Property, User Content,
Third-Party Services, Availability and Updates, Disclaimer of Warranties,
Limitation of Liability, Changes, Contact.

## 4. Design system (`styles.css`)

- Dark theme via CSS custom properties on `:root` (`--bg #0a0a0f`, `--accent #6c5ce7`,
  per-app accents `--tribeview #00b894`, `--bellalingua #fd79a8`, `--radius 16px`).
- Fonts: Inter and Space Grotesk via Google Fonts (`preconnect` + stylesheet link).
- Layout: sticky topbar, glow/noise background layers, card grids.
- Responsive breakpoints: `max-width: 960px` and `max-width: 640px`.
- Legal pages reuse the same CSS (`.legal-meta`, etc.).

## 5. Build and deploy

- No build. Files are served as-is.
- **GitHub Pages**: deploy from the repo root (`CNAME` is honored).
- **GitLab Pages**: `pages` job on `main` copies `index.html styles.css privacy.html terms.html images/` to `public/`.
  **Any new top-level page or asset directory must be added to the `cp` lines in `.gitlab-ci.yml`**, or it will 404 on GitLab.

## 6. Acceptance behaviors (current)

1. All internal links resolve (`#apps`, `privacy.html`, `terms.html`, `/`, images).
2. Every page loads `styles.css` and renders without JavaScript.
3. Each app card has an icon, name, tagline, description and one store button.
4. Contact email is `support@stompai.com` everywhere.
5. Layout works at ≤960px and ≤640px widths.

## 7. Constraints and risks (pre-mortem inputs)

`_bmad-output/business/pre_mortem.md` and `pricing.md` are empty templates; no
project-specific constraints are recorded yet. Risks observed from the code:

- **Privacy-claim drift**: the homepage says "we don't collect, store, or sell
  [data]" and "no tracking beyond basic analytics", while the policy discloses
  Firebase Analytics/Crashlytics. If an app adds SDKs (ads, auth), the home
  copy and policy must be updated together.
- **Legal dates are hard-coded** (March 27, 2026); update when text changes.
- **CI file list is manual** (see §5).
- **Google Fonts** is a third-party request on every page load, which is relevant
  to the privacy copy.
- **Shared store link**: TribeView and BellaLingua both point to the developer
  page, not their own listings.
- No `<link rel="icon">`, Open Graph/Twitter tags, `robots.txt`, or sitemap.

## 8. Known gaps / documentation drift

- `README.md` calls this the "Tribal View Website" for a single app and lists
  "Replace before publishing" placeholders (Google Play link, support email,
  privacy URL) that are already filled in. It should be refreshed.
- Domain `apps.veloplay.us` does not match the Stompai brand/email domain
  (`stompai.com`). Confirm that is intended.
- `.idea/` is tracked in git.

## 9. Out of scope (currently)

Analytics on the site itself, forms, CMS, i18n, per-app detail pages,
screenshots, and a cookie banner. None exist today.
