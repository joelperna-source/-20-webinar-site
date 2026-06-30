# RiseWise — Brand Validation Webinar Landing Page

A two-page static site. No build step, no framework. Open in VS Code, push to GitHub, deploy to Vercel.

```
site/
├── index.html        ← landing page (the $20 offer + buy button)
├── confirmed.html    ← post-payment page (the Zoom link reveal)
├── style.css         ← all styling
└── assets/           ← RiseWise logo
```

---

## 1. Drop in your Stripe link

1. In **Stripe Dashboard → Payment Links**, create a $20 link for the workshop.
2. In `index.html`, find **both** `STRIPE_PAYMENT_LINK_HERE` and replace with your link URL
   (e.g. `https://buy.stripe.com/abc123`). There are two — the hero button and the bottom button.
3. Back in Stripe, on that Payment Link set **"After payment → Redirect to your website"** and paste your confirmed page URL:
   `https://YOUR-DOMAIN.vercel.app/confirmed.html`

That redirect IS the reveal — Stripe sends paying customers straight to the Zoom page.

## 2. Drop in your Zoom link

In `confirmed.html`, replace `ZOOM_JOIN_LINK_HERE` (appears twice) with your Zoom join URL,
and optionally `ADD_TO_CALENDAR_LINK` with a Google Calendar / .ics link.

## 3. (Later) Drop in real proof

In `index.html`, the dashed "proof" block has two placeholder boxes and a quote — swap in your
real client-win / WhatsApp screenshots (drop the images in `assets/` and replace the `.shot` divs
with `<img>` tags), and update the quote.

---

## Deploy to Vercel

**Option A — drag & drop (fastest)**
Go to vercel.com → New Project → drag the `site/` folder in. Done.

**Option B — GitHub (recommended, auto-deploys on every push)**
1. `git init` inside `site/`, commit, push to a new GitHub repo.
2. On vercel.com → New Project → import that repo → Deploy.
3. No framework / build command needed — it's static. Vercel serves `index.html` automatically.
4. Every `git push` redeploys.

Your live URLs will be:
- Landing: `https://YOUR-DOMAIN.vercel.app/`
- Confirmation: `https://YOUR-DOMAIN.vercel.app/confirmed.html`

---

## Note on the confirmation page
`confirmed.html` is unlisted (`noindex`) but technically anyone with the URL can open it. For a $20
workshop that's fine. If you ever want it truly gated, use Stripe's success-redirect with a
session ID + a tiny serverless check — happy to set that up if you need it.
