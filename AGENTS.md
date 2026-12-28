# JUOKSUT project guidance

The JUOKSUT Run Club site and shop (Helsinki): Nuxt 4 with SSR on Cloudflare Pages, D1 for products and stock,
R2 behind `cdn.juoksut.run` for product and marketing media, Stripe Checkout for payments. **This repository is public.**

- **Stripe is the only record** of payments, orders and customer details. Customer or payment data goes into D1 only with
  the owner's explicit approval.
- **Free event signups belong to Lightspeed HQ**, reached through the `HQ` service binding (`docs/event-signups.md`).
- **Deliberately hand-rolled.** Prefer a small change that fits what is there; ask before swapping in a library or framework.

Checkout, tables and stock rules: `docs/architecture.md`. Look: `DESIGN.md`. Accepted risks:
`docs/security-review.md`. Ahead: `docs/roadmap.md`. Setup: `README.md`.

## Run and check

Node 24 (`.nvmrc`), Yarn 4 through Corepack. A newer default `node` has no Corepack: put `/opt/homebrew/opt/node@24/bin` first
on `PATH`.

```bash
corepack yarn install
corepack yarn dev                  # http://localhost:3000
corepack yarn dev:fresh            # the same, after resetting the local D1; needs d1/seed.sql
corepack yarn lint                 # zero errors; lint:fix fixes most
corepack yarn test                 # one file: corepack yarn vitest run tests/<name>.test.js
corepack yarn build                # what CI and Cloudflare build
```

`d1/seed.sql` is ignored by git, so a new worktree has none and `dev:fresh` fails there: use `dev`. It is made for
development and says nothing about production; keep it out of git.

Lint, tests and build must pass before a commit to `main`. A page or UI change is also seen running: the
`verify-juoksut` skill. `no-undef` warnings on Nuxt auto-imports (`useFetch`, `$fetch`, `createError`) are false positives.

Local secrets are in `.dev.vars` (keys in `.dev.vars.example`), production's in the Cloudflare Pages dashboard. Bindings and
public variables come from `wrangler.toml`, not the dashboard.

## Production needs the owner's go

These have real commercial consequences. Do one only when the owner has explicitly asked for that action on that target, with
the exact values confirmed: a write to the production D1, to R2 or to Stripe, any use of a live Stripe key, and a
change to the Pages project. The wrappers below pass any command through without asking, so this rule is the gate.

- **Remote D1:** `bash scripts/wrangler-remote.sh d1 execute juoksut-products --remote --file migrations/<name>.sql`, or
  `--command "…"` for a read (the wrapper loads the token from the Keychain). A schema or data change is a small, reviewable
  file in `migrations/`, tried on the local database first. A schema change is applied before the code that needs
  it is deployed. There is no admin endpoint: products and stock are edited this way.
- **Never run `d1/schema.sql` with `--remote`:** it starts by dropping the product, stock and reservation tables.
- **Stripe:** `bash scripts/stripe-management.sh …` uses the test key. `STRIPE_KEYCHAIN_SERVICE=juoksut-stripe-management-live`
  is only for a live read the owner explicitly approved.
- Never print, paste, commit or log a key, a token, a webhook secret, a value from `.dev.vars`, Keychain output or a customer
  export.

## Branches and environments

A small change that passes the checks is committed straight to `main`, without a branch or PR; a push to `main` deploys
production. A change that needs a look on the deployed site first goes on a branch: Cloudflare builds a preview at
`<branch>.juoksut.pages.dev`, behind Access.

|      | Production (`main`) | Every other branch      |
| ---- | ------------------- | ----------------------- |
| D1   | `juoksut-products`  | `test-juoksut-products` |
| `HQ` | `lightspeed-hq`     | `lightspeed-hq-preview` |

The test database is migrated by hand, also with `--remote`. It needs production's structure: apply the structural
migrations, not the product-data ones.

`preview` is the standing staging branch that HQ's staging Worker links to. Point it at the commit under test with
`git push -f origin <commit>:preview`, and back at `main` afterwards.

## Traps

**Stock and checkout**

- Prices are integer cents in D1 and euros in the UI. The server validates the cart and re-reads price and stock from D1; a
  price from the browser is never trusted.
- A negative quantity means preorder or coming soon. It is intentional: don't add a floor or a `CHECK`.
- Ordinary merchandise is decremented after payment, so the last unit can be oversold. A product with `reserve_stock = 1` is
  held for the 30-minute Stripe session instead, and bought one at a time.
- The webhook verifies the signature over the raw body and fails when its secret is missing. It claims the event id in
  `processed_events` before it changes stock and releases the claim on failure, so Stripe's retry works. A stock
  update that matches no row must fail. Keep all of it.
- Stripe must send both `checkout.session.completed` and `checkout.session.expired`.
- A line with a Stripe Price finds its product through D1's unique `stripe_price_id`, before any Stripe metadata. Its size
  comes from Stripe metadata, else `ONE-SIZE`, and that stock row must exist.
- Questions for a registration (a shirt size) go in the product's `checkout_fields`, never in stock sizes or the order note.
  Stripe allows three fields; the order note is added only when one is free.
- Checkout collects name, email and phone and creates a Stripe Customer: personal data in every response, log and screen.
- Product descriptions mix a literal `\n` (split into paragraphs) and `<br>`. They are trusted HTML, rendered with `v-html`.

**Pages**

- `cdn.juoksut.run/products/{slug}/1.png` must exist for every product: nothing checks it. Images 2 to 7 are optional and
  found by probing the CDN.
- During SSR the product store reads D1 directly; keep that path. A plain `$fetch('/api/…')` loses the D1 binding there,
  while `useFetch` keeps it.
- `app.vue` appends `· Juoksut` to page titles, so don't add it. `ogTitle` is separate and spells out `JUOKSUT` itself.
- `public/sitemap.xml` and `robots.txt` are edited by hand when a public route changes.
- Google reads `data-nosnippet` only on `div`, `span` and `section`. Keep it in the static markup.
- The CSP is report-only. Check its violations before enforcing it.
- The checkout rate limit is a WAF rule in the Cloudflare dashboard, not in this repo. Keep it when the project changes.

**Pins**

- Tailwind stays on v3 (`resolutions`), and Nuxt on `~4.5`: 4.6 fails the prerender of `/` with a 500.

## Review

Flag a client-controlled price, an unverified webhook, a stock change that isn't idempotent, customer contact details in a
response or a log, and any remote D1 command that could overwrite or delete production data.
