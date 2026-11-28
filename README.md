[![Goran Mitić - I design, build and grow websites. One person. No handoffs.](og-image.png)](https://goranmitic.com)

# Goran Mitić

**Web & product builder** from Belgrade, Serbia - 25+ years on the web.
I take projects from first sketch to live site: UX/UI design, front-end and e-commerce, technical SEO + GEO, and AI automation. One person, no handoffs.

**→ [goranmitic.com](https://goranmitic.com)** · [LinkedIn](https://www.linkedin.com/in/goranmitic) · [Atomski studio](https://atomski.com) · [Geno](https://geno.spot)

## What I do

| | |
|---|---|
| **Design** | UX and UI in Figma, from wireframe to a reusable design system |
| **Build** | React / Next.js front-ends, Shopify and Magento stores, WordPress sites |
| **Get found** | Technical and programmatic SEO, GEO - visibility in AI search |
| **Automate** | AI workflows with Claude, Make, RAG and MCP |

## Recent work

- **[Apoteka24.com](https://apoteka24.com)** - pharmacy directory for Serbia, 4,000+ pages. Daily visits 25 → 300+ just 2 weeks after relaunch.
- **[Geno](https://geno.spot)** - my own AI image SaaS: image-to-prompt, prompt-to-image, editor, gallery, MCP server. Built end to end.
- **[Wooolen.com](https://wooolen.com)** - e-commerce moved from WordPress to Next.js, faster and more visible in search.
- **[Atomski AI assessment quiz](https://atomski.com)** - AI quiz that scores and segments every lead automatically.

Worked with Fiat, Babolat, Visma, Demilec USA and Pierre Arreda. Make Advanced certified. Featured author, Web Designer Magazine (UK).

**Got a project?** → [goranmitic.com/#contact](https://goranmitic.com/#contact)

---

## About this repo

Source of [goranmitic.com](https://goranmitic.com): a single static page, no framework, no build step. Hosted on classic Apache hosting.

- Neo-brutalist design, set in [IBM Plex Mono](https://github.com/IBM/plex) (self-hosted, SIL OFL 1.1)
- SEO / GEO: JSON-LD (`Person`, `ProfilePage`, `ItemList`), Open Graph, `robots.txt`, `sitemap.xml`, [`llms.txt`](https://goranmitic.com/llms.txt)
- `.htaccess`: HTTPS + non-www redirects, caching, compression, security headers, custom 404

```
index.html            the site
404.html              not-found page
404-waterpolo.html    animated 404, work in progress
fonts/                IBM Plex Mono (woff2)
llms.txt, robots.txt, sitemap.xml, humans.txt, .well-known/security.txt
```

© Goran Mitić. Code may be read for learning; please don't republish the site, its copy or its design as your own.
