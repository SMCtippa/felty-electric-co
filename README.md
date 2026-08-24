# Felty Electric Co Inc

Static marketing site for Felty Electric Co Inc (Dayton, OH). Plain HTML/CSS/JS, no build step.

## Local preview

```bash
python3 -m http.server 8947
```

Then open http://localhost:8947

## Contact info

Phone `(937) 293-9999` is confirmed straight from their own print ad (owner supplied). Address
`902 E 2nd St, Dayton, OH 45402` is still only from directory listings (Yellow Pages, ShowMeLocal,
licensed.contractors), not the ad — **confirm the address on the call**, since some directories
list other addresses/numbers (`(937) 233-8319`, `(937) 426-9736`) that look stale or tied to a
second location.

Their old site, feltyelectric.net, no longer resolves — worth mentioning that on the call as a
reason they need this.

No business email was found, so the site is phone-only for now (no `mailto:` links).

From the print ad: founded by **Dale C. Felty** in **1991** ("Over 30 years serving the electrical
needs of Greater Dayton"), tagline **"Prompt Professional Service"**, licensed, insured, and BBB
accredited. All of that is now baked into the hero/about copy.

Services listed (residential/commercial electrical, panel upgrades, wiring/rewiring, lighting,
generators & EV chargers) are a reasonable default set — the ad only confirms "Residential" and
"Commercial" broadly, so worth confirming the exact service list with them on the call.

## Logo

The real logo (seen in their print ad — red "FELTY" wordmark with a black racing-stripe swoosh and
green "ELECTRIC CO." underneath) was only shared as a flattened image, not a vector/file, so it
can't be saved directly. `assets/logo.svg` is a hand-built recreation in the same red/black/green
palette (a badge with a lightning bolt + stripe accents), not a literal copy of their wordmark.
Swap in the real logo once you have a file:

1. Save the real logo as `assets/logo.png` (or re-export as `assets/logo.svg`).
2. Update the `src="assets/logo.svg"` references in `index.html` (header, footer, and the
   `<link rel="icon">` favicon tag) to point at the new file.

## Contact form

The quote request form posts to Formspree. Before it will actually send email, replace
`YOUR_FORM_ID` in the form's `action` attribute in `index.html` with a real Formspree form ID
(sign up free at https://formspree.io) — you'll need an inbox to receive submissions, even a free
Gmail created just for this works.

## Deploy

Static site — deploys to Vercel, Netlify, or GitHub Pages with zero configuration.
