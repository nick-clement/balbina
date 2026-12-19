# Balbina Garza Delgado: website

Astro static site for www.balbinagarzapsychotherapy.com. Content lives in plain files, so there is
no database and no CMS to maintain.

## Run it

    npm install
    npm run dev      # local preview
    npm run build    # builds to dist/

## Where things live

| To change | Edit |
| --- | --- |
| Phone, email, address, hours, fees note, Cal.com link | `src/data/site.ts` |
| FAQ questions and answers (also feeds the FAQ structured data) | `src/data/faqs.ts` |
| A service page | `src/content/services/*.md` |
| A "what I help with" page | `src/content/concerns/*.md` |
| Add a journal article | new file in `src/content/journal/`, set `draft: false` |
| Home, About, First session, Contact, Spanish, Privacy copy | `src/pages/*.astro` |
| Colours, fonts, spacing | tokens at the top of `src/styles/global.css` |
| Response headers and caching | `public/_headers` |

The journal link, page and sitemap entry stay hidden until an article has `draft: false`.

## Hosting

Netlify (free plan), deploying the `main` branch. Build command `npm run build`, publish directory `dist`.
Every push to `main` goes live in a minute or two.

- URLs have no trailing slash (`/about`). The build outputs `about.html` style files so Netlify
  serves them without redirecting to `/about/`. Keep `build.format: 'file'` in `astro.config.mjs`.
- The canonical domain is `www`. DNS is at Wix: `www` is a CNAME to `balbinagarza.netlify.app`,
  and the bare domain has an A record to Netlify's load balancer.
- The domain is registered at Wix. Do not close the Wix account.

## Booking

The free 15-minute call is a Cal.com inline embed on `/contact#book`. The event slug in Cal.com must
match `calLink` in `src/data/site.ts`.

## Later

- Area pages (Keynsham, Bradford on Avon and so on), only where she genuinely sees families.
- Journal: "Child psychotherapist, counsellor or CAMHS?" is a draft in `src/content/journal/`.
- A CMS (Keystatic), if she wants to edit pages herself.
