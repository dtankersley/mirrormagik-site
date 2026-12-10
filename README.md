# Mirror Magik Photo Booths website

Static site, no build step. Deploy the repo root as-is (Netlify: publish directory `/`, no build command).

- `index.html`: the main site. One page with hash routes: `#home`, `#corporate`, `#weddings`, `#booths`, `#about`, `#faq`, `#corporate-faq`, `#contact`.
- `img/`: event photos and the Mirror Magik logo (`logo-mark.png` in the header, `logo-full.png` in the footer).
- `privacy.html`, `terms.html`, `sms-opt-in.html` (+ `style.css`, `sms-opt-in-proof.png`): policy and SMS opt-in pages, linked from the site footer.

Style: black #111111, cream #FAF7F2, red #B3121F; Bodoni Moda headings, Inter body (Google Fonts).

Quote forms use Netlify Forms (`corporate-quote`, `wedding-quote`) and redirect to `thanks.html`. Email alerts are set in Netlify: Site configuration > Notifications > Emails and webhooks > Form submission notifications.
