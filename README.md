# Vishal G. Chavhan — Portfolio

Personal portfolio of **Vishal Gajanan Chavhan**, backend / AI engineer based in Pune, India.
B.Sc. Computer Science (Indira College of Commerce and Science, Pune, 2026, CGPA 8.52/10).

**Live:** https://vishalchavhan.info

## What's inside

- Hero with loader, custom cursor and magnetic buttons
- About — Maharashtra map with city labels and a pin on Pune
- Life Chronometer — live age counter
- Works — horizontal scroll: [RAG Pipeline](https://rag-pipeline.vishalchavhan.info), [LLM Gateway](https://llm-gateway.vishalchavhan.info), [Swarify](https://swarify.vishalchavhan.info), [Pharma Nexus](https://pharma-nexus.vishalchavhan.info), NFC patent applications
- Skills & Expertise timeline — backend, AI engineering, cloud & tools
- Proof of Learning — certifications and education
- Contact — GitHub, LinkedIn, email, WhatsApp, downloadable resume

## Stack

HTML, CSS (Tailwind), JavaScript, GSAP + ScrollTrigger, Lenis smooth scroll, Remix Icons.
Deployed on Cloudflare Workers (static assets). Single-file build: images and the resume PDF are embedded in `public/index.html`, so the whole site ships as one HTML file.

## How it's built

Single static file (`public/index.html`) — no build step, no framework.
Sections (loader, hero, about/map, chronometer, horizontal-scroll works,
skills timeline, certifications, contact) are marked with HTML comments.
Motion is GSAP + ScrollTrigger with Lenis smooth scroll; images and the
resume PDF are embedded so the whole site ships as one file. Design
choices and trade-offs: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Limitations

Embedded assets make the HTML ~480 KB with no per-asset caching, Tailwind
compiles in the browser, and content updates mean editing markup by hand —
acceptable for a personal portfolio, not a team site.

## Run locally

```bash
npx wrangler dev
```

## Deploy

```bash
npx wrangler deploy
```

## Contact

- GitHub: https://github.com/vishal-chavhan-1
- LinkedIn: https://www.linkedin.com/in/Vishal-Chavhan-96215b348
- Email: Vishal4281720@gmail.com

## Licence

MIT — see [LICENSE](LICENSE).
