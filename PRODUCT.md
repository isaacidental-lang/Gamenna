# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS/JS, no build step (user's explicit choice — matches the incumbent single-file site and the installed GSAP skill set). Deploy target: undecided, any static host (Netlify, Vercel, GitHub Pages, cPanel) — must not require a server or build pipeline.

## Users

Small and medium business owners/decision-makers across Brazil (evidence: energia solar, imobiliário, estética, alimentação, serviços profissionais are named verticals) who need marketing done for them end-to-end rather than in-house. They are evaluating whether to trust an agency with their brand and ad spend, often after trying and failing to get results from sporadic posting or an unmanaged ad account.

## Product Purpose

Gamenna is a marketing and communications agency (based in Indaiatuba/SP, serving clients remotely across Brazil) that runs a client's digital presence end-to-end: brand identity, content, paid traffic, creative production, websites/landing pages, and WhatsApp automation. Success for the client is a steady, measurable flow of leads/customers and a consistent brand; success for this website is convincing a visitor to request a proposal (WhatsApp or email).

## Positioning

Full-service but transparent and directly operated: ad accounts and profiles stay in the client's own name/ownership, pricing is diagnosis-based rather than a rigid package menu, and the client talks directly to whoever runs their account (no account-manager layer). Differentiator vs. typical local agencies: technical rigor (cost-per-lead discipline, monthly reporting) paired with an honest, non-hype tone and no forced-loyalty contracts.

## Operating Context

- Client engagement starts with an unpaid WhatsApp/email conversation, followed by a diagnosis, then a written proposal (scope, timeline, price) before onboarding and a deep briefing.
- Ongoing delivery includes monthly commented reporting in plain language.
- Ad spend is billed separately from the agency fee and stays in the client's own ad accounts.
- Business hours: Monday–Friday, 9h–18h. Contact channels: WhatsApp, email, Instagram.

## Capabilities and Constraints

Six service lines, all confirmed and must be preserved as content: gestão de tráfego pago (Meta Ads, Google Ads, remarketing, CPL), conteúdo e redes sociais, criativos e audiovisual, sites e landing pages, identidade visual e branding, automação e IA no WhatsApp. Four partnership tiers exist (Presença, Autoridade, Domínio, Legado) — all priced "sob consulta," no public pricing table. No CMS/backend: content is hand-authored in the HTML. No portfolio/case-study section exists yet in the source content — do not invent client names, logos, testimonials, or case studies; none were supplied.

## Brand Commitments

Confirmed and explicitly pinned by the user (liked as-is, do not replace):
- Name: Gamenna. Legal: Gamenna & Co.
- Palette: vinho `#571a1e` (primary/deep red-wine), cacau `#1e0b07` (near-black background), azul-aço `#91b2dd` (accent/steel blue), creme `#fdf6ee` (light/paper).
- Typography: Cormorant Garamond (serif, headings), a script signature face (Symphony, falls back to Pinyon Script) for the eyebrow/flourish lines, Helvetica Neue/Helvetica/Arial (sans, body/UI).
- Logo: a custom "GG" monogram (inline SVG symbol), currently also tiled as a faint background pattern.
- Contact: WhatsApp +55 19 98910-2152, contato@gamenna.co, @gamenna.co on Instagram. Address: Rua Vitoriano Salut, 241, Chácara Belvedere, Indaiatuba/SP, CEP 13.331-151.

## Evidence on Hand

The incumbent site (`index.html` before this redesign, preserved in git history) is real, user-approved copy for every section: hero, "o que costuma travar" (3 problem cards), 6 services, 4 pricing tiers, 4-step process, agency/about + 4 values, 7 FAQ entries, closing CTA, footer. No photography, video, or client logos were supplied at first — the redesign initially worked with typography, color, motion, and abstract/generative visuals in place of staged photos.

Real work samples arrived after the initial ship and now populate `III. Trabalhos`, at `midia/trabalhos/`: three finished video pieces (`reel-0812.mp4`, `reel-evelyn.mp4`, `reel-erro-mais-caro.mp4`) and two unedited behind-the-scenes clips (`bastidores-01.mp4`, `bastidores-02.mp4`). Captions on these were written generically by service category (direction/capture, recurring content, authored content) because the user did not confirm which specific client or campaign each belongs to — do not upgrade these to named-client claims without that confirmation. Four still images the user also referenced in the same message (a furniture retailer campaign, two dental/aesthetics clinic campaigns, and a brand-identity mood board) were shown inline in chat but never arrived as retrievable files, so they are not yet on disk or in the build; they still need to be resupplied as file attachments.

## Product Principles

- Keep the approved brand identity (palette, type, monogram) and every piece of approved copy; the problem is presentation, not substance.
- Presentation must read as a premium, self-assured creative agency (per references thelaunchcompany.cc, deadnorth.io, produx.design) — bold type-driven layouts, confident whitespace/negative space, scroll-driven motion — not a generic templated SaaS/AI-generated look.
- No fabricated proof: no invented client names, testimonials, logos, or numbers not already in the approved copy.
- Ship as dependency-light static HTML/CSS/JS (GSAP for motion) that works with zero build step on any static host.
- Direct, honest tone carries into the design: confident and crafted, not gimmicky or hype-driven.

## Accessibility & Inclusion

Preserve existing baseline: `prefers-reduced-motion` support, focus-visible states, semantic headings. No additional accessibility requirement was specified beyond keeping these.
