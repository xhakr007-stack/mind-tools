# Mind Tools — free self-tests, calculators & name generators

Twenty-four small, single-file browser tools with one hub page. Plain HTML/CSS/JS: no build step,
no external libraries, no accounts, no server — every calculation runs inside the visitor's
browser. One page (the Hangul name card) loads Google Fonts at runtime so the card can be drawn
with real Korean typefaces; every other page uses system fonts and no remote images.

**Live:** https://xhakr007-stack.github.io/mind-tools/ (GitHub Pages, `main` branch, `/` root)

## What's inside

```
mind-tools/
├─ index.html                            Hub — twenty-four tool cards + "also free" links + disclaimer
├─ your-name-in-hangul.html              Your Name in Hangul — English→Hangul name, pen name (호), red seal, canvas calligraphy card + free PNG (Google Fonts, GA4, Ko-fi CTA)
├─ saju-calculator.html                  Korean Saju Four Pillars Calculator — free chart preview (eight characters, Day Master, Five Elements), GA4; optional $4.99 automated report via Payhip (`?unlock=` code) + Fiverr Gig 4 CTA
├─ korean-name-preview.html              Korean Name Pronunciation Preview — English→Hangul with romanization, syllable-by-syllable guide, 3 lettering styles, copy (GA4, Fiverr Gig 3 CTA)
├─ red-flag-calculator.html              Dating Red Flag Score (10 questions → 0–100), links to Gumroad + Love Survival Quiz
├─ compound-interest-fire-calculator.html Compound interest & FIRE calculator (chart, table, CSV)
├─ compound-interest-calculator-es.html / -ja.html   Spanish (USD, es-MX) and Japanese (JPY) versions of the compound interest calculator
├─ sleep-cycle-calculator.html           Sleep cycle & wake-up calculator (90-minute cycles)
├─ reaction-time-brain-age-test.html     Reaction time & brain age test (5 rounds)
├─ english-typing-speed-test.html        English typing speed test (WPM + accuracy)
├─ subscription-drain-calculator.html    Subscription drain calculator (yearly leak, 5-year, 10-year at 7%)
├─ subscription-cost-tracker.html        Subscription cost tracker (monthly/yearly total, cancel-to-save for 1 and 5 years)
├─ 50-30-20-budget-rule-calculator.html  50/30/20 budget rule calculator (needs/wants/savings vs actual, yearly view)
├─ 50-30-20-budget-rule-calculator-es.html / -ja.html   Spanish (USD, es-MX) and Japanese (JPY) versions
├─ emergency-fund-calculator.html        Emergency fund calculator (3/6/12 month targets, progress bars, months to each goal)
├─ tip-calculator-bill-splitter.html     Tip calculator & bill splitter (tip, total, per person, pre/post-tax, round-up)
├─ tip-calculator-bill-splitter-es.html / -ja.html   Spanish (EUR, es-ES) and Japanese (JPY) versions
├─ freelance-hourly-rate-calculator.html Freelance hourly rate calculator (rate, day rate, project price)
├─ freelance-rate-revenue-tax-calculator.html Freelance revenue & tax set-aside calculator (gross needed, hourly/day/week/month targets, tax set-aside)
├─ freelance-rate-revenue-tax-calculator-es.html / -ja.html   Spanish and Japanese versions
├─ freelance-invoice-profit-os.html      Freelance invoice & profit tool (printable invoice, monthly profit + tax set-aside)
├─ debt-snowball-calculator.html         Debt snowball vs avalanche payoff (debt-free month, interest, payoff chart)
├─ debt-snowball-calculator-es.html / -ja.html   Spanish and Japanese versions
├─ bmi-calculator.html                   BMI calculator (metric/imperial, category, healthy weight range)
├─ profit-margin-markup-calculator.html  Profit margin & markup calculator (margin %, markup %, profit per sale, target-margin price, break-even units)
├─ cooking-measurement-converter.html    Cooking measurement converter, English / 한국어 (cups → grams/ml for 20 ingredients, volume & weight units, °F ↔ °C, UK gas mark)
├─ final-grade-calculator.html           Final grade calculator (score needed on the final exam, 0–100% scale, scenario table, copy result)
├─ running-pace-calculator.html          Running pace calculator, English / 한국어 (pace, finish time or distance, km/mile splits, Riegel race predictions)
├─ loan-mortgage-calculator.html         Loan & mortgage calculator, English / 한국어, USD/KRW (monthly payment, total interest, payoff time, extra-payment savings, year-by-year table, copy result)
├─ text-case-converter.html              Text case converter (12 styles: UPPERCASE, lowercase, Title/Sentence case, camelCase, snake_case, kebab-case and more; word/character/sentence/line counts; copy, download .txt)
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
- Freelance invoice page → https://xhakr.gumroad.com (2027 Solo Business AI OS bundle CTA)
- Freelance revenue & tax page → https://xhakr.gumroad.com/l/2027-solo-business-ai-os (2027 Solo Business AI OS, $49)
- 50/30/20 budget page → https://xhakr.gumroad.com/l/2027-life-reset-bundle (2027 Reset Bundle CTA)
- Subscription cost tracker page → https://xhakr.gumroad.com/l/2027-life-reset-bundle (2027 Reset Bundle CTA)
- Emergency fund calculator page → https://xhakr.gumroad.com/l/2027-life-reset-bundle (2027 Reset Bundle CTA)
- Tip calculator & bill splitter page → https://xhakr.gumroad.com/l/2027-life-reset-bundle (2027 Reset Bundle CTA); its ES/JA versions use the same CTA
- Debt snowball page → https://xhakr.gumroad.com/l/2027-life-reset-bundle (2027 Reset Bundle CTA)
- Compound interest (ES/JA) and debt snowball (ES/JA) pages → https://xhakr.gumroad.com/l/2027-life-reset-bundle (2027 Reset Bundle CTA)
- BMI page → https://xhakr.gumroad.com/l/2027-life-reset-bundle (2027 Reset Bundle CTA)
- Profit margin & markup page → https://xhakr.gumroad.com/l/2027-life-reset-bundle (2027 Reset Bundle CTA)
- Cooking measurement converter page → https://xhakr.gumroad.com/l/2027-life-reset-bundle (2027 Reset Bundle CTA)
- Hangul name page → https://ko-fi.com/mindandlovestudio (Hangul Name Pack CTA:
  print-ready high-res pack, custom calligraphy, Hangul tracing guide)
- Saju calculator page → https://payhip.com/b/nuRyU ($4.99 automated report unlock, Payhip) and
  https://www.fiverr.com/mindlovestudio/write-your-korean-saju-four-pillars-reading-in-english (Fiverr Gig 4 CTA)
- Korean name preview page → https://www.fiverr.com/mindlovestudio/write-your-name-in-korean-calligraphy-with-a-hangul-seal-stamp (Fiverr Gig 3 CTA)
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
- The four newest free tools (`final-grade-calculator.html`, `running-pace-calculator.html`,
  `loan-mortgage-calculator.html`, `text-case-converter.html`) are deployed as their
  Instinct-approved single-file versions: they have no `.mt-bar` hub header, no canonical /
  Open Graph meta, no GA4, and no Gumroad CTA.
- GA4 (`G-XTN2TZX3ZQ`) is on the subscription drain, subscription cost tracker, 50/30/20 budget,
  emergency fund, tip calculator & bill splitter, freelance rate, freelance revenue & tax,
  freelance invoice, debt snowball, BMI, Hangul name, profit margin & markup, cooking
  measurement converter, Korean name preview and saju calculator pages, plus all
  ten ES/JA localized pages. The five older pages and the four newest free tools (final grade,
  running pace, loan & mortgage, text case) have no analytics. If you add GA4 or AdSense
  to the rest, put the snippet in each page's `</head>` and disclose it in an updated disclaimer.
- The Hangul name page records `calculator_use`, `style_change`, `theme_change`, `seal_change`,
  `download_card` and `cta_click` (with `pack: hangul_name_pack`) events. It never sends the name
  that was typed.
