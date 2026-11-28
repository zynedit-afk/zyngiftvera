# ZynGiftvera

A premium digital gifting studio: five interactive gift experiences, live customisation, a one-time Razorpay checkout with **server-side payment verification**, private shareable gift links and a "My gifts" page. No account is needed by buyers or recipients.

| Design | Price | What it is |
|---|---|---|
| Ever Tide | ₹599 | Real-time WebGL sunset island: walk two characters along a lit boardwalk, find your photos, open a sealed letter, a plane tows your banner |
| Our Museum | ₹499 | Real-time WebGL first-person museum: framed photos with caption plaques, a final message wall, tap a frame to inspect |
| Pages That Come Alive | ₹299 | Animated storybook with real page turns, tappable stars/clouds, press-and-hold lanterns |
| Kitty Letter | ₹299 | A kitten delivers your letter line by line; every "no" makes it sadder; "yes" triggers a celebration |
| The Graduation Archive | ₹449 | Drag-and-flip polaroid desk, timeline scrubber, cap-toss finale |

Stack: React + TypeScript, esbuild (no Vite needed), hand-written WebGL engine (no heavy 3D library, so it loads fast on phones), Vercel serverless API in `api/`, Supabase (Postgres) for orders, Razorpay for payments.

## Deploy from a phone (GitHub + Vercel + Supabase), about 20 minutes

1. **GitHub.** Create a new repository and upload everything in this folder (GitHub app or github.com in the browser: *Add file → Upload files*). Do not upload a `.env` file.
2. **Supabase (database).** Create a free project at supabase.com. Open *SQL Editor*, paste the contents of `supabase/schema.sql`, press *Run*. Then *Project Settings → API* and copy the **Project URL** and the **service_role** key.
3. **Vercel.** At vercel.com choose *Add New → Project*, import your GitHub repo (framework preset: *Other*; the build settings come from `vercel.json`).
4. **Environment variables** (Vercel → Project → Settings → Environment Variables). See `.env.example`:
   - `SITE_URL` your final address, e.g. `https://zyngiftvera.com` (no trailing slash)
   - `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`
   - `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`
   - `SUPPORT_EMAIL`
   Redeploy after adding them. Visit `/api/health` on your site: it should report `"payments": true, "database": true`.
5. Secret keys live only in Vercel's environment variables, never in the browser code.

## Payments (Razorpay)

1. Create an account at razorpay.com. Dashboard → *Account & Settings → API Keys → Generate Test Key*. Put the `rzp_test_...` id/secret in Vercel.
2. **Webhook (safety net if a buyer closes the tab right after paying).** Dashboard → *Webhooks → Add*: URL `https://YOUR-SITE/api/webhook`, events `payment.captured`, `payment.failed`, `order.paid`, secret = your `RAZORPAY_WEBHOOK_SECRET`.
3. **Test the flow** with Razorpay's test UPI id `success@razorpay` or test card `4111 1111 1111 1111`, any future expiry, any CVV. Test mode charges no real money. Check Razorpay Dashboard → *Payments* and your Supabase `zg_orders` table.
4. **Go live.** Complete Razorpay KYC, generate **Live** keys, replace the three Razorpay variables in Vercel, redeploy. The site shows "test mode" in checkout only while a `rzp_test_` key is used.
5. Make sure *auto-capture* is on (Dashboard → *Settings → Payment Capture*). Authorised-but-uncaptured payments are shown as "pending" and never unlock the gift.

### How the payment is secured
- Prices come from the server catalogue (`src/data/gifts.ts`); the browser cannot change the amount.
- `POST /api/orders` creates the Razorpay order and an unpaid order record.
- After checkout, `POST /api/verify` checks Razorpay's HMAC signature with your secret **and** fetches the payment from Razorpay's API, confirming order id, amount (paise) and currency match **our** record and the payment is `captured`. Only then is the order marked paid.
- `/api/order` (status polling) and `/api/webhook` re-ask Razorpay before changing anything, so pending payments resolve by themselves.
- `/api/gift?id=` only serves **paid** gifts. Manage tokens (edit access) are random 192-bit secrets.
- Card/UPI details never touch this site. A frontend "success" is never trusted.
- Run `npm test` to execute the 31 automated payment-security tests (forged signature, wrong amount, replayed payment from another order, pending, failed→retry, webhook, edit-token checks) against a local mock of Razorpay.

Other gateways: only `api/_lib/razorpay.ts`, `api/orders.ts`, `api/verify.ts`, `api/webhook.ts` and `src/pages/Checkout.tsx` know about Razorpay; add another gateway by implementing the same create → verify-server-side → `markPaid` steps in `api/_lib/orders.ts`.

## Custom domain
Vercel → Project → *Settings → Domains → Add* `zyngiftvera.com` and `www.zyngiftvera.com`; add the DNS records Vercel shows at your registrar (usually an `A` record `76.76.21.21` and `CNAME www → cname.vercel-dns.com`). Set `SITE_URL` to the final address and redeploy so canonical URLs, the sitemap and social previews use it.

## Google Search Console
1. search.google.com/search-console → *Add property* → *Domain* (or URL prefix) and verify via the DNS TXT record (or HTML tag).
2. *Sitemaps* → submit `https://YOUR-SITE/sitemap.xml`.
3. *URL inspection* → request indexing for `/` and each `/gifts/<design>` page.
The site is *ready* for indexing (titles, descriptions, canonical URLs, Open Graph, JSON-LD product data, pre-rendered pages for home, designs and each gift, `robots.txt`, `sitemap.xml`). Indexing itself is decided by Google and takes days or weeks. Private pages (`/g/…`, `/order/…`, checkout, demos) are `noindex` and disallowed in robots.txt.

## Run locally (needs a computer)
```
npm install
cp .env.example .env        # fill in what you have; without keys checkout shows "payments not switched on"
npm run dev                 # http://localhost:3000, uses a local JSON file DB at .data/ if Supabase is not set
npm test                    # payment-security tests (no keys needed)
```

## Project map
```
api/                 serverless API (orders, verify, order, order-failed, gift, gift-update, lookup, webhook, health)
api/_lib/            db (Supabase REST / local file), razorpay, order settlement, validation
src/data/gifts.ts    the catalogue: prices, fields, themes. Single source of truth for UI and server
src/engine/          tiny WebGL renderer, mesh builder, canvas-texture helpers
src/experiences/     the five experiences (lazy-loaded) + their CSS
src/pages/           Home, Designs, GiftPage, Demo, Customize, Checkout, Order, MyGifts, GiftView, Legal
src/components/      Nav, Footer, Intro, Curtain (page transitions), Tilt cards, Particles, ExperienceFrame…
scripts/             build.ts (bundle + prerender + sitemap), dev.ts (local server), test-payments.ts
supabase/schema.sql  database table
```

## Performance and accessibility
Experiences load on demand; 3D previews fall back to an animated poster on low-end phones or data-saver; a **Lite mode** switch is in the footer; `prefers-reduced-motion` disables the opening sequence, parallax and particles; every interaction works by touch (no hover needed).

## Things to know
- Photos are resized on the buyer's phone and stored with the order (≤ 4.5 MB request limit on Vercel; the app caps size per photo).
- On Vercel you **must** connect Supabase: without it `/api/orders` refuses to take payments (serverless disks are not persistent).
- Legal pages (Terms, Privacy, Refunds) are sensible templates; have them reviewed for your business before going live.
- A receipt email is not sent automatically (order and link are shown on screen and in My gifts; "restore" works with email + order ID). Add an email provider in `api/_lib/orders.ts` `markPaid` if you want automatic emails.
