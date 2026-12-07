---
title: "Rebuilding a Business Website with Claude Code and Matt Pocock's Skills"
description: 'Claude and I replaced a 2017 Grav CMS site on Strato with a static Astro site on netcup.'
date: 2026-12-07
tags: ['astro', 'claude-code', 'ai', 'web', 'hosting']
draft: false
---

In 2017 I built the website for [Reinecke Baumschulen](https://reinecke-baumschulen.de/).
I used [Grav](https://getgrav.org/), a flat-file CMS on PHP,
The website before that was hosted at Strato (awful looking homepage builder btw).
So I simply hosted the Grav site at Strato as well.
Then I did what everybody does with a small business website: nothing.
The last real content change was in 2020, and the git history after that is mostly a plugin called GitSync committing plugin updates as "Automatic Commit".

By 2026 the site had aged badly.
It ran on PHP 8.0, which is end of life (and Strato started charging extra fees for running the legacy PHP version).
Also PHP took some hits due to security vulnerabilities lately.
I hope you heard of [PHP2Shell](https://en.wikipedia.org/wiki/PHP2Shell)...
Furthermore, the start page loaded 12.5 MB, because I had uploaded the photos straight from the camera at 4928×3264 pixels and the gallery alone was 62 MB.
In my defense, it was 2017.
It also loaded Google Fonts, a Google Maps embed, reCAPTCHA and a dead Universal Analytics ID before anyone agreed to anything, with a cookie banner that informed you about it and asked nothing.
Good old days, right?
Please don't hate me for that.
No structured data, no Open Graph tags, a public admin login, and `/home` served the same page as `/`.

And Strato charged 9 € a month for the privilege.
For a site that changes about once a year, that is a lot of money for running PHP.
So I rebuilt it as a static [Astro](https://astro.build/) site on netcup, which costs 2.69 € a month, and let GitHub Actions deploy it.

![Two bar charts. Start page on first load: 12.5 MB for the old Grav site on Strato, 0.78 MB for the new Astro site on netcup, 16 times smaller. Hosting per month: 9.00 euros at Strato, 2.69 euros for netcup Webhosting 1000, about 76 euros less per year.](/images/reinecke-before-after.svg)

The interesting part isn't Astro, though.
It's that I barely wrote any code.
Yeah I know, groundbreaking.
But it's 2026 and that's how we do things now.
Claude Code was my partner in crime, and I spent my time on the parts that need a human: deciding what to build and picking what it should look like.
Two of [Matt Pocock's skills](https://github.com/mattpocock/skills) made that work far better than I expected.

## Grilling first, code later

The repo was the Grav `user/` folder, so it started with Grav's whole folder structure and no docs at all.
First I ran `/setup-matt-pocock-skills`, which asks where issues should live and writes that down for the other skills.
I picked plain Markdown files under `.scratch/`, because a one-person project doesn't need GitHub Issues.

Then came `/grill-with-docs`.
It's an interview that doesn't stop until every branch of the plan is decided, and it writes the docs while it goes.
It asked about everything: which pages, which services the business actually offers, what happens to the old URLs, which photos go where, who edits content in the future, and which host.
It took about 45 minutes, which is a while for a website with six pages.
Some questions I had never thought about, like what to do with an old gallery section called "Blumen" (flowers) that isn't one of the product groups the business wants to present.
Those photos moved into a general gallery of the premises.
Short side note: How awesome is the fact that Claude was able to comprehend what is shown on the pictures and make decisions based on that visual information.
What a time to be alive.

The decision with the biggest impact was this one: no third-party services at all.
No Google Maps, no Google Fonts, no analytics, no contact form, no reCAPTCHA.
Under German privacy law that means no consent banner is needed, because there is nothing to consent to.
It also changed a lot of small decisions downstream.
The map on the contact page is now a static image, stitched once from 21 OpenStreetMap tiles by a small script, with a button that links to Google Maps.
Fonts are self-hosted.

Out of the session came a glossary in `CONTEXT.md`, two ADRs (Architecture Decision Records, one for "static Astro on netcup", one for "no third-party services") and a spec.
The glossary sounds like overkill for that website, but it earned its place.
The business-specific language has terms that are easy to mix up, and an agent will happily mix them up for you:

```md
**Gartenbonsai**:
A hardy tree trained in bonsai style to be planted in the garden.
The umbrella term; Japanbonsais are one kind of it.
_Avoid_: Niwaki, Outdoor-Bonsai

**Formgehölz**:
A woody plant clipped into a geometric shape such as a ball, spiral or Pon-Pon, often from Italy.
It is shaped, not bonsai-trained.
_Avoid_: Formschnittpflanze, Topiary
```

With that file in the repo, the texts Claude wrote stuck to the right words, and the nursery stayed a "Baumschule" instead of turning into a "Shop".
After that, Claude turned the conversation into a spec and 21 tickets, one Markdown file each, with "Blocked by" lines between them.
They covered the pages, SEO, the deploy and even the steps only I could do, like moving the domain away from Strato.
Then I worked through them with Claude, one ticket at a time, reading what it did and steering when it went somewhere I didn't want.
I know, this is not the fancy AI-agentic workflow some people currently praise.
But for me as a software engineer who knows how to write a website without AI, this approach worked perfectly.
I could focus on the parts where my expertise was truly needed, while Claude handled the repetitive and structured tasks.
Furthermore, it gave me the feeling that I was still in control of the code and most importantly, the security of the website.

## Three designs instead of one

This is the part I liked most.
If you ask an agent to "build the start page", it builds one start page.
Then you look at it and start the slow loop of "make the header smaller, no, not that small".
The other option is to design it all yourself first, which costs even more time.

Matt's `/prototype` skill does something else for UI questions.
It builds several very different variants on one throwaway route, and a floating bar at the bottom switches between them, with the choice kept in the URL.
For the start page that was `/prototype/start/?variant=A`, `B` and `C`, started with `npm run proto`, and the arrow keys flip through them.
It all goes on its own branch like `prototype/start-issue-03`, which is never merged.
Only the decision goes back into the main branch.

![The three start page prototypes side by side. A, Magazin: speciality photos and texts in alternating rows. B, Eine Spalte: a narrow single column with an opening hours strip under the hero. C, Bänder: two full-width speciality photo panels with text on the photos, a notice card overlapping the hero, and a dark green Tradition band. C is marked as chosen.](/images/reinecke-start-variants.webp)

I did this for the layout and for every real page: start, product range, services and contact.
Seeing three real versions with the real photos is a completely different thing from describing a design in words.
In five rounds I never picked A, which is the one Claude would most likely have built if I had just asked for "a start page".
And I could mix.
On the product range page I took variant C but moved the numbered index from B to the top.
On the contact page I took B's full-width map and C's single opening hours tile.
Each of those choices took a few minutes.

## The standard stuff, briefly

The rest is a normal static site, so I'll keep it short.
Photos go through `astro:assets` and come out as AVIF with a WebP fallback, in responsive sizes.
All business facts (address, phone numbers, seasonal opening hours) live in one `business.ts`, and the footer, the contact page and the JSON-LD `GardenStore` markup all read from it.
An `.htaccess` file handles the 301 redirects from the old Grav URLs, including the percent-encoded umlaut versions like `/impressionen/b%C3%A4ume`, because Apache sees those as different paths.

One detail cost a bit of thinking.
The `.htaccess` sends a Content Security Policy that only allows `'self'`, so inline styles and scripts are blocked.
Astro likes to inline small CSS files and small scripts, which would break the page as soon as the header is live.
Two lines in the config stop that:

```js
export default defineConfig({
  site: 'https://reinecke-baumschulen.de',
  output: 'static',
  build: { inlineStylesheets: 'never' },
  vite: { build: { assetsInlineLimit: 0 } },
  integrations: [sitemap()],
});
```

The deploy is a GitHub Actions workflow that runs on every push to `master`.
The plan was `rsync --delete` over SSH, but netcup's webspace has no `rsync`.
So the script streams the build as a tarball over SSH into a folder next to the live one and swaps them with two renames:

```sh
tar -xzf - -C "$p.new"
mv "$p" "$p.old"
mv "$p.new" "$p"
rm -rf "$p.old"
```

The gap between the two `mv` calls is a few milliseconds, and files that left the build disappear with the old folder.
The workflow also runs once a day.
The start page can show a short notice, like a holiday closure, with an end date, and the daily build is what removes it after that date without anyone touching the repo.

The first real run took over ten minutes, because a fresh runner re-encodes every photo into AVIF and WebP.
That's 518 encoded files, and I sat there watching the CI logs.
Caching `node_modules/.astro` between runs fixed it.
The one trap: the cache restore has to come after `npm ci`, because `npm ci` deletes `node_modules` and the cache with it.

## The result

After the domain moved to netcup, I ran Lighthouse on the live site.
Every real page scored 100 in Performance, Accessibility, Best Practices and SEO.
The start page now transfers 781 KB instead of 12.5 MB, and the network panel shows exactly one host on every page.

![The new start page of reinecke-baumschulen.de: a full-screen photo of an old olive tree in a wooden planter in front of the nursery greenhouse, with the heading "Ihr Spezialist für Gartenbonsais & Formgehölze".](/images/reinecke-new-start.webp)

## What it actually cost me

From the first commit to the live site took ten days.
Most of those days I didn't touch it.
My own time was the 45 minute grilling session, a few minutes per page to pick a design, reading the texts, and the admin work that no agent can do for me, like getting the auth code from Strato and adding secrets to GitHub.
Building this by hand would have taken me several weekends, and I would have cut corners on the parts that are boring to do well, like testing every redirect or writing a German alt text for every photo.

I don't think that means anybody can now build this with a single prompt.
The agent did the typing, but I knew what to ask for and how to ensure it was done correctly.
I knew that old URLs need redirects or the search ranking is lost, that umlauts in URLs come percent-encoded, that a strict CSP will fight the framework, and what "done" should mean before it started, down to "every old URL answers 301, checked with `curl -I`".
The skills helped me put all of that into words before any code existed, and the agent was fast enough that changing my mind was cheap.
For an experienced engineer, that combination makes you a lot faster.
A small site I would have put off for years got done in a week and a half, mostly while I was doing other things.
