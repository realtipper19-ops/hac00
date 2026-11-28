# AJAY NEW – Telegram Channel Landing Page

A single-page, mobile-first landing page that promotes the AJAY NEW / HACKER cricket tips Telegram channel. Visitors see the channel card, two "Join" buttons, a small stats strip, and a countdown ring that automatically redirects them to the Telegram invite link.

## Tech

- Plain HTML, CSS and vanilla JavaScript in `public/index.html` (no framework, no build step)
- Google Fonts (Montserrat, Plus Jakarta Sans)
- Hosted on Netlify as a static site

## Run locally

Open `public/index.html` in a browser, or run:

```bash
netlify dev --port 8889
```

## Editing

- Telegram invite link: the two `href="https://t.me/..."` attributes and the `targetLink` constant in the script
- Countdown length: `totalTime` in the script (the on-screen number is synced to it automatically)
- WhatsApp sponsor link: the `wa.me` link at the top of the card
