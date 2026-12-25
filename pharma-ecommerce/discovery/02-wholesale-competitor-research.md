# Generic medicine wholesale sellers in India: competitor research

Research date: 25 December 2026. Market: India.
Traffic, keyword and authority figures: Ubersuggest, Google India, English, November 2026 estimates. They are third-party estimates, not the sites' own analytics.
Company descriptions come from the companies' own pages and press coverage and are self-reported.

## Summary

1. **Wholesale search demand is small but winnable.** The wholesale terms are a few thousand searches a month in total, at difficulty 16 to 21.
2. **The traffic is in product and composition pages, not in "wholesale" terms.** Every site below with meaningful traffic gets it from thousands of pages named after a medicine or a composition.
3. **A small distributor can do this.** Garg Agency Pharma is a single distributor with domain authority 6 and an estimated 63,000 organic visits a month.
4. **It can be done fast.** PharmaBag went from almost no organic traffic in July 2026 to about 30,000 a month by November.
5. **The largest B2B ordering platforms barely compete in search.** Pharmarack, Retailio and Saveo are app-led. The search results for wholesale terms are open to a well-built website.

## Who is in the market

### B2B sites that rank in search

| Site | What it is | Authority | Organic visits / month | Ranking keywords | What drives its traffic |
|---|---|---|---|---|---|
| medikabazaar.com | B2B marketplace for hospitals and chemists; medicines plus equipment | 30 | 349,406 | 44,379 | Product pages, equipment categories, and "uses of" blog posts |
| gargagencypharma.com | Single generic wholesale distributor | 6 | 63,387 | 5,818 | `/medicines/` product pages, `/product_compositions/` pages, `/brands/` pages |
| medimny.com | B2B marketplace connecting wholesalers and retailers | 52 | 35,758 | 6,639 | Homepage ranks for the wholesale head terms; product pages for brand names |
| pharmabag.in | B2B wholesale ordering site | 11 | 29,931 | 15,589 | `/products/` pages, `/brands/`, `/generics/{molecule}`, and city pages at `/wholesale-medicine-suppliers/{state}/{city}` |
| genericaadhaar.com | Generic pharmacy franchise chain | 22 | 5,466 | 165 | Its own brand name and franchise terms |
| thepharmaproject.com | Content site | 2 | 146 | 528 | One listicle ranks first for "generic medicine wholesale" |

### B2B platforms that are app-led (found in search results, not measured)

Pharmarack, Retailio, Saveo, PharmaPe, MEDdelivery and PharmaSource. Pharmarack describes itself as India's largest B2B pharma e-commerce platform, with over 200,000 chemists and 12,000 distributors. Its `pharmarack.org` domain shows 294 organic visits a month, almost all for its own name. These companies are competitors for the pharmacy's order, not for the search result.

### Consumer generic sellers (benchmarks for the product-page model)

| Site | Authority | Organic visits / month | Ranking keywords | Note |
|---|---|---|---|---|
| dawaadost.com | 24 | 716,727 | 424,793 | Hindi, Bengali, Tamil and Kannada versions of medicine pages carry much of the traffic |
| davaindia.com | 20 | 616,439 | 33,901 | Pages named by composition, such as `/products/telmisartan-ip-40mg`. Traffic rose from about 16,000 in April 2026 to over 480,000 in July. |
| medkart.in | 27 | 178,199 | 265,112 | Product pages, `/composition/` pages and a large blog |

Davaindia's catalogue overlaps the UGO Generic range by name (for example the L-arginine sachet and mouth ulcer gel, and the Nutravedic sub-brand). I have not confirmed the corporate relationship. If it is the same group, it is a retail channel your supplier already runs, and it belongs in the territory conversation.

## Wholesale keywords these sites rank for

| Keyword | Monthly searches | Difficulty | Who ranks |
|---|---|---|---|
| wholesale medicine | 2,400 | 19 | medimny.com (2) |
| medicine wholesalers | 2,400 | 18 | medimny.com (5), pharmabag.in (9) |
| pharma wholesale | 590 | 19 | pharmawholesale.com (1), pharmabag.in (2), medikabazaar.com (3) |
| wholesale medicine online | 480 | 16 | medimny.com (1) |
| wholesale pharmacy | 480 | 18 | medimny.com (5) |
| pharma wholesaler | 390 | 18 | medimny.com (5) |
| medicine wholesale price list | 320 | 21 | pharmabag.in (2) |
| wholesale medicine market in lucknow | 170 | 19 | pharmabag.in (5) |
| generic medicine wholesale | 140 | 20 | thepharmaproject.com (1), then a local map pack |
| medical store franchise | 880 | 15 | genericaadhaar.com (3) |
| how to open medical store | 480 | 11 | genericaadhaar.com (6) |
| generic medicine franchise | 320 | 13 | genericaadhaar.com (2) |

Two observations on the results pages:

- "Generic medicine wholesale" shows a local map pack (Garg Agency Pharma, Rushabh Pharma Generics, Generic Aadhaar) and an AI overview above the organic results. A Google Business Profile matters for this term as much as the website.
- "Generic medicine wholesale price list" has no strong organic result at all. A real, current price list page is an open position.

## What works, and what it means for our build

| Pattern seen | Evidence | What we do |
|---|---|---|
| One indexable page per product, named clearly | All ranking sites | Already in the plan. Slug pattern `molecule-strength-form`. |
| Composition pages that group products | Garg Agency `/product_compositions/`, Medkart `/composition/`, PharmaBag `/generics/` | Confirms the `/ingredients/{molecule}/` layer. |
| Composition-named pages for a generic brand | Davaindia ranks for "amlodipine tablets ip 5mg", "paracetamol ip", "ticagrelor 90" | Our catalogue is composition-named, so this is the closest model to ours. |
| Product pages visible without login | PharmaBag, Medimny, Garg Agency | Keep name, composition, pack and MRP public. Put wholesale price and ordering behind the licensed login. |
| City and state wholesale pages | PharmaBag ranks for "wholesale medicine market in lucknow" | Build these only for places we actually deliver to, with real delivery information. |
| Retailer-education content | Generic Aadhaar ranks for "how to open medical store" and franchise terms | A small guide section for pharmacy owners fits a distributor site. |
| Regional-language pages | DawaaDost | Later phase, with reviewed translations. |

## What not to copy

- **Ranking for prescription-drug purchase terms.** PharmaBag ranks fifth for "order tramadol online" through a `/generics/tramadol` page. Tramadol is a controlled medicine in India. Pages that attract consumer purchase searches for controlled or prescription medicines are a legal and platform risk. Ours should exclude such molecules from public indexable pages unless counsel clears them.
- **Indexable search-result URLs.** Medimny has internal search pages ranking (`/search-results/category/search=...`). These are thin and unstable.
- **Opaque URLs.** Medimny product URLs end in a database ID. Ours stay readable.
- **"Uses" content without review.** Much of the benchmark traffic comes from "uses in Hindi" pages with no named reviewer. We publish medical content only with a qualified reviewer and sources.

## Limits of this research

- No site's prices, minimum order, credit terms or delivery coverage were compared. Those sit behind logins or are not published.
- App-led platforms were not measured, because their business does not run through search.
- The list comes from search results and connected SEO data. It is not a complete census of Indian wholesalers. Offline distributors with no website are not represented.
- I did not open the competitor sites themselves; this session's network allows only the reference site. URL patterns are taken from the ranking URLs in the SEO data.

## Sources

- Ubersuggest domain, keyword and results-page data, Google India, retrieved 25 December 2026.
- Medikabazaar chemist page: https://chemist.medikabazaar.com/
- Pharmarack: https://pharmarack.org and https://pharmarack.org/about
- Saveo profile, YourStory: https://yourstory.com/2022/05/b2b-pharma-startup-saveo-medical-supply-chain-healthtech
- Retailio profile: https://www.indianstartuptimes.com/startup-deep-dive/retailio-deep-dive/
- Medimny press release, ThePrint: https://theprint.in/ani-press-releases/revolutionizing-pharma-distribution-medimny-fosters-nationwide-integration-with-innovative-e-commerce-platform/1801180
- MEDdelivery profile, YourStory: https://yourstory.com/2021/09/startup-bharat-jaipur-b2b-ecommerce-meddelivery-pharmacies
- PharmaPe profile: https://ts.yourstory.com/companies/pharmape
- Business Standard on B2B pharma aggregators: https://www.business-standard.com/article/companies/startups-use-aggregator-route-tap-hinterland-to-disrupt-offline-chemist-biz-122072500944_1.html
