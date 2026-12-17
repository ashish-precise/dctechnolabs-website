# December 2026 SEO Plan: Execution Tracker

Source: `docs/DC_Technolabs_Dec_2026_SEO_Plan.xlsx` from the SEO team (GSC export Dec 9, 2026).
The sheet's titles, meta descriptions, H1s and "What to include" notes are the brief for each task. Use them as written unless a house rule in CLAUDE.md overrides them (em dash ban, meta under 160 chars, trailing slashes, etc.).

**How this works:** type `/next` to run the first task marked `To do`. When it finishes, its status here becomes `Done` and Claude announces the following task's priority and recommended model so you can switch with `/model` before the next `/next`.

**Model key**
- **Opus 5.5**: tasks with real decisions in them: a new page type, avoiding keyword cannibalization across several pages, keeping prices consistent across the whole site.
- **Sonnet 5.5**: the default for writing pages and blogs that follow a pattern already on the site.
- **Haiku 5.5**: small mechanical edits such as adding links or checking redirects.

**How it was ranked:** pages already close to page 1 come first, since they bring clicks the fastest. Next come new pages with search demand already proven in GSC, then blogs that support them, then lower-impact fixes. Tasks that link to a new page are scheduled after that page exists.

**Every task ends with:** a passing `astro build`, sitemap.xml updated (new URLs plus lastmod on changed pages), a CLAUDE.md changelog entry, and a list for Ashish of URLs to request indexing for in GSC. Claude does not commit or push unless Ashish asks.

---

## Checks done against the live site (Dec 16, 2026)
- `/services/ppc/` already has FAQPage schema and portfolio cards, so the sheet's "add FAQ schema" is already done. The real work there is meta, a case study with numbers, and links.
- `/services/ecommerce/` currently uses the title "Ecommerce Website Development in Ahmedabad". The new Ahmedabad ecommerce page would compete with it head-on unless ecommerce.astro is turned into the global page in the same task.
- `vercel.json` already has `trailingSlash: true`, so `/free-website-audit` most likely redirects already. That task is probably just a check.
- Existing title suffix on the site is `| DC technolabs` (lowercase t). The sheet writes `DC Technolabs`. Keep the site's current suffix unless Ashish says otherwise.
- The office address in schema is Vatva (B-18, Sainik Society, Vinzol Road), which matches the sheet's note.

---

## Tasks (in execution order)

| # | Task | Priority | Criticality | Model | Status |
|---|---|---|---|---|---|
| 1 | Push /services/ppc/ to page 1 | High | High | Sonnet 5.5 | Done (Dec 16) |
| 2 | Upgrade /blog/google-ads-cost-india/ | High | High | Sonnet 5.5 | Done (Dec 16) |
| 3 | Upgrade /services/website-maintenance/ | High | High | Sonnet 5.5 | Done (Dec 16) |
| 4 | Quick link batch: dental + UI/UX + free-website-audit redirect check | High | Medium | Haiku 5.5 | Done (Dec 16) |
| 5 | NEW /locations/vadodara/ppc-services/ (sets the city+service template) | High | High | Opus 5.5 | Done |
| 6 | NEW /locations/vadodara/website-maintenance/ | High | High | Sonnet 5.5 | Done (Dec 16) |
| 7 | Upgrade /locations/vadodara/ hub | High | Medium | Sonnet 5.5 | Done (Dec 16) |
| 8 | NEW /locations/ahmedabad/website-development/ | High | High | Sonnet 5.5 | Done (Dec 16) |
| 9 | NEW blog /blog/website-maintenance-cost-india/ | High | Medium | Sonnet 5.5 | Done (Dec 16) |
| 10 | NEW /locations/ahmedabad/ecommerce-website-development/ + make /services/ecommerce/ global | Medium | High | Opus 5.5 | Done (Dec 16) |
| 11 | NEW blog /blog/ecommerce-website-cost-india/ | Medium | Medium | Sonnet 5.5 | Done (Dec 16) |
| 12 | NEW blog /blog/website-cost-vadodara/ | Medium | Medium | Sonnet 5.5 | Done (Dec 16) |
| 13 | NEW blog /blog/real-estate-digital-marketing-ahmedabad/ + upgrade /industries/real-estate/ | Medium | Medium | Sonnet 5.5 | Done (Dec 16) |
| 14 | NEW blog /blog/seo-for-doctors-clinics-ahmedabad/ | Medium | Medium | Sonnet 5.5 | Done (Dec 16) |
| 15 | /pricing/ real starting prices + FAQ schema | Medium | High | Opus 5.5 | Done (Dec 17) |
| 16 | /services/shopify/ + /services/shopify-theme-development/ proof | Medium | Low (blocked) | Sonnet 5.5 | Done (Dec 17, code part only) |
| 17 | /blog/digital-marketing-for-schools/ case study + fee table | Low | Low | Sonnet 5.5 | Done (Dec 17) |

---

## Task details

### 1. Push /services/ppc/ to page 1 (DONE Dec 16)
- **Result:** meta rewritten around the free ads account check (144 chars). Clinic and real estate cards now carry spend, timeframe and result. New FAQ "What do I get in the free PPC audit?" added to page and schema. The "Amplify Your PPC With" row now links to /blog/google-ads-cost-india/ (replaced the social media card to keep the 3 column grid even). Homepage already linked to /services/ppc/, so no change there. Still to link back to ppc: the blog itself (task 2) and the Vadodara PPC page (task 5).
- **Why first:** 2,612 impressions, position 21 (was 53), 0 clicks. "ppc management company in ahmedabad" sits at 12.6. Gets the most from the least effort.
- **Model reason:** Sonnet. It edits a page that already follows the standard pattern. Writing the case study with numbers needs good copy, but no structural decisions.
- **Do:** rewrite the meta description around a clear offer (free ads account check), keyword first, under 160 chars. Make sure one portfolio/case card has concrete PPC numbers (CPL before/after, leads/month, spend). FAQPage schema already exists, so only extend it if a new FAQ is added. Add a link to /blog/google-ads-cost-india/. Add a link to ppc from the homepage (index.astro). The link from the Vadodara PPC page is added in task 5.
- **Files:** `src/pages/services/ppc.astro`, `src/pages/index.astro`

### 2. Upgrade /blog/google-ads-cost-india/ (DONE Dec 16)
- **Result:** price table added right after the intro (daily budget, CPC by industry, management fee). Two new FAQs (CPC by industry, Google Ads package cost) in page and schema. Two contextual links to /services/ppc/. dateModified 2026-12-16. **Open question for Ashish:** the blog quotes market agency fees of Rs 8,000 to 25,000 while /services/ppc/ says management starts at Rs 35,000. The new link paragraph states Rs 35,000 includes landing pages and reporting. Task 15 (/pricing/) must settle one set of numbers.
- **Why:** 2,094 impressions at position 14.7 within weeks of publishing.
- **Model reason:** Sonnet. Blog edit using the existing BlogPosting + FAQPage pattern.
- **Do:** a price table near the top (daily budget, CPC by industry, management fee). Two new FAQs for "google ads cost per click in india" and "google ads package in india", in both the visible FAQ and the schema. Contextual link to /services/ppc/. Update dateModified.
- **Files:** `src/pages/blog/google-ads-cost-india.astro`

### 3. Upgrade /services/website-maintenance/ (DONE Dec 16)
- **PRICES SET (use these on tasks 6, 9, 15):** Basic Rs 8,000/month (1 hr edits, 48 hr response, weekly backups), Standard Rs 15,000/month (3 hrs, 24 hr response, daily backups, staging), Priority Rs 25,000/month (6 hrs, 4 hr emergency response, monthly strategy call). One time onboarding Rs 3,000. Extra hours Rs 2,000/hour. Month to month with 30 days notice, or annual AMC at the same monthly price. Plans are named Basic, Standard, Priority on the site (the sheet says Pro, we kept Priority).
- **Result:** the plan cards already existed, so no new table. Title and meta now say "Website Maintenance and AMC Support Packages" (meta 137 chars). Plans section retitled with the words support package and AMC. The Monthly Health Reports feature card was replaced with "Remote Support for Any City" (health report is still in deliverables), process step 4 is now Remote Support On Demand, and two new FAQs cover AMC and remote support for Vadodara (10 FAQs now). Schema upgraded to Service + FAQPage built from the FAQ list, areaServed now includes Vadodara, Surat and Gandhinagar.
- **Why:** position 15.7 and backs up the Baroda maintenance calls. Tasks 6 and 9 link here.
- **Model reason:** Sonnet.
- **Do:** a plan table with monthly prices (Basic/Standard/Pro: hours, response time). Use the words "support package" and "AMC" naturally. Add a section on remote support for Vadodara and other cities. The prices set here become the reference for tasks 6, 9 and 15, so record them in this file when done.
- **Files:** `src/pages/services/website-maintenance.astro`

### 4. Quick link batch (DONE Dec 16)
- **Result:** free-website-audit needed no change. Live check: `/free-website-audit` returns 308 to `/free-website-audit/`, canonical and sitemap already use the slash. UI/UX links added: homepage services grid (swapped out the Social Media card to keep 8 cards in the 4 column grid; Social Media is still linked from the services hub and footer), /services/web-design/ related row (swapped out the E-commerce card to keep 3 cards; E-commerce is still linked from the homepage and footer), /portfolio/ footer Services list. Dental link: the industry layout had no link slot, so IndustryPageLayout gained an optional `relatedIndustry` prop shown under the FAQ. Only healthcare passes it; the other 14 industry pages are unchanged.
- **Reuse this for later tasks:** pass `relatedIndustry={{ href, title, desc }}` to any industry page to add a cross-link under its FAQ.
- **Flag for Ashish:** the homepage and web-design swaps are a judgement call. Revert if you'd rather have 9 cards and accept the empty slot, or drop a different card.
- **Why:** dental has 0 impressions and UI/UX has 3. Both are orphan-ish new pages.
- **Model reason:** Haiku. Only adding links and checking a redirect.
- **Do:** link /industries/dental/ from /industries/healthcare/. Link /services/ui-ux-design/ from the homepage services section, /services/web-design/ and /portfolio/. Check whether `/free-website-audit` 301s to `/free-website-audit/` (vercel.json trailingSlash is already true) and that the canonical has the slash. Fix it only if it is broken.
- **Ashish (manual):** request indexing in GSC for /industries/dental/ and /services/ui-ux-design/.

### 5. NEW /locations/vadodara/ppc-services/ (DONE Dec 16)
- **Why:** about 330 impressions/month for Vadodara PPC queries with no page targeting them (best query at position 17.5).
- **Model reason:** Opus. This is the first city+service page on the site. It needs a decision on layout (reuse ServicePageLayout vs NeighborhoodPageLayout vs a new layout). The URL sits under /locations/vadodara/ next to the neighborhood pages, so the 10+ sections, form-in-hero, schema and breadcrumbs must all be right. Tasks 6, 8 and 10 copy whatever this task decides.
- **Do:** follow the sheet's brief. Service + FAQPage schema. Link to /services/ppc/ and /blog/google-ads-cost-india/. Add links back from /services/ppc/ and the blog. Add to sitemap. Record the chosen template here for later tasks.
- **Result:** built `src/pages/locations/vadodara/ppc-services.astro`. Title, meta (144 chars) and H1 from the sheet. 12 sections, Service + FAQPage + BreadcrumbList schema, 6 FAQs, 3 Vadodara case studies (Makarpura GIDC manufacturer is the lead one with numbers), fees match /services/ppc/ (Rs 35,000 / 60,000 / 1,20,000 a month, ad spend paid to Google or Meta directly). Linked from /services/ppc/ and /blog/google-ads-cost-india/. Link from /locations/vadodara/ is left for task 7 (hub upgrade).
- **TEMPLATE FOR TASKS 6, 8 AND 10 (city+service pages):** use `ServicePageLayout` (it already has hero form, SalesHub form class, CookieBanner, footer, 12 sections). Copy `locations/vadodara/ppc-services.astro`:
  - File at `src/pages/locations/<city>/<service>.astro`, imports use `../../../layouts/ServicePageLayout.astro`.
  - Define `const canonical`, then `faqItems`, then `schemaJson` as an `@graph` of Service (areaServed the one city), FAQPage built from `faqItems.map(...)`, and BreadcrumbList (Home, Locations, City, Page).
  - Pass the new optional `breadcrumbs` prop: `[{label:"Home",href:"/"},{label:"Locations",href:"/locations/"},{label:"<City>",href:"/locations/<city>/"},{label:"<Page>"}]`.
  - Related row (3 cards): the matching /services/ page, the matching blog post, the city hub.
  - On the matching /services/ page, pass the new optional `locationLinks` prop, e.g. `locationLinks={[{ label: "PPC Company in Vadodara", href: "/locations/vadodara/ppc-services/" }]}`. It renders a "Local pages:" line under the related grid. Append to the array if the service page already has one.
  - Sitemap: priority 0.8, changefreq monthly.
  - Write fresh copy per city (local areas, industries, case studies). Do not reuse sentences from the /services/ page.

### 6. NEW /locations/vadodara/website-maintenance/ (DONE Dec 16)
- **Model reason:** Sonnet. Follows the template set in task 5.
- **Do:** follow the sheet's brief. Use the plan prices from task 3. Use both "Baroda" and "Vadodara". Link from /services/website-maintenance/ and the footer. The link to /blog/website-maintenance-cost-india/ is added in task 9.
- **Result:** built `src/pages/locations/vadodara/website-maintenance.astro` from the task 5 template. Title and meta (144 chars) from the sheet, H1 "Website Maintenance and Support Plans in Vadodara". Uses Baroda and Vadodara both. Plans Basic Rs 8,000 / Standard Rs 15,000 / Priority Rs 25,000 with hours and response times as set in task 3, onboarding Rs 3,000, extra hours Rs 2,000, AMC at the same monthly price. 6 FAQs, 3 Vadodara cases. Linked from /services/website-maintenance/ (`locationLinks`) and the ServicePageLayout footer Locations column ("Vadodara Maintenance"). Link from /locations/vadodara/ is left for task 7.
- **TASK 9 MUST DO:** the page does NOT link to /blog/website-maintenance-cost-india/ yet because it did not exist. When task 9 builds the blog, add that link here (replace or add to the related row) and add a link back from the blog to this page.

### 7. Upgrade /locations/vadodara/ (DONE Dec 16)
- **Why:** 602 impressions, 0 clicks. Google already shows it, but nobody clicks.
- **Model reason:** Sonnet.
- **Do:** a services block linking to the two new Vadodara pages. A Vadodara client example. A meta description that leads with a clear offer.

### 8. NEW /locations/ahmedabad/website-development/ (DONE Dec 16)
- **Why:** inbound call plus the GBP query "business website designer ahmedabad". /services/web-development/ sits at 31 and targets every market.
- **Model reason:** Sonnet, using the task 5 template. Check /services/web-development/'s title first so the two pages don't compete.
- **Do:** follow the sheet's brief (Vatva office and map, 3 Ahmedabad portfolio projects, 6 FAQs). Links from the homepage, /locations/ahmedabad/, /services/web-development/ and /blog/website-cost-ahmedabad-2025/.
- **Done:** page built on ServicePageLayout (task 5 template), title "Website Development Company in Ahmedabad | DC technolabs", meta 142 chars, 6 FAQs, 3 portfolio cards (LifeCare Clinic, FreshBasket, CRONA Group, from the real /portfolio/ case studies). Prices match /services/web-design/ and the cost blog: Starter ₹25,000, Professional ₹50,000, Enterprise ₹1,00,000+; payment 40/40/20. Differs from /services/web-development/ (web apps, from ₹50,000), which links to it via `locationLinks`. Links in: homepage service area section, /locations/ahmedabad/ (new `localServices` block), the cost blog's pricing paragraph. Office address is in FAQ 5 and schema (no map on ServicePageLayout).
- **Later tasks:** Task 10 (Ahmedabad ecommerce) and Task 15 (/pricing/) must keep the ₹25,000 / ₹50,000 / ₹1,00,000 website tiers. The Ahmedabad page now has two `localServices` cards; add the ecommerce page as a third only if the grid is kept even (swap, or add a CTA tile).

### 9. NEW blog /blog/website-maintenance-cost-india/ (DONE Dec 16)
- **Model reason:** Sonnet. Standard blog template.
- **Do:** follow the sheet's brief. Prices must match task 3. Add a card to the blog index. Link to the Vadodara maintenance page.
- **Done notes:** Blog live with prices matching task 3. Card added to blog index (page 1 now 13 cards). Vadodara maintenance page links back via new `locationLinksLabel` prop on ServicePageLayout. Later tasks can reuse `locationLinksLabel` to link blogs from service pages.

### 10. NEW /locations/ahmedabad/ecommerce-website-development/ and make /services/ecommerce/ global (DONE)
- **Model reason:** Opus. Three pages (ecommerce, shopify, the new page) currently overlap on "ecommerce Ahmedabad". Retitling ecommerce.astro as global without losing its existing rankings, and keeping headings different across the pages, is a cannibalization problem that needs judgment.
- **Do:** retitle and rework /services/ecommerce/ as the global page. Build the Ahmedabad page per the sheet (FreshBasket and Gujarat Gems case studies). Cross-link the pages.
- **Done notes:** New page uses ServicePageLayout with two new optional props, `comparisonHeaders` and `comparisonStartingLabel`, so section 6 can compare platforms (Shopify / WooCommerce / Custom) instead of providers. Reuse them on any page that needs a platform table. /services/ecommerce/ now targets "ecommerce website development services" for India and abroad; its schema FAQ is generated from `faqItems` and links to the Ahmedabad page via `locationLinks`; /services/shopify/ links there too. /locations/ahmedabad/ got two more `localServices` cards (ecommerce plus a free website audit CTA, keeping the 2 column grid even). Store prices used: ₹50,000 / ₹1,25,000 / ₹3,00,000+; platform builds from ₹35,000 (Shopify), ₹50,000 (WooCommerce), ₹3,00,000 (custom). **For task 15:** these conflict with the cost blog (₹45,000 to ₹1,50,000) and the WordPress custom tier (₹1,00,000). **For task 11:** the Ahmedabad page does not link to /blog/ecommerce-website-cost-india/ yet because the post does not exist; add it to that page's `relatedServices` (or a `locationLinks` line with `locationLinksLabel="Pricing guide:"`) when the blog is built.

### 11. NEW blog /blog/ecommerce-website-cost-india/ (DONE)
- **Model reason:** Sonnet.
- **Do:** follow the sheet's brief. It must not repeat the existing `ecommerce-for-indian-businesses-2026` post, so check that post first and link the two to each other. Links to the task 10 page and /services/shopify/.
- **Done notes:** Blog live (about 1,550 words, 6 FAQs, category ecommerce, page 1 of the blog index is now 14 cards). Prices: Starter Rs 50,000 / Business Rs 1,25,000 / Custom Rs 3,00,000+, Shopify from Rs 35,000, WooCommerce from Rs 50,000. Market ranges quoted in the table (Shopify Rs 25,000 to 2,00,000, WooCommerce Rs 30,000 to 1,50,000) and yearly running costs are estimates; **task 15** should align /pricing/ with these. The Ahmedabad ecommerce page links back via `locationLinksLabel="Pricing guide:"`, and the ecommerce guide post links to the new post. **Page 1 of blog/index.astro now holds 14 cards vs 9 per page elsewhere; if Ashish wants even pages, rebalance data-page values (tasks 12 to 14 will add more).**

### 12. NEW blog /blog/website-cost-vadodara/ (DONE)
- **Model reason:** Sonnet. Use different examples and business types from website-cost-ahmedabad-2025 so it isn't a near copy.
- **Done notes:** Blog live (about 1,500 words, 6 FAQs, category web-design). Ranges by business type: shops Rs 15,000 to 40,000, clinics 30,000 to 80,000, schools 35,000 to 90,000, manufacturers 50,000 to 1,50,000, online stores 50,000 to 1,50,000, portals 1,00,000+; own packages from Rs 25,000. These are slightly lower at the bottom than the Ahmedabad blog's tiers, so **task 15** should check /pricing/ against them. Linked from /locations/vadodara/ (`localServices` now 4 cards, with a free audit card to keep the grid even) and from the Vadodara maintenance page via a second `locationLinks` entry. **Blog index page 1 now holds 15 cards vs 9 and 7 on the other pages; tasks 13 and 14 add more, so rebalance `data-page` values if Ashish agrees.**

### 13. NEW blog /blog/real-estate-digital-marketing-ahmedabad/ + upgrade /industries/real-estate/ (DONE)
- **Why:** 35 real estate queries at positions 11 to 18 with 0 clicks. The industry page has 841 impressions at 14.5.
- **Model reason:** Sonnet.
- **Do:** write the blog per the sheet, linking BuildRight Infra. On the industry page, add a case study, ad budget ranges and a link to the blog.
- **Done notes:** Blog live (about 1,500 words, 6 FAQs, category marketing, blog index page 1 now 16 cards vs 9 elsewhere; rebalance data-page if Ashish wants even pages). Ad spend ranges in the blog: Rs 30,000 to 60,000 (small), 60,000 to 1,50,000 (mid), 1,50,000 to 4,00,000 (large) a month, enquiry Rs 200 to 800, site visit Rs 2,500 to 6,000. Industry page already had the SG Highway case study, so it got 2 budget FAQs (page and schema) plus links to the blog and /portfolio/buildright-infra/ via `relatedIndustry.more`. **Task 15:** the real estate page pricing tiers (Rs 18,000 / 32,000 / 55,000 a month) conflict with PPC management from Rs 35,000 a month used elsewhere; reconcile them.

### 14. NEW blog /blog/seo-for-doctors-clinics-ahmedabad/ (DONE)
- **Model reason:** Sonnet.
- **Do:** follow the sheet's brief. Link /industries/dental/, /industries/healthcare/ and /portfolio/lifecare-clinic/. Keep the medical ad rules accurate.
- **Done notes:** blog built, card on blog index page 1 (now 17 cards vs 9 and 7, rebalance later), healthcare and dental link back. LifeCare text on `/industries/healthcare/` ("no website, no Google My Business listing") contradicts the portfolio case study (12 years, 2018 website, 40 to 127 appointments); flagged to Ashish, not changed. Dental tiers (₹12,000, ₹22,000, ₹38,000 a month) and real estate tiers still conflict with PPC/SEO prices: handle in task 15.

### 15. /pricing/ real starting prices + FAQ (DONE)
- **Model reason:** Opus. Every "from Rs X" figure on service pages, location pages and blogs has to agree with the pricing page. That means checking prices across the whole site, which is where cheaper models miss mismatches.
- **Do:** show starting prices for website, maintenance, SEO and PPC that match the rest of the site. Add a visible FAQ + FAQPage schema.
- **Done notes:** price standard for all later tasks: website from Rs 25,000 (Rs 50,000 Professional, Rs 1,00,000+ custom), store from Rs 50,000, Shopify from Rs 35,000, maintenance from Rs 8,000 a month (+ Rs 3,000 onboarding), SEO from Rs 30,000 a month (Local SEO Rs 25,000), PPC management from Rs 35,000 a month. Pricing FAQ now drives a FAQPage schema from `faqItems`. Open price conflicts waiting on Ashish: industry page tiers, a handful of neighborhood page prices, and `/services/google-ads/` top tier Rs 90,000 vs Rs 1,20,000 on /services/ppc/ (full list in CLAUDE.md entry 37). Task 17 (schools blog fee table) should quote these prices.

### 16. Shopify pages: proof, not text
- **Model reason:** Sonnet for the code part.
- **Blocked on Ashish:** real store screenshots, whether DCTechnoLabs is a Shopify Partner (never show a badge you don't have), and backlinks, which happen off-site. Only the case-study sections can be built without that input.

**Done notes (Dec 17):** `PortfolioCard` now takes optional `href` and `linkLabel`. Real Gujarat Gems case study linked from both Shopify pages. Still needs from Ashish: screenshots, Shopify Partner status, backlinks.

### 17. /blog/digital-marketing-for-schools/
- **Model reason:** Sonnet.
- **Do:** add an EduPro Academy case study block and a fee table for school campaigns.

---

## Not code: Ashish's routine (from the "Monthly Routine" tab)
Weekly: publish 1 blog (Mon), 1 GBP post linking the newest page (Tue), ask 2 real clients for reviews (Wed), 3 internal links to the newest page (Thu, Claude can do this), request indexing in GSC, max 10/day (Fri).
Monthly: export GSC (last 3 vs previous 3 months) and share it, improve queries at positions 8 to 20 first, 3 to 5 real backlinks, log every inbound call by city/service/source.
