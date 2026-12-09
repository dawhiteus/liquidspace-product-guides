# LiquidSpace Product Guides

Interactive user guides for the LiquidSpace platform, one per product, with a shared home page, branding and cross-guide search. This repo is the single source of truth. README.md has the full file map and commands.

## Guides

| Key | File | Product |
|---|---|---|
| wm | workplace-manager-user-guide.html | Workplace Manager |
| la | license-administrator-user-guide.html | License Administrator |
| tm | transaction-manager-user-guide.html | Transaction Manager |
| ws | workplace-strategist-user-guide.html | Workplace Strategist |
| wsm | workplace-strategist-methodology.html | Workplace Strategist: Data and Methodology |
| mkt | marketplace-user-guide.html | Employee Portal & Marketplace |

`guides.json` is the registry: guides, products (headline, summary, highlights, screen images, film link), the three sides (Workplace Operations, Workplace Strategy, Marketplace) and brand text. The home page (`index.html`) renders entirely from it, so change the registry, not the page.

## Every change

1. Edit the guide HTML (or `guides.json`).
2. `node build.cjs` to rebuild `assets/search-index.js`. Never edit that file by hand.
3. If a guide's screens changed, or a `shots` entry did: `node capture.cjs` (needs Google Chrome and Python 3 with Pillow), then look at the images in `assets/shots/`.
4. Check in a browser over http, not file://: `npx serve . --listen 5181`. Look for console errors, stages cut off at their `data-h`, demos that run, dark mode, and about 800px width.
5. Commit and push to `main`. The Vercel project deploys every push and runs `node build.cjs --check`, so it fails if step 2 was skipped.

## Other places that do not update on push

- **claude.ai artifact** "LiquidSpace Product Guides" (slug `ed513356-458a-40a2-ba21-3d6f3fac917b`, link https://claude.ai/artifact/WJgp89MVVwKU86qkZAF5ia). Republish only when asked, with publish_files from this folder: changed guides, `index.html`, `assets/*` and `assets/shots/*`. List the artifact's files first, and remove images that no longer exist.
- **Walkthrough films** are claude.ai Motion artifacts, linked from `guides.json` → `products[].video`. They are not in this repo. When a guide's screens or flows change, say which film is now out of date; edit it only when asked.

| Film | Link | Data slug |
|---|---|---|
| Workplace Manager | https://claude.ai/artifact/LqVqQiwhSqjyS1J97dB5Mr | a0a31b00-8a72-42fb-9eef-ecf7594a1559 |
| License Administrator | https://claude.ai/artifact/JvpMgL3bz2Xs7sjeyX5nDF | 912ef626-4289-40c8-8cce-879e5c3af3da |
| Transaction Manager | https://claude.ai/artifact/VPUPfTCnZBKKhfWsHL1efL | |
| Workplace Strategist | https://claude.ai/artifact/7aB1GNc6jcYxPf2fm3d8ZF | |
| Employee Portal & Marketplace | https://claude.ai/artifact/7fvshAL9M72GMH52ufhTbR | 36064bd7-799a-4eb8-8bd1-8c8ddcc894d4 |

For outside readers, the films can be exported as MP4s into `assets/films/` and the `video` links pointed there (see README).

## Content rules

- **This repo is public.** Use sample data only: the company is **Northwind Analytics**, with fictional people and venues. Never use real customer, employee or venue names, even ones seen in the live product or in source documents. Scan for them before committing.
- **Live product is read-only.** When checking how something works on liquidspace.com or in Workplace Manager, look only. Never book, save, invite, change settings or submit anything; those are real customer accounts.
- **Only describe released features.** Released: Team Connect, and the Workplace Strategist tools (Portfolio Compiler, Scenario Modeler, Hub Locator; older documents call this "Portfolio Manager, coming in Q1"). **Not released:** the Workplace Manager AI / Data Assistant ("Ask about this data" button and panel) is a future feature, so keep it out. When unsure whether something has shipped, ask.
- Name AI features generically, without model or vendor names.
- Figures in a guide must add up (for example, adoption = joined ÷ invited), and must match its methodology page where one exists.
- Plain, task-focused writing for the product's user.

## How a guide is built

Guides are single self-contained HTML files that follow one house style: recreated product screens in `<div class="stage" id="…" data-w="…" data-h="…">` built by inline JS (`app()`, `fit`/`mount`), numbered hotspot tours (`.hot`, `.tt`), tabbed galleries, a step-by-step demo player, an FAQ in `<details><summary>`, and a glossary. Copy patterns from an existing guide rather than inventing new ones.

- Page styling (colors, type, spacing, buttons, header, footer) follows the **LiquidSpace Website Style Sheet**: https://claude.ai/artifact/RQxuWpKuTtaipgHjorFCtr. Use its tokens (Deep Sea `#00293a`, Ocean Blue `#00609c`, Arctic Blue `#a1ded2`, Sky `#e7eff4`, the neutrals) and its type scale. The recreated product screens (`.ui`) are the exception: they copy the real product, not the website. Dark mode is ours; keep it.
- Give every h2/h3 section an `id`. Search indexes headings and links to the nearest id.
- Keep existing ids stable, because other guides and the home page link to them (for example `workplace-manager-user-guide.html#integrations`).
- Don't add the `ls-guide` meta, `assets/ls-brand.css` or the `search-index.js`/`ls-brand.js` script tags. `build.cjs` adds them.
- `page.html#ls-shot=<stage id>` shows a single screen; `capture.cjs` uses it for the home-page images.

## Adding a product or guide

Add the HTML file, add a `guides` entry (and a `products` entry with highlights and `shots`) to `guides.json`, then run `node build.cjs` and `node capture.cjs`. The home page, search and header pick it up automatically.
