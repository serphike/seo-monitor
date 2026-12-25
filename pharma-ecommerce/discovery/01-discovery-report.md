# Discovery report: pharmaceutical e-commerce platform

Research date: 25 December 2026. Reference site: https://www.ugogeneric.com/
Status: for review. No development has started.

Companion files in this folder:

- `product-catalogue-dataset.csv`: every product URL in the reference sitemap, with the fields the site publishes.
- `keyword-research.csv`: 71 keywords with volume, difficulty, CPC, intent and a provisional target URL.

## Update, 25 December 2026: client is a UGO Generic distributor

The client has stated that the business is an Indian distributor of UGO Generic and proposes the brand name "ugogenericmedicine". This has not been verified with documents. Consequences:

- **Decision 2 is answered.** The catalogue is the UGO Generic range supplied by KMHP Ventures / Zota Healthcare.
- **The name needs written consent from the brand owner.** Being a distributor does not by itself give the right to use "UGO Generic" in a business name or domain. Build does not start under this name until the distribution agreement or a letter from the brand owner permits it.
- **The site must say what it is.** Header, footer, about page and Organization schema identify the business as an authorised distributor under its own legal name, with its own licence numbers and address. It must not present itself as the manufacturer or as the official UGO Generic site.
- **Product content comes from the brand owner.** Product master data, pack images and descriptions should be supplied or approved by them, not taken from ugogeneric.com.
- **Channel conflict.** The brand owner already runs a B2B ordering platform and an app. Our territory, customer type and pricing rules need to be agreed with them so the two do not compete.

Decisions 1, 3, 4 and 5 remain open.

## Decisions needed before architecture can be finalised

The reference site turned out to be a different kind of business from the one the brief describes. These five answers change the architecture, the checkout and the legal model.

1. **B2B or B2C?** The reference site sells wholesale to licensed pharmacies only. The brief describes a consumer store. Which are we building, or both?
2. **Whose products?** Every product on the reference site is the operator's own label ("UGO Generic"). We cannot sell that label. Who is our manufacturer or supplier, and is the catalogue own-label or multi-brand?
3. **Licences held.** Which drug licences does the business hold (retail, wholesale, or none yet), in which state, and is there a registered pharmacist?
4. **Markets.** India only, or export as well? The keyword data below is India only.
5. **Prescription medicines.** Do we sell them online at launch, or launch with non-prescription and wellness products while the prescription workflow is cleared with counsel?

Until these are answered, the architecture in section D is a proposal with two branches marked.

## A. Competitor website audit

### What the site is

| Item | Finding (as published on the site) |
|---|---|
| Business model | B2B. Meta description: "the B2B platform for retail pharmacies across India". Prices described as wholesale. |
| Operator | "UGO Generic, a brand of KMHP Ventures Limited" (footer). The about page meta description says "a branded generic medicine initiative of Zota Healthcare Ltd."; the two statements differ. |
| Registration | Requires a drug licence upload, or an RMP registration certificate. Also Aadhaar and PAN. Food licence and GST are optional. Approval is manual. |
| Service area | "all across India", with unserviceable pin codes at the operator's discretion. No export statement. |
| Payment | Net banking, UPI, debit cards. The returns policy also mentions COD and wallets. |
| Dispatch | 24 hours from order, via third-party logistics. |
| Returns | 72-hour window; wrong, expired, near-expiry or damaged goods only. |
| Contact | One phone number and one email. No address, no licence number and no pharmacist name are displayed on the pages checked. |
| Disputes | Courts at Mumbai. Terms cite the Drugs and Cosmetics Act 1940, the 1945 Rules and the Drugs and Magic Remedies Act 1954. |
| Platform | Next.js (app router) on nginx. Images served from `media.zotahealthcare.com`. An Android app is linked. |

### Architecture

- 576 URLs in one sitemap: 10 static pages and 566 product pages.
- All products sit at `/products/{slug}`. There are no category, ingredient, brand or dosage-form URLs.
- Header navigation offers three filters (Medicines, Compositions, General Products) that do not have their own indexable pages.
- Listing page: one price slider, one discount slider, one sort control, and a flat list of every product.
- Cart redirects to sign-in (HTTP 302). Prices, stock and checkout are behind login, so I could not inspect them.

### Organic performance (Ubersuggest, 25 Dec 2026)

| Metric | Value |
|---|---|
| Domain authority | 3 |
| Estimated monthly organic traffic | 0 |
| Ranking keywords (US index) | 2, both brand terms at positions 80 and 82 |
| Backlinks / referring domains | 2,146 / 1,063 |

The reference site has almost no organic visibility. It is useful as a catalogue and positioning reference. It is not a model for SEO.

### UX and SEO problems found

1. **Product pages are empty in server HTML.** (Checked on six product pages.) The response contains the header, footer, title, meta description and JSON-LD. The product name, image, composition and description body render only in the browser. No `<h1>` is present on product, listing, search or register pages.
2. **Meaningless slugs.** 91 of 566 product URLs have a slug unrelated to the product name, many of them keyboard noise: `/products/sdfgw` is Febuxostat 40 mg Tablet and `/products/grf` is Itraconazole 100 mg Capsule. Others are misspelt molecule names (`thyroxinesodim`, `thyroinesodm`). These are distinct live products, so the URL carries no keyword and cannot be fixed without redirects.
3. **Slugs are inconsistent.** Some are hyphenated, some are run together (`metoprololsuccinate50mgertablet`), some carry SEO phrases (`azita-tablet-250mg-uses-alternative-brands`), and some describe a different product from the page (slug `metformin-2mg-15mg-500mg-sr-tablet`, page "Glimepiride 2mg + Pioglitazone 15mg + Metformin HCL 500mg").
4. **Product schema is incomplete.** No `offers`, so no price or availability. `activeIngredient` is not a property of `Product`, and it often just repeats the product name. Brand is always "UGO Generic".
5. **Medical claims in metadata.** Descriptions state indications and name third-party brands ("Available under brands like Micardis and Telma. Shop now!"). No author, reviewer or source is shown.
6. **Policy pages share one title** ("Policy Details") and one meta description ("UGO Generic Health app").
7. **Utility pages are indexable**: `/search` and `/register` are in the sitemap with `index, follow`.
8. **No caching.** HTML is sent with `private, no-cache, no-store`. Time to first byte was 1.0 to 1.3 seconds from this location on every page.
9. **Heavy JavaScript.** The homepage references 37 script files totalling about 310 KB compressed, for a page whose visible text is a header and footer.
10. **Thin trust layer.** No physical address, licence numbers, pharmacist details, FAQ, contact page or educational content.

Not inspected: logged-in pricing, cart, checkout, account area, filters in use, mobile rendering in a real browser, and Core Web Vitals field data.

## B. Product catalogue and taxonomy assessment

`product-catalogue-dataset.csv` holds one row per sitemap product URL.

All 566 product pages returned HTTP 200 and were captured.

| Measure | Count |
|---|---|
| Product URLs | 566 |
| Distinct product names | 564 (two names appear twice) |
| Brand | "UGO Generic" on all 566 |
| Dosage form readable from the name | 538: Tablet 396, Capsule 50, Syrup 11, Soft gel 9, other forms 72 |
| Strength readable from the name | 452 |
| Pack size readable from the name | 97 |
| Placeholder "photo unavailable" image | 135 |
| Slug unrelated to the product name | 91 |

Strength, dosage form and pack size were parsed from the product name by pattern matching, and the column headers say so. They are a starting point for review and will contain misses.

What the site publishes per product, and what it does not:

| Field in the brief | Public on reference site? |
|---|---|
| Product name, slug, SKU, image reference, short description | Yes |
| Brand | Yes, always "UGO Generic" |
| Active ingredient | Partly. Published as free text that usually repeats the name. |
| Strength, dosage form, pack size | Only inside the product name. Parsed into columns and flagged as parsed. |
| Manufacturer | Not published |
| Price, availability, variants | Behind login |
| Category | Not published per product |
| Prescription classification | Not published |

I have not filled in manufacturer, category or prescription status from general knowledge. Those columns say "not published".

Taxonomy on the reference site is three top-level filters and nothing else. The catalogue is mostly chronic-care molecules and fixed-dose combinations, plus own-label nutraceuticals and personal-care items (toothpaste, shampoo, cold rub, wipes). A usable taxonomy has to be built by us from our own verified catalogue.

## C. Initial keyword research

Source: Ubersuggest, Google India, English, 25 December 2026. Full table in `keyword-research.csv`. Volumes are monthly searches. Difficulty is 0 to 100; under 30 is realistic for a new domain.

| Cluster | Example keyword | Volume | Difficulty | Reading |
|---|---|---|---|---|
| Head consumer | generic medicine | 40,500 | 37 | Mixed intent. Needs a homepage and a separate explainer. |
| Head consumer | generic medicine online | 6,600 | 50 | Core homepage target. |
| Head consumer | buy medicine online | 6,600 | 67 | Held by the large e-pharmacies. Long-term only. |
| Local | generic medicine store near me | 14,800 | 13 | Store-locator intent. Irrelevant without physical outlets. |
| B2B | pharma wholesale | 590 | 19 | Small, easy, high value per lead. |
| B2B | generic medicine wholesale price list | 110 | 12 | Strong buying intent. |
| Explainer | difference between brand and generic medicine | 2,900 | 6 | Easiest meaningful win in the set. |
| Explainer | is generic medicine safe | 720 | 29 | Trust content, needs clinical review. |
| Product + strength | amlodipine 5 mg tablet | 8,100 | 7 | Large and easy. |
| Product + price | price of telmisartan 40 mg | 2,900 | 19 | Purchase intent, low difficulty. |
| Combination | glimepiride 2mg and metformin 500 mg | 880 | 12 | Combination pages are consistently low difficulty. |
| "Uses" queries | azithromycin 500 uses | 110,000 | 34 | Huge, informational, medical. Only with reviewed content. |

Findings:

1. **Composition plus strength is the opportunity.** Searches of the form molecule + strength + form, and molecule + "price", have real volume at difficulty 7 to 30. These map one-to-one onto product pages.
2. **Consumer head terms are ten times the size of B2B terms.** B2B wholesale demand is a few hundred searches a month in total. If the site is B2B only, organic search will be a modest lead channel.
3. **Hindi and regional-language "uses" queries are large** ("telmisartan 40 mg uses in hindi", 40,500). This is a later-phase decision and needs reviewed translations.
4. **Excluded on purpose:** dosing queries and "which is better" drug comparisons. They ask for clinical advice a shop should not give.

Cannibalisation risks, resolved in the mapping:

- "what is generic medicine", "generic medicine meaning" and "what are the generic medicine" go to one explainer URL.
- The three "brand vs generic" variants go to one URL.
- Molecule + strength goes to the product page. Bare molecule and "uses" go to the ingredient page. They must not swap.
- "Near me" terms are not assigned to the homepage.

Gaps in this first pass: no Search Console data (no site yet), no Keyword Planner access, People Also Ask not pulled, and only six molecules sampled. The full product-level pass should run against our own verified catalogue.

## D. Proposed website architecture

Provisional. Branches depend on decision 1.

```
/                                   Homepage
/shop/                              All products (paginated)
/category/{therapy-area}/           e.g. /category/diabetes-care/
/category/{therapy-area}/{sub}/     only where a subcategory holds enough products
/product/{name-strength-form}/      One URL per product; pack sizes are variations, not URLs
/ingredients/                       A-Z index
/ingredients/{molecule}/            Reviewed monograph + every product containing it
/manufacturers/{name}/              Only if the catalogue is multi-manufacturer
/health-information/                Resource centre
/health-information/{article}/      Reviewed articles with author, reviewer, sources
/faq/
/about/  /contact/
/prescriptions/                     How prescription orders work, licences, pharmacist
/policies/shipping/  /returns/  /privacy/  /terms/
/cart/  /checkout/  /my-account/    noindex
B2B branch:  /wholesale/  /wholesale/register/  /wholesale/price-list/ (gated)
```

Rules:

- Every product is reachable in three clicks: home, category, product.
- Filters (dosage form, strength, manufacturer, price) work through query parameters that are `noindex, follow` with the canonical on the clean category URL. A filter becomes an indexable page only where keyword data justifies it.
- Pagination uses self-canonical `?page=N` URLs.
- Slugs follow one pattern: `molecule-strength-unit-form`, lower case, hyphenated.
- Sitemaps split by type: products, categories, ingredients, articles, pages.
- Internal search results, cart, checkout and account are `noindex` and kept out of sitemaps.
- No ingredient or category page is published with fewer than a set minimum of products or without reviewed content.

## E. Technology recommendation

**Recommendation: WordPress with WooCommerce and a custom lightweight classic theme, rendered on the server. Not headless.**

| Criterion | WooCommerce + custom theme | Headless (WP + Next.js) |
|---|---|---|
| Indexable HTML | Yes, by default | Depends on careful SSR. The reference site shows the failure mode. |
| Speed ceiling | High with full-page caching and a small theme | Slightly higher |
| Admin for non-technical staff | Native: preview, SEO fields, redirects all work | Preview and several plugins break or need rebuilding |
| Cart, checkout, payments, accounts | Supported by gateway plugins | Rebuilt by hand against the Store API |
| Moving parts to secure and maintain | One application | Two applications and an API surface |
| Build cost | Lower | Roughly double |

Headless buys a small speed gain at a large cost in complexity. For a catalogue of a few hundred products it is not justified. This should be revisited only if a native app or several storefronts need to share the same backend.

Proposed stack:

- PHP 8.3, current WordPress and WooCommerce, High-Performance Order Storage enabled.
- Custom theme: hand-written templates, one small CSS file, no page builder, no jQuery on the storefront, system font stack or one self-hosted variable font.
- Product data: custom taxonomies for molecule, dosage form, therapy area and manufacturer; structured fields for strength, pack size, prescription class and storage, registered in code.
- Plugins kept to: WooCommerce, one SEO plugin, the payment gateway, an object-cache drop-in, a security/2FA plugin, and a small custom plugin for the pharmacy logic (prescription upload, licence verification, schema).
- Hosting: managed WordPress or a VPS with nginx, PHP-FPM, Redis object cache, page cache, and Cloudflare in front for CDN, WAF and image resizing.
- Staging environment and Git-based deploys from day one.

## F. Security and compliance risk assessment

This is a risk register, not legal advice. Items marked "counsel" need a qualified Indian pharma lawyer before launch.

| # | Risk | Severity | Control |
|---|---|---|---|
| 1 | Selling medicines without the right drug licence | Critical | Confirm licences held (decision 3). Display licence numbers on site. Counsel. |
| 2 | Online sale of prescription medicines to consumers. India's e-pharmacy rules have been in draft since 2018 and the area has been litigated. | Critical | Counsel opinion before any prescription product is purchasable. Default launch scope: non-prescription only. |
| 3 | Prescription product sold without a valid prescription | Critical | Prescription upload, pharmacist verification step before fulfilment, audit log. No "add to cart and pay" path for these products. |
| 4 | Prescription status wrong on a product | High | Status is a mandatory field set by a pharmacist from the label, never inferred or bulk-guessed. |
| 5 | Advertising rules: Drugs and Magic Remedies Act, and limits on promoting prescription medicines to the public | High | No therapeutic claims in titles, metas or ads. Reviewed monographs only. Counsel. |
| 6 | Copying the reference catalogue | High | Their label, images and descriptions are their property. Our catalogue comes from our own supplier data. |
| 7 | Health data under the DPDP Act 2023 | High | Consent before non-essential tracking, minimal collection, encrypted prescription storage with restricted access and retention limits. |
| 8 | Payment gateway and ad platform restrictions on pharmacies | High | Confirm gateway acceptance in writing before build. Google Ads requires pharmacy certification. |
| 9 | Prescription upload as an attack path | High | File type and content validation, storage outside the web root, randomised names, no execution, malware scan. |
| 10 | Admin account takeover | High | 2FA for all staff, least-privilege roles, login rate limiting, no shared accounts. |
| 11 | Plugin vulnerabilities | Medium | Minimal plugin set, automatic security updates, weekly review, WAF virtual patching. |
| 12 | Card data exposure | Medium | Hosted payment fields or redirect. No card data touches our server. |
| 13 | Script injection | Medium | Content Security Policy, escaped output throughout the theme, no third-party scripts beyond analytics and the gateway. |
| 14 | Data loss | Medium | Daily off-site backups, restore tested quarterly. |
| 15 | Cold chain, expiry and batch traceability in fulfilment | Medium | Operational, outside the website, but batch and expiry must be recordable against orders. |

## G. UX recommendations

### Homepage

1. Search bar as the main element, matching on molecule, brand name and strength, with typo tolerance.
2. One-line positioning and who the store is for.
3. Category tiles by therapy area, built from our real catalogue.
4. Trust strip using real facts only: licence numbers, registered pharmacist, address, dispatch time.
5. "How ordering works" in three steps, including the prescription step.
6. Delivery coverage check by pin code.
7. Links to the explainer articles (generic vs brand, safety).
8. Phone and WhatsApp contact visible without scrolling on mobile.
9. No countdown timers, no invented reviews, no struck-through prices without a real reference price.

### Product page

1. `<h1>` with molecule, strength and form. Pack size selector directly below.
2. Specification table: composition, strength, form, pack, manufacturer, storage, prescription class.
3. Price per pack and per unit, stock status, and delivery estimate.
4. A clear prescription badge. For prescription products the button reads "Upload prescription" in place of "Add to cart".
5. Manufacturer block with licence details.
6. Description limited to verified facts, with reviewer name, review date and sources.
7. Product FAQs on storage, pack and ordering. No dosing advice.
8. "Other strengths and packs of this molecule" as the related-products block. No cross-selling of other medicines.
9. All of this present in the server HTML, with Product, Offer and BreadcrumbList schema matching the visible content.

## H. Prioritised roadmap

| Stage | Work | Depends on |
|---|---|---|
| 0 | Answer the five decisions. Obtain counsel opinion. Supply our product master data. | You |
| 1 | Full keyword research against our verified catalogue. Keyword-to-URL map. | Stage 0 |
| 2 | Final architecture, sitemap, page-template specifications, product data model. | Stage 1 |
| 3 | Wireframes and design system for home, category, product, cart, checkout, article. | Stage 2 |
| 4 | Environment: hosting, staging, CDN, Git deploy, security baseline. | Stage 0 |
| 5 | Theme and pharmacy plugin build. Product import. | Stages 3, 4 |
| 6 | Checkout, payment gateway, shipping, prescription workflow. | Gateway approval |
| 7 | Technical SEO, schema, sitemaps, redirects. Reviewed content for launch pages. | Stage 5 |
| 8 | Analytics, consent, conversion tracking with test transactions. | Stage 6 |
| 9 | QA across devices and browsers, performance and security testing. | Stages 5 to 8 |
| 10 | Launch checklist, launch, maintenance documentation. | Stage 9 |

Stage 4 can run in parallel with stages 1 to 3. Nothing in stages 5 onward should start before stage 0 is closed.
