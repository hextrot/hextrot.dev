# hextrot.dev

Personal landing page. Static HTML, deployed via Vercel.

## Stack

- Pure HTML/CSS/JS — no build step, no dependencies
- Deployed on Vercel (auto-deploy from `main`)
- DNS via Cloudflare
- Newsletter via Buttondown (configure API key before deploying)

## Local dev

```bash
# Just open in browser — no build needed
open index.html
```

## Newsletter setup

1. Create a [Buttondown](https://buttondown.email) account
2. Get your API key from **Settings → API**
3. Replace `YOUR_BUTTONDOWN_API_KEY` in `index.html`
4. Or move the fetch call into a serverless function to keep the key off the client

## Deploy

Push to `main` → Vercel auto-deploys. Done.
