# KRAFTICS — Brands, Crafted.

A multi-page marketing site for KRAFTICS. Eight pages, every one self-contained
(all CSS, JavaScript, and logo assets are inlined), so the whole folder hosts
anywhere with zero build step.

## Pages
- `index.html` — home, the main page (cinematic K-into-browser hero + the three offerings)
- `services.html` — the ecosystem hub
- `organic-marketing.html` — offering 01, with intake form
- `ai-automation.html` — offering 02, with intake form
- `web-development.html` — offering 03, with intake form
- `work.html` — selected work
- `studio.html` — about / vision / principles
- `contact.html` — general contact form
- `favicon.ico` — site icon (also embedded inline on every page)

All navigation is plain relative `href` links, so the pages work the moment
they sit in the same folder.

## Connect the forms to Discord (1 step)
Every form (the three intake forms + the contact form) posts to a Discord
webhook. To switch them on:

1. In Discord: Server Settings > Integrations > Webhooks > New Webhook.
   Choose the channel, then Copy Webhook URL.
2. Open each `.html` file and find this line near the top of the inline script:

       var DISCORD_WEBHOOK_URL = "";

3. Paste your URL between the quotes, in every page that has a form
   (organic-marketing, ai-automation, web-development, contact):

       var DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/XXXX/YYYY";

That is it. Submissions arrive as a clean embed titled with the form name
(for example "New enquiry: Web Development intake"), with each field listed.

Leave the URL empty and the forms still work: they validate and show a success
message without sending, which is handy while previewing.

> Tip: keep the same webhook URL across the four pages so everything lands in
> one channel, or use different webhooks per offering to route them separately.

## Deploy

**Vercel (drag and drop)**
1. Go to vercel.com > Add New > Project > deploy from a folder, or just drag
   this folder onto the dashboard.
2. No framework, no build command, output directory is the folder itself.

**Vercel (CLI)**
    npm i -g vercel
    cd kraftics-site
    vercel

**Any static host** (Netlify, Cloudflare Pages, GitHub Pages, S3): upload the
folder. `index.html` is the entry point.

## Notes
- Animations use GSAP, ScrollTrigger, and Lenis loaded from a CDN. If they are
  unavailable, every page falls back to a clean, fully readable static state.
- Reduced-motion preferences are respected.
- Palette: ivory `#F3EEE5`, charcoal `#1A1714`, gold `#CF9A2C`.
- Type: Fraunces (display), Hanken Grotesk (body), Space Mono (labels), via
  Google Fonts.
