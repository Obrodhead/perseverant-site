# Roadmap

What's next for perseverantdigital.com. Claude: read this first, work from the top, and move items to Done with the date when finished.

## Sprint: December 29, 2026 to January 19, 2027 (15 leads, 5 warm conversations)
- [ ] Rework `/services/custom-tools/` into the page the Meta campaign lands on: "keep the way you work, fix the part that slows you down." Add a lead form (it has none) and labeled example fixes, no invented results
- [ ] Test every lead form before any ad spend

## Before sharing the site
- [ ] Submit one test lead per form type (guide, call, contact) and confirm the email arrives with form and page
- [ ] Add Owen's personal LinkedIn URL to `founder.sameAs` and the company LinkedIn page to `sameAs` in `src/site.config.ts`
- [ ] Add a booking link (`bookingUrl`) so "Book a call" buttons appear
- [ ] Confirm the founder name display ("Owen Brodhead") and remove its TODO
- [ ] Owen reviews the About page copy for voice
- [ ] Add shorter title tags (~60 chars) for the homepage, insights and industry pages; keep full question titles as H1s
- [ ] Strengthen the About title and the Contact meta description
- [ ] Finish Microsoft 365 email DNS records in Cloudflare (MX, SPF, autodiscover, DKIM) and update DMARC

## Launch
- [ ] GA4: mark `/thanks/` views as a key event, and `/guides/*` views too (guide forms redirect to the guide, not `/thanks/`). Filter out internal visits
- [ ] Verify the site in Google Search Console; submit `/sitemap-index.xml`
- [ ] Verify in Bing Webmaster Tools (feeds Copilot and other AI products); submit the sitemap
- [ ] Turn on Cloudflare Web Analytics (free, no cookie banner needed)
- [ ] Run Google's Rich Results Test on the home, a service, an industry and an article page
- [ ] Create a Google Business Profile for Perseverant Digital (service-area business) with matching name and description

## Content engine
- [ ] Owen reviews the draft `can-a-service-business-claim-its-listing-in-chatgpt.md` and confirms OpenAI's live help page still matches; then set `draft: false` and the publish date
- [ ] Next posts: what an Angi lead costs per booked job (worksheet); Ohio senior care ChatGPT citation study (after round 2); what a referral-site move-in costs a community; why staffing sites attract candidates, not employers
- [ ] Publish two question-led insights per month, rotating across the seven industries. Favor evergreen fundamentals that answer a question nobody has answered well; keep platform news (Google Ads, LSA changes) occasional and unfeatured
- [ ] Owen reviews the Nov 18 copy pass for voice: About opener, SEO page Search Essence section, Paid Social rewrite, stage 2 name ("Go where they are") and the five deepened industry pages
- [ ] Owen reviews the three stage names and one-line descriptions in `src/lib/stages.ts` for voice
- [ ] Add industry-by-service pages for the strongest combinations (for example "AI search visibility for law firms")
- [ ] Turn each podcast appearance and new idea into an insight that credits Search Essence Optimization
- [ ] Build a monthly check of how ChatGPT, Claude, Perplexity and Google AI Overviews answer target questions, and log results

## Later
- [ ] Guide PDFs: tighten page breaks (page 1 ends after the lede and some sections jump to the next page, leaving large gaps); likely `break-inside: avoid` on the short answer and tables
- [ ] Homepage rings: give each service its own ring segment (a faint orbit arc through the six dots, one segment per service) so hovering a service can darken "its" ring; needs a small markup change in `src/pages/index.astro`
- [ ] Consider showing a compact version of the rings art on mobile (currently desktop only)
- [ ] Validate the estate security niche: keyword volumes and CPCs (safe room, panic room, residential security assessment) for Palm Beach County; check the local pack and AI answers; talk to 5 local architects or estate managers
- [ ] Consider a second estate security market page (Greater Los Angeles: wildfire rebuild hardening)
- [ ] Move lead forms from Web3Forms to the CRM (or a Cloudflare Worker) once a CRM is chosen; keep the `form` and `page` fields
- [ ] Add an automated reply email that sends the guide link (Web3Forms autoresponder is a paid feature, or do it in the CRM)
- [ ] Owen reviews the six industry guides for voice; legal and healthcare guides reviewed before running ads to them
- [ ] Case studies once clients approve them (real results only)
- [ ] Add a short privacy page covering Google Analytics, the two path-tracking cookies and the Web3Forms form handling; link it in the footer
- [ ] Monthly path review: read `path`, `landing` and `source` on each lead email, and run a GA4 Path exploration from /services/* and /insights/*; fix the pages where visitors stall
- [ ] Send UTM tags on every LinkedIn, Meta and email link so `campaign` fills in on lead emails
- [ ] Owen reviews the Industrial services page (`src/content/industries/industrial-services.md`) for voice
- [ ] Owen reviews the industrial services guide and the plant-engineers insight for voice
- [ ] Redirect perseverent.com to perseverantdigital.com if it isn't refunded

## Done
- 2026-12-29: Authority pass. Removed or softened claims we can't back up across services, industries, About and insights (AI citation promises, unsourced "most businesses" lines, SEO timelines, implied Palm Beach client base). Corrected two footer quotes (Thoreau is from The Succession of Forest Trees, 1860; Aurelius 10.16 now matches Long). Corrected the "no client-side JavaScript" claim (Google Analytics is a script). Rewrote the cost-per-appointment insight with labeled example math and a source. Homepage meta description is now 152 characters; added a social share image; the Performance Max insight ends with the home improvement guide form
- 2026-11-18: Essence pass. Removed "a single client is worth a great deal" and "high-value" framing (About, AI search, SEO, llms.txt, insights index). SEO page gains a Search Essence Optimization section and FAQ (URL and title unchanged). Stage 2 renamed from "Meet them in the middle" to "Go where they are", so that phrase stays with Search Essence. Paid Social rewritten around grassroots first, paid media as the sharpener; dropped the unverifiable "patterns in top-performing campaigns" claim; added LinkedIn for B2B. Law, elective healthcare, home improvement, senior living and recruiting pages deepened with cited facts from docs/research/guide-spec.md. Insights get a `featured` flag; homepage shows evergreen posts first. `_headers` now sets UTF-8 on llms.txt, llms-full.txt and robots.txt (llms-full.txt was rendering the em dash as mojibake)
- 2026-10-23: Published insight: Is Google charging you for calls you never answered? (Local Services Ads missed-call billing since October 1, 2026: 20-second rule, voicemail counts, hours from Google Business Profile, 15-day follow-up window, 30-day automated credits, seven-step fix list; sources: Google Local Services Help, Search Engine Roundtable, PPC Land, TechWyse). Ends with the home improvement guide; links to the Performance Max and cost-per-appointment insights
- 2026-10-20: Lead path tracking at the edge: the Worker records landing page, source, UTM/ad click ids and recent pages in two first-party cookies and adds them as hidden fields to every lead form, so each lead email shows the path to the form (no client JavaScript)
- 2026-10-20: Insights without a `guide:` now end with an industry guide picker (short industry names linking to each guide offer) instead of only the generic contact banner; service sidebars use the same component
- 2026-10-20: Service page sidebars merge "Industries" and the guide list into one "Free guide for your industry" box: only the industries that use that service, each linking straight to its guide offer, instead of every guide title
- 2026-10-20: Industrial services guide published: "How to Win Planned Plant Work Before the Bid List Is Set" (worksheets: source tracker, outage calendar, prequalification checklist, engineer page checklist, touch schedule; branded PDF). Research and verified facts added to `docs/research/` (TREW/GlobalSpec 2026, 6sense 2025, ISNetworld, Siemens, LinkedIn)
- 2026-10-20: Published insight: How do plant engineers choose a repair contractor in 2026? Insights can now set `guide:` to end with that guide's offer and form (and a matching CTA band)
- 2026-10-20: Added a seventh industry, Industrial services (industrial repair, coatings and maintenance contractors; measured in booked site walkdowns; cites Siemens True Cost of Downtime 2024). New optional `group` field on industries; the industries page now shows a "Contractors" group (home improvement plus industrial services) above "More industries we serve". Industry lists updated in `site.config.ts` and About. Grid lines moved onto cells so short rows no longer leave gray blocks
- 2026-10-16: Guide PDFs now carry the current wordmark (Young Serif, "Digital" in muted green) beside the ring mark; Young Serif bundled for the PDF build (@fontsource/young-serif); paper grain and motion turned off in print
- 2026-10-16: Published insight: Google is moving Local Services Ads into Performance Max (what changes, who moves first, one campaign-level target CPA, responsiveness as a ranking factor, pre-migration checklist; sources: Google Ads Help, Google Local Services Help, PPC Land). Links to home improvement and law firms pages
- 2026-10-16: Visual personality pass (CSS only, copy and layout unchanged): Fibonacci motion tokens and spring easing; homepage rings as a cross-section (uneven, slightly eccentric years, earlywood bands, grow from the seed outward, warm light behind); cards and sections sprout on scroll (scroll-driven, gated behind reduced-motion and `@supports`, finished page by default); card lift with canopy shadows; root-like "Learn more" underline and stepping arrow; double-ring focus; ring glyphs on eyebrows and "How we work"; ring markers on stage numbers; one organic section divider; faint paper grain; footer as soil with deepened muted text; Thoreau and Aurelius quotes share a seed-and-ring-line style; breathing ring on the CTA button; `text-wrap: pretty`, `::selection`, `accent-color`. Lighthouse unchanged (100, CLS 0); inline CSS 3.98 KB → 5.71 KB gzipped
- 2026-10-16: Email signature updated to the new wordmark: hosted image at /email/wordmark.png (Young Serif rendered as PNG, since email clients ignore web fonts), text in Georgia
- 2026-10-16: New header wordmark: "Perseverant" in Young Serif with "Digital" in muted green (option 11 from the wordmark exploration); logo unchanged
- 2026-10-16: Services organized as one system in three stages (Be understood: AI search + SEO; Meet them in the middle: paid social + events; Follow through: automation + custom tools). Homepage rings dots are now links, one per service, ordered by stage around the arc. Homepage and /services/ group cards by stage; each service page shows "Where it fits" and a curated "Works with" list; llms.txt groups services by stage. Stage copy in `src/lib/stages.ts`; service files set `label`, `stage`, `pairsWith`
- 2026-10-16: Industries page intro rewritten: new H1 ("Careful decisions start with research", no longer duplicating the homepage H2) and a shorter paragraph without the partial industry list or the unsourced "research for weeks" claim
- 2026-10-16: Trailing-dot hostname (perseverantdigital.com.) now 301s to perseverantdigital.com via a small Worker (`worker/index.js`, runs before static assets); relative links had been keeping visitors on the dotted host
- 2026-10-15: Added Google Analytics tag (G-6RMHPXYY9K) to every page via the shared layout
- 2026-10-15: Published insight: Has your AI been letting you down lately? You're not alone (hallucinations, over-reliance, model collapse, and whether AI-written sites hurt AI visibility; 10 dated sources)
- 2026-10-15: Fixed large gaps on service, industry and article pages (prose rows were stretching to the sidebar's height)
- 2026-10-15: Homepage hero: new H1 ("Be understood before you're chosen") and growth-rings art with converging query lines (CSS/SVG only, desktop only, respects reduced motion)
- 2026-10-15: Added wrangler.jsonc (static assets from dist/) after newer wrangler versions began failing deploys without one
- 2026-10-15: Removed trailing periods from page H1s and made H1s 35% smaller
- 2026-10-15: Replaced the six service guides with one guide per industry, built on the question owners search (on industry pages; service pages link to them). Forms back to zero JavaScript. Old guide URLs redirect.
- 2026-10-15: Guides cut about 50%; every version downloadable as a branded PDF (`npm run pdfs`, files in public/downloads/, noindex via _headers)
- 2026-10-15: Guides now tailored by industry: the form sends each lead to the version for the industry they pick (/guides/{service}/{industry}/)
- 2026-10-15: Web3Forms access key added; lead forms live
- 2026-10-15: Six lead magnet guides, one per service page (`src/content/guides/`, served at /guides/{id}/, noindex), with a no-JS request form on each service page, a 25-minute exploration call form at the end of each guide, a contact page form and /thanks/. Every lead email names the form and page. Research in `docs/research/`.
- 2026-10-14: Site built and launched on perseverantdigital.com (Astro, Cloudflare, GitHub auto-deploy)
- 2026-10-14: Repositioned around five high-LTV niches; industries pages added
- 2026-10-14: Contact email set to connect@perseverantdigital.com
- 2026-10-14: About page rewritten around Search Essence Optimization; founder bio in schema and llms.txt
- 2026-10-14: Thoreau and Marcus Aurelius quotes paired to each page
- 2026-10-14: Added sixth industry, Estate security, plus a Palm Beach County local page (new `locations` collection at /industries/{industry}/{place}/)
- 2026-10-14: Drafted insight (unpublished, draft: true): Is HubSpot still worth it for a service business in 2026?
- 2026-10-14: New Growth rings logo in the header and as the favicon
- 2026-10-14: Removed the YouTube comment archive example from the Custom Tools service page
- 2026-10-14: Removed all GoHighLevel mentions from the site (Marketing Automation page now says CRM)
