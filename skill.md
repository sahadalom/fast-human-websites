---
name: fast-human-websites
description: Build fast, responsive websites that look and feel human-made, not AI-generated. Use for any marketing, exam-prep, course, or content website where speed, trust, and a hand-crafted feel matter. Covers design, PageSpeed-100 performance, dopamine UX, honest content, SEO and AI-search readiness, accessibility, and a fix method (audit the whole site first, fix per place).
---

# Fast, Human-Feeling Websites

## What this skill does

It teaches an AI agent to build websites with three qualities at once:

1. **Fast** — PageSpeed 100/100/100/100 on mobile and desktop, measured with real Lighthouse.
2. **Human-made feel** — no generic AI look: no purple-blue gradients, no lorem ipsum, no fake testimonials, no fake badges.
3. **Trustworthy** — honest claims, real content, and a calm experience that respects the visitor.

Use this skill whenever you build or rebuild a content, course, exam-prep, or marketing website. Do not use it for dashboards, admin panels, or web apps with heavy logged-in functionality — the speed and SEO rules still help there, but the content rules are written for public sites.

## 1. Design — the human-made look

### Palette and type

- Light surfaces (white / near-white), one deep primary color (for example a deep teal), one warm accent (for example amber), dark slate text.
- One font family for everything (for example Inter). Two weights are enough: regular and semibold/bold.
- One visual system everywhere: the same header, footer, buttons, cards, and spacing on every page. Never restyle a page from scratch.

### Forbidden — these scream "AI-made"

- Purple or blue-purple gradients (backgrounds, buttons, hero sections).
- Lorem ipsum or placeholder text anywhere on a public page.
- Fake testimonials, fake reviewer names, fake photos of people, fake "as seen on" badges.
- Fake urgency ("only 2 left!", countdown timers that reset, "50 people are viewing this").
- Stock-photo heroes with no connection to the content.
- More than two accent colors, or a different button style on every page.

### Required

- Real content on every page before launch. If a page has no real content yet, do not publish it.
- Honest claims only. Never write "guaranteed pass", "#1", "best", or a pass rate unless you can prove it with a named source.
- Every number on the site must match the real product (question counts, prices, timings). If the product changes, the numbers change the same day.

## 2. Speed — the PageSpeed 100 recipe

Target: **100 Performance, 100 Accessibility, 100 Best Practices, 100 SEO** on mobile and desktop, measured with real Google PageSpeed Insights / Lighthouse — not with a guess.

How to get there:

- **Inline critical CSS** for above-the-fold content; load the rest after.
- **Load heavy code only where it is needed.** A database client, a chart library, or a payment script must not load on pages that do not use it (route-gated loading).
- **No heavy libraries for small jobs.** If ten lines of your own code can do it, do not install a package for it.
- **Images sized exactly** to their display size; never serve a 2000px image in a 400px slot. Prefer modern formats.
- **Modern browser targets** so old-browser polyfills do not ship to everyone.
- **Fonts:** one family, two weights, `font-display: swap`. Never load five weights.
- **Measure, then fix, then measure again.** A passing build is not proof of speed. Only a real Lighthouse run is proof.

## 3. UX — dopamine, done honestly

Dopamine comes from **anticipation and progress**, not from a slot machine. Design for momentum, not addiction.

### Do

- **Instant tap feedback:** every tap or click answers immediately (a press state, a ripple, a state change). Nothing that feels dead.
- **Visible progress:** progress bars, score rings, "3 of 10 done" — people finish what they can see.
- **Forgiving streaks:** one missed day must not destroy a streak. Streaks encourage; they must not punish.
- **Calm timers:** a timer that informs, never one that flashes red and panics the user.
- **Two-step submit** for big, irreversible actions (for example finishing a 90-question exam).
- **Spaced-repetition ratings** on flashcards (again / hard / easy) so the system adapts.
- **Small motion tokens:** one fast, consistent animation language (about 150–250ms, ease-out). Motion should feel like the same hand made it.

### Do not

- Confetti more than **once per session**, and only for a real win.
- Hearts, lives, or energy that run out.
- Popups that beg (newsletter walls, exit-intent guilt trips).
- Fake social proof ("12 people bought this in the last hour").
- Anything that hides the Next/Submit button below the fold on mobile — see section 6.

## 4. Content and trust

- **Free value first.** Give a genuinely useful free piece (a diagnostic, a calculator, a sample) with no account and no email wall. The free part must be useful on its own, not a teaser.
- **Every question, card, or item carries a short "Learn more":** what it is, one key detail, one exam/practical tip, one memory trick. Keep tips and tricks unique — never copy-paste the same tip across items.
- **A named source for every statistic.** If you cannot name the source, do not print the number.
- **Trust pages exist and are real:** About, Contact, Editorial Policy, Corrections, and an honest disclaimer about what the site is and is not (for example: "study aid, not affiliated with the exam body; content is fact-checked, not professionally certified").

## 5. SEO and AI-search readiness

### Structure

- **Segmented sitemaps** (guides / topics / flashcards / mocks / tools), submitted to Google Search Console and Bing Webmaster Tools.
- **Zero orphan pages** and **nothing deeper than 2 clicks from the home page**. Every indexable page is linked from somewhere real.
- **One page, one job:** unique title and description per page; canonical URLs set; login/reset/dashboard pages set to noindex.

### Schema — only what still works

- Organization, BreadcrumbList, Product + Offer, Quiz/Flashcard, Article.
- **Do not teach dead schema:** FAQ rich results stopped working (May 2026), Practice Problems Quiz schema docs were removed (Jan 2026), Course Info was deprecated (Jun 2025). Teaching them wastes the builder's time.

### AI search

- `llms.txt` at the root, listing the site's main pages in plain language.
- `robots.txt` that explicitly allows AI crawlers (GPTBot, ClaudeBot, PerplexityBot, OAI-SearchBot, etc.) — **but only if the site owner confirms they want AI training/citation use**. If the owner says no, block them instead. Never decide this for the owner.
- Answer-first page structure: the answer in the first paragraph, then the detail. That is what both Google and AI answers quote.

### Honest timelines

Never promise rankings. Realistic: indexing in days to 4 weeks; long-tail keywords in 1–3 months; medium terms in 3–6 months; head terms in 12–24+ months and top 3 may never happen. Say this to the owner before you start.

## 6. Fix method — audit first, fix per place

This is the most important rule in this skill.

1. **Audit the whole site first.** Crawl every page, list every instance of the problem.
2. **Judge each place separately.** Fix a problem only where the fix improves the experience. Never apply a fix everywhere blindly.
3. **Verify with independent checks.** A builder saying "done", a passing build, or a few sample examples are **not proof**. Re-check the full scope yourself (for example with grep) and record the proof.
4. **Mobile check on a real phone width** (about 360–390px). Pay special attention to: sticky Next/Submit bars with safe-area padding, tap targets of at least **44px**, bottom clearance so content never hides behind a sticky bar, and explanation text that scrolls into view automatically after answering. **Next-button placement rule (hard rule): after the user answers a question, the Next button must sit directly under the verdict (correct/wrong) or in a sticky bottom bar. NEVER put the Next button below the full explanation / Learn more block — on a phone the user would have to scroll past the whole explanation to find it. The explanation comes after the action, never between the verdict and the Next button.**

## 7. Accessibility checklist

- Real semantic roles: lists are lists, progress bars are progress bars, navigation is navigation, dialogs are dialogs.
- Every image that matters has alt text; decorative images have empty alt.
- Contrast passes WCAG AA for text.
- Focus is always visible when tabbing.
- Reduced-motion preferences are respected (no animation for users who asked for none).
- If the site has a dark mode, contrast must pass there too — check it with a real dark-mode screenshot, not a guess.
- Tap targets at least 44px; no text smaller than needed on mobile.

## 8. Verification checklist — before you call it done

- [ ] Lighthouse 100/100/100/100 on mobile and desktop for the home page, the main content page, and the pricing page.
- [ ] All pages load with real visible content; zero console errors; zero blank pages.
- [ ] Every number on the site (counts, prices, timings) matches the real product.
- [ ] No lorem ipsum, no fake testimonial, no fake badge, no purple-blue gradient anywhere.
- [ ] Sitemap returns 200; all sitemap URLs return 200; no orphan pages. (For a single-page demo this item does not apply — it is for real multi-page sites.)
- [ ] Free tier works with no account and no email wall.
- [ ] Mobile: sticky action bars work, nothing is hidden behind them, tap targets are 44px+.
- [ ] Accessibility: roles, labels, contrast, focus, reduced-motion all pass.
- [ ] No secrets in the code (no API keys, no passwords, no `.env` committed).

## 9. Anti-patterns — what AI-made sites do

If you catch yourself doing any of these, stop and redo it the human way:

- A hero with a purple gradient and a generic headline like "Unlock Your Potential".
- Three identical feature cards with three identical stock icons.
- "Trusted by 10,000+ happy customers" with no source.
- A pricing page with a fake "most popular" badge on the most expensive plan.
- A blog full of thin pages that each answer one keyword and nothing else.
- Shipping a fix to 50 pages without checking whether each page needed it.
