# RPM Tire Center: demo site

Demo website concept for **RPM Tire Center**, 560 County Rd 311, Jarrell, TX 76537, (512) 930-2015. Google: 4.3 from 128 reviews; the Google listing is **unclaimed**. No website, checked 2026-12-17. Photos show it's a big commercial shop (semis, trailers) as well as cars.

## Pain points it answers
- No tire brands, prices or services online, so customers call around: a **"Price my tires" form** (size, quantity, vehicle type) with a sidewall diagram showing where the size is.
- A review complains about waiting at an empty counter: the form lets people get a price before they drive over.
- People don't know they serve RVs, fifth wheels and semis: filterable "What rolls in here" section (cars / RVs & trailers / semis & fleet).
- Brands from their signs (Goodyear, Dunlop, Bridgestone, Firestone) in a pausable marquee.

## Look
Barlow Condensed + Barlow. Asphalt black, sign red, hi-vis yellow tread stripe. Real photos from the public Google Maps listing.

## To confirm (marked * on the site)
- "Off I-35" landmark; Goodyear National Account fleet service (from a sign); Michelin/BFGoodrich/used tires; mount while you wait; tire disposal; text-back pricing.

## Built in
- **Live open/closed status** and today highlighted in the hours table, computed in Central Time. The owner edits one file: `data/hours.json` (holidays and a banner notice go there too).
- **Motion:** staggered scroll reveals and count-up numbers, all switched off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled form with inline errors, AA contrast. axe-core scan: 0 violations on desktop and mobile.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts (OFL licenses in `assets/fonts/`), headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. The form has a honeypot and client-side checks; it is demo-only and sends nothing. Wire it to a real endpoint and validate on the server before launch.

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
