# Swimming Beaver — Public App Pages

Public static site hosted on GitHub Pages for Swimming Beaver applications, including home pages and OAuth-compliant privacy policies.

## Paths

- `/` — Trip Logger home page
- `/trip-logger/` — Trip Logger home page
- `/tirp-logger/` — Redirect to `/trip-logger/` (covers previous typo URL)
- `/privacy/` — Trip Logger Privacy Policy

## Custom Domain Setup

To serve this site on a subdomain (recommended if `swimmingbeaver.club` already hosts another service):

1. Add a `CNAME` DNS record at your registrar/DNS provider:
   - Host/Name: `trip-logger`
   - Target: `linusyoung.github.io`
2. Add a `CNAME` file containing `trip-logger.swimmingbeaver.club` to this repository (or configure it in **Settings → Pages → Custom domain**).

To serve on the root domain `swimmingbeaver.club` instead:

1. Point the apex `A` records to GitHub Pages IPs (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`).
2. Add a `CNAME` file containing `swimmingbeaver.club` to this repository (or set it in **Settings → Pages → Custom domain**).
