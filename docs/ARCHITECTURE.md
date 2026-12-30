# How this site is built

The portfolio is deliberately a **single static HTML file**
(`public/index.html`, ~480 KB) deployed as Cloudflare Workers static
assets. No build step, no framework, no bundler — what is in the repo is
exactly what ships.

## Why single-file

- **Zero build, zero breakage.** Edit, deploy with `wrangler deploy`, done.
  There is no dependency tree to rot.
- **One request for the page.** Images and the resume PDF are embedded as
  data URIs, so the page renders without extra asset requests. The trade
  is a larger HTML file (see Limitations).
- **Portable.** The same file works on any static host; Cloudflare is just
  where it currently lives.

## Page structure

Sections are marked with HTML comments in the file, in order:

1. **Loader** — percentage counter and curtain reveal; a safety timeout
   force-shows the page if a CDN script fails, so visitors never stare at
   a blank screen.
2. **Hero** — typewriter role line, magnetic buttons, resume download
   (embedded PDF).
3. **Marquee** — scrolling strip.
4. **About / Bio & Map** — Maharashtra map with city labels and a pin on
   Pune.
5. **Life Chronometer** — live age counter (years → seconds), updated
   every second in vanilla JS.
6. **Works** — horizontal-scroll project panels (GSAP ScrollTrigger pins
   the section and translates the track): RAG Pipeline, LLM Gateway,
   Swarify, Pharma Nexus, NFC patent applications.
7. **Skills Timeline** — scroll-progress line with backend / AI / cloud
   entries.
8. **Certifications** — proof-of-learning cards.
9. **Contact** — GitHub, LinkedIn, email, WhatsApp, resume.

## Motion system

- **GSAP + ScrollTrigger** for entrance animations, the pinned horizontal
  Works section and the timeline progress line.
- **Lenis** for smooth scrolling, synced to GSAP's ticker so scroll-driven
  animations stay in step.
- **Custom cursor + magnetic buttons** only on fine-pointer devices
  (`matchMedia('(pointer:fine)')`), so touch devices get normal behaviour.
- Anchor links route through Lenis when present and fall back to native
  smooth scroll.
- Styling is Tailwind (browser build) plus a small custom `<style>` block
  for the loader, cursor and marquee.

## Deployment

`wrangler.jsonc` points Workers static assets at `public/`. Deploy is one
command (`npx wrangler deploy`); the custom domain
[vishalchavhan.info](https://vishalchavhan.info) is attached in Cloudflare.

## Limitations / honest trade-offs

- Embedded images/PDF make the HTML ~480 KB and un-cacheable per asset;
  a multi-page or image-heavy site would split assets out instead.
- Tailwind's browser build compiles classes at runtime — convenient for a
  single file, slower than a prebuilt stylesheet.
- Content is hand-edited HTML; updating projects means editing markup,
  not a CMS. Fine for one person's portfolio, wrong for a team site.
- Animation libraries load from CDNs; the safety timeout covers total
  failure, but a slow CDN delays the full motion experience.
