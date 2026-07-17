# Ekonovah — Website

Standalone artist site. Plain HTML/CSS + a little vanilla JS. No framework. Vercel-ready.
Brand: *The Misfit Rebel · "Different is better."* Built to the 2026 Brand Guide.

## Pages (mirrors the current ekonovah.com tab structure)
- `index.html` — Home (hero, intro, support, music teaser, booking CTA)
- `about.html` — Bio, stats, brand themes
- `music.html` — Live Spotify embed + track highlights
- `tour.html` — Upcoming dates (placeholder) + notable stages
- `contact.html` — Booking/management/press cards + mailing list

Shared: `styles.css`, `script.js`, `favicon.svg`, `/assets`.

## Wired & live
- Spotify (artist 18HNzDVt4zxoq7Ejsxbp1x), SoundCloud, YouTube, Beatport, Instagram, TikTok, X
- Booking/management/press → jason@empoweredmgmt.com

## To fill in before launch  (search the code for these tags)
1. **`#SHOP_URL`** (nav "Shop") — point to the real merch store, or delete the link.
2. **`#NEWSLETTER_ENDPOINT`** (contact.html) — connect the email form to Mailchimp/Formspree
   (set the `action` URL + input `name`). Right now it looks right but doesn't submit.
3. **Tour dates** (tour.html) — replace the "dates being confirmed" note with real `.show` rows
   (an example block is commented right below it).
4. **Booking agent email** — currently all three contact cards use jason@empoweredmgmt.com.
   Swap the Bookings/Press addresses if a dedicated agent/publicist is assigned.
5. **Footer** — a commented empty slot is left for a future link to your other ventures.

## Photos
Current images are pulled from the 2026 Brand Guide / EPK (`/assets`). You have
higher-res live press shots (the club/festival set you sent) — drop them into `/assets`
and swap the filenames in the HTML (`live-hero.jpg`, `live-lasers.jpg`, `live-crowd.jpg`,
`portrait.jpg`, `sunset.jpg`) to upgrade quality. Keep the same filenames to avoid editing HTML.

## Deploy (Vercel)
Drag this folder into a new Vercel project (or `vercel` from the CLI). It's fully static —
no build step. Point the `ekonovah.com` domain at it. Links use `.html` so they work both
locally (double-click index.html) and on Vercel.
