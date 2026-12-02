# CreatorLedger — Free Creator Tax Calculator

**Estimate taxes on YouTube, Twitch, Patreon, TikTok and brand-deal income: your tax set-aside %, quarterly estimated payment and real take-home profit, in the browser.**

[![License: MIT](https://img.shields.io/github/license/nyaungnicholas-wq/creatorledger)](LICENSE)
[![Live demo](https://img.shields.io/badge/live%20demo-GitHub%20Pages-ec4899)](https://nyaungnicholas-wq.github.io/creatorledger/)
[![No build step](https://img.shields.io/badge/build-none%20(static%20HTML)-informational)](index.html)

[![CreatorLedger screenshot](docs/screenshot.png)](https://nyaungnicholas-wq.github.io/creatorledger/)

**[Try the live calculator](https://nyaungnicholas-wq.github.io/creatorledger/)**

Creator income from YouTube, Twitch, Patreon, TikTok and brand deals arrives with no tax withheld. CreatorLedger turns it into three numbers: how much to set aside for taxes, what to pay the IRS each quarter, and what is actually yours. This repository holds the landing page and the free, zero-signup Creator Tax + True-Profit Calculator.

## Features

- Income fields for YouTube, Twitch, Patreon, TikTok, brand deals and other income, plus business expenses
- Filing status (single, married filing jointly, head of household) and an adjustable state tax estimate
- Results: tax set-aside %, breakdown of self-employment, federal and state tax, quarterly payment, and real take-home profit
- Runs entirely client-side; your income numbers never leave your browser
- Single static `index.html`: no build step, no dependencies, no backend
- Accessible (labeled inputs, visible focus states, `prefers-reduced-motion`) and responsive down to 375px

## Quick start

```bash
git clone https://github.com/nyaungnicholas-wq/creatorledger.git
cd creatorledger
python3 -m http.server 5321
# open http://localhost:5321
```

Any static server works, or open `index.html` directly in a browser.

## How the calculation works

All logic is in the `<script>` at the bottom of `index.html` (`calc()`):

1. **Net profit** = total platform income − business expenses.
2. **Self-employment tax** on 92.35% of net profit: 12.4% Social Security up to the 2025 wage base ($176,100) plus 2.9% Medicare.
3. **Federal income tax** on net profit − half of SE tax − the standard deduction for your filing status, using 2025 federal brackets.
4. **State tax** = net profit × the state rate you choose (a simplified estimate).
5. **Set-aside %** = total tax ÷ gross income; **quarterly payment** = total tax ÷ 4; **take-home** = gross − expenses − total tax.

> **Not tax advice.** The calculator is a planning estimate. It does not account for the QBI deduction, tax credits, exact state/local rules, or other income. Always confirm with a tax professional before filing.

## Project structure

```
index.html          landing page, styles and calculator (vanilla HTML/CSS/JS)
docs/screenshot.png README / social preview image
LICENSE             MIT
```

## Deploy

It is one static file: host it on GitHub Pages (Settings → Pages → Source: `main` / root), Netlify, Vercel or Cloudflare Pages.

### Collecting waitlist emails

The waitlist form stores signups in the browser as a fallback. To capture real emails, create a free form at [Formspree](https://formspree.io) and set the `FORMSPREE_ID` constant near the bottom of the `<script>` in `index.html`.

## Roadmap

The calculator is a free preview of a planned product: automatic income sync across YouTube/AdSense, Twitch, Patreon, TikTok, Stripe, Gumroad and more; one profit dashboard; a running quarterly tax set-aside; and creator-specific deductions. Join the waitlist on the site for early access.

## Contributing

Issues and pull requests are welcome. Keep it a single dependency-free static file. If you change tax figures (brackets, standard deduction, wage base), cite the IRS source in the PR.

## License

[MIT](LICENSE)
