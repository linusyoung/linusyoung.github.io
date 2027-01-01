# Swimming Beaver Apps

Public static site hosted on GitHub Pages at **`https://apps.swimmingbeaver.club/`** (`linusyoung.github.io`) for Swimming Beaver applications, including app home pages and OAuth-compliant privacy policies.

## Paths

- `/` — Swimming Beaver Apps directory hub
- `/trip-logger/` — Trip Logger home page
- `/tirp-logger/` — Redirect to `/trip-logger/` (covers previous typo URL)
- `/privacy/` — Trip Logger Privacy Policy
- `/fivehundreds/` — 500 Score Keeping home page
- `/fivehundreds/privacy/` — 500 Score Keeping Privacy Policy

## Custom Domain Setup (Cloudflare DNS)

1. In Cloudflare DNS for `swimmingbeaver.club`, add:
   - **Type:** `CNAME`
   - **Name:** `apps`
   - **Target:** `linusyoung.github.io`
   - **Proxy status:** **DNS only** (grey cloud) while GitHub Pages verifies the domain and provisions the HTTPS certificate.
2. Once verified, enable **Enforce HTTPS** in GitHub → **Settings → Pages**.

## Adding More Apps

Add a new app card to the `.grid` inside `index.html`, then create a dedicated subfolder (for example, `my-app/index.html`) and its privacy policy page if required.
