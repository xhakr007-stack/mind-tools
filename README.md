# Mind Tools — free self-tests & calculators

Five small, single-file browser tools with one hub page. Plain HTML/CSS/JS: no build step,
no external libraries, no fonts or images fetched at runtime, no accounts, no server — every
calculation runs inside the visitor's browser.

**Live:** https://xhakr007-stack.github.io/mind-tools/ (GitHub Pages, `main` branch, `/` root)

## What's inside

```
mind-tools/
├─ index.html                            Hub — five tool cards + "also free" links + disclaimer
├─ red-flag-calculator.html              Dating Red Flag Score (10 questions → 0–100), links to Gumroad + Love Survival Quiz
├─ compound-interest-fire-calculator.html Compound interest & FIRE calculator (chart, table, CSV)
├─ sleep-cycle-calculator.html           Sleep cycle & wake-up calculator (90-minute cycles)
├─ reaction-time-brain-age-test.html     Reaction time & brain age test (5 rounds)
├─ english-typing-speed-test.html        English typing speed test (WPM + accuracy)
├─ assets/og.png                         Social share image 1200×630
├─ 404.html                              Not-found page (inline styles)
├─ robots.txt / sitemap.xml
└─ README.md
```

Each tool page keeps its own styles and script from the original single-file version. The only
additions are a slim `Mind Tools` top bar, a small footer link strip, and standard SEO meta
(canonical, Open Graph, Twitter card, favicon) — all under the `.mt-` class prefix so they
cannot collide with a tool's own CSS.

## Cross-links

- Red flag result screen → https://xhakr.gumroad.com (ebook CTA) and
  https://xhakr007-stack.github.io/love-quiz/ (Love Survival Quiz)
- Hub "Also free" → Love Survival Quiz, Gumroad, and the Korean property calculators
  (https://xhakr007-stack.github.io/realestate-calc/)

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## Deploy

Push to `main` of `xhakr007-stack/mind-tools` and keep GitHub Pages on
`Deploy from a branch → main → / (root)`. Changes go live in about a minute.

## Notes

- The quiz, tests, and calculators are educational / self-reflection tools, not medical,
  financial, or psychological advice. Disclaimers are in each page footer.
- No analytics is installed. If you add GA4 or AdSense later, put the snippet in each page's
  `</head>` and disclose it in an updated disclaimer.
