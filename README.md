# Ahmed Anwar’s portfolio

Static Astro site deployed to GitHub Pages from `master`. The canonical domain is [ahmedanwarm.com](https://ahmedanwarm.com/). GitHub Pages redirects the configured `www` hostname to the apex.

## Development

Use Node.js 22.

```sh
npm ci
npm run dev
npm run build
npm run preview
```

The GitHub Actions workflow builds and publishes `dist/` on pushes to `master`. Verify the workflow and HTTPS before considering a deployment complete.

## Domain

Set `ahmedanwarm.com` as the Pages custom domain. In IONOS replace the old website addresses with four A records at `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`. Add a `www` CNAME to `ahmedanwarm.github.io`. Remove the old default AAAA record. If using IPv6, add `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153` and `2606:50c0:8003::153` as four new AAAA records. Keep the Sahra subdomain and iCloud Mail records in place. [GitHub Pages custom domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

## Google Search Console

The portfolio uses the URL-prefix property `https://ahmedanwarm.com/`. Keep Google's ownership verification file in `public/` so it is served from the site root. The sitemap is available at `https://ahmedanwarm.com/sitemap.xml`.

## Content

The layout follows commit `84cc6af`: a full-height portrait hero, centered typography, and a white navigation bar that becomes sticky on scroll. It runs on Astro and uses CSS for the sticky layout. The public career and project summary comes from Ahmed’s supplied CV, LinkedIn and direct updates. The current role title is shared by the hero, experience section and page metadata. Use title case for headings and short labels, and sentence case for body copy. Client projects are described by sector. The CV is kept out of the public repository. Selected Projects leads with client work. Sahra is a short entry with a link to its website under Personal Projects.

Dates use year ranges because the CV gives overlapping months for the 2018 transition. The navigation highlights only the current section, based on the visible area below the sticky bar. The last section remains active at the bottom of the page. The logo sits on the horizontal midpoint at every breakpoint. The original navigation logo loops continuously, follows the system’s reduced-motion preference and can be paused from the footer.
