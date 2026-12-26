# Site architecture: generic medicine wholesale, all India

Date: 26 December 2026. Keyword data: Ubersuggest, Google India, English.
Companion sheet: `location-keyword-demand.csv` (63 cities, 15 states, 4 localities with measured demand).

## 1. The target, stated honestly

Target: top 3 on Google India for "generic medicine wholesale" and its variations, with coverage down to district and locality.

- **The national term is winnable.** "Generic medicine wholesale" has difficulty 20 out of 100, and the page ranking first today belongs to a site with domain authority 2. I cannot guarantee a position, and nobody honestly can.
- **Local demand is not phrased as "generic medicine wholesale in {city}".** Ubersuggest shows almost no searches for that phrase in any city. People search "pharma distributors in mumbai", "wholesale medicine market in delhi", "medicine wholesaler in kolkata". City pages are built for those phrases and carry the generic wording too.
- **Local demand is concentrated.** Nine cities account for about 6,600 of the 9,700 measured city searches a month. Below the top 17, each city has under 100.
- **"Near me" searches are answered by Google's map, not by web pages.** They only show businesses with a real address nearby.

## 2. Keyword targets by page

| Page | Primary keyword (searches / month, difficulty) | Variations carried on the same page |
|---|---|---|
| Wholesale hub | generic medicine wholesale (140, 20) | medicine wholesale (2,900, 22); wholesale medicine (2,400, 19); medicine wholesalers (2,400, 18); medicine wholesale distributor (590, 13); pharma wholesale (590, 19); generic medicine wholesaler (110, 20); generic medicine supplier (70, 21); generic medicine distributor (50, 20) |
| Online ordering section of the hub | medicine wholesale online (720, 44) | wholesale medicine online (480, 16); generic medicine online wholesale (50, 25); generic medicine wholesale online (50, 24); wholesale medicine app (140, 26) |
| Price list | medicine wholesale price list (320, 21) | generic medicine wholesale price list (110, 12); generic medicine price list (110, 8); generic medicine wholesale price list pdf (70, 7) |
| State page | pharma distributors in {state} (up to 170) | pharmaceutical distributors in {state}; generic medicine wholesale in {state} |
| City page | strongest measured phrase for that city, from the sheet | the other measured phrases for that city; generic medicine wholesale in {city} |
| Become a distributor | generic medicine franchise (320, 13) | generic medicine distributorship (50, 18); generic medicine franchise cost (40, 21); generic medicine agency near me (20, 13) |
| About | generic medicine company (880, 16) | generic medicine manufacturer in india (260, 15); best generic medicine company in india (320, 16) |
| Guides | wholesale medicine license (720, 14) | medicine wholesale business (260, 18); medicine wholesale business profit margin (260, 8); how to open medical store (480, 11) |

One keyword group has one page. The "online" variations stay on the hub because a separate page would compete with it.

## 3. URL structure

```
/                                                     Home
/generic-medicine-wholesale/                          Wholesale hub (main target page)
/generic-medicine-wholesale/price-list/               Price list
/generic-medicine-wholesale/{state}/                  State page             36 states and territories
/generic-medicine-wholesale/{state}/{city}/           City or district page  see section 5
/generic-medicine-wholesale/{state}/{city}/{market}/  Wholesale-market page  only with measured demand
/check-delivery/                                      Pincode checker (tool, covers every locality)
/medicines/                                           Catalogue
/medicines/{therapy-area}/                            Category
/medicine/{molecule-strength-form}/                   Product
/composition/{molecule}/                              Composition page
/become-a-distributor/                                Partner enquiry
/guides/{topic}/                                      Guides for pharmacy owners
/about/  /licences/  /contact/  /policies/{name}/     Trust and legal
/register/  /login/  /account/  /cart/  /checkout/    Not indexed
```

This replaces the `/wholesale/` path in the first report. The hub URL now matches the target phrase exactly.

## 4. What each page looks like

### Wholesale hub: `/generic-medicine-wholesale/`

- **Title:** Generic Medicine Wholesale in India | Supplier for Pharmacies | {Brand}
- **H1:** Generic Medicine Wholesale Supplier for Pharmacies Across India

| Order | Section | Content |
|---|---|---|
| 1 | Hero | H1, one-sentence offer, "Register your pharmacy" and "View price list" buttons, licence number |
| 2 | Proof strip | Number of products, states served, dispatch time, minimum order (real figures only) |
| 3 | How ordering works | H2 "Order Generic Medicines Wholesale Online": register, licence check, order, delivery |
| 4 | Product range | H2 "Wholesale Medicine Range": therapy-area tiles linking to categories |
| 5 | Price list teaser | H2 "Generic Medicine Wholesale Price List": ten sample rows, link to full list |
| 6 | Where we deliver | H2 "Generic Medicine Distributor Near You": state list linking to state pages, pincode checker |
| 7 | Who can buy | Licence requirements for retailers, hospitals, stockists |
| 8 | Quality | Manufacturer, certifications, batch and expiry policy |
| 9 | Become a distributor | Short pitch, link to the partner page |
| 10 | Questions | Eight to ten real buyer questions, marked up as FAQ |
| 11 | Contact | Phone, WhatsApp, enquiry form, address |

### City page: `/generic-medicine-wholesale/{state}/{city}/`

- **Title:** Generic Medicine Wholesale in {City} | Pharma Distributor | {Brand}
- **H1:** Generic Medicine Wholesaler and Pharma Distributor in {City}

| Order | Section | What must be unique to this city |
|---|---|---|
| 1 | Hero | H1, delivery time to this city, register button |
| 2 | Delivery facts | Dispatch point, courier or stockist, delivery days, minimum order, freight terms |
| 3 | Areas served | Pincodes and named areas, as text on this page |
| 4 | Local wholesale market | H2 using the city's strongest phrase, such as "Wholesale Medicine Market in Delhi": how buying from us compares with the local market |
| 5 | Local partner | Stockist name, address, licence number and phone, where one exists |
| 6 | Popular products here | Top-ordered products for the city, once order data exists |
| 7 | State licence note | Drug licence and GST points for that state |
| 8 | Questions | Three to five city-specific questions |
| 9 | Nearby | Links to the state page and neighbouring cities |

State pages use the same pattern one level up, and list every city and district served in the state.

### Product page: `/medicine/{molecule-strength-form}/`

Public: name, composition, strength, form, pack, manufacturer, MRP, prescription status. Behind login: wholesale price, stock, order button. Content comes from the brand owner's product file, not written by us.

## 5. Location plan: state, district, locality

India has 36 states and territories and close to 800 districts. Publishing 800 near-identical pages with only the place name changed is what Google's spam policies call doorway pages. It can get the whole site demoted, including the main wholesale page. So every location page has to earn its place.

**Rule: a location page is indexable only when it has all four of these.**

1. A confirmed delivery time and method for that place.
2. The pincodes or areas served, listed.
3. Minimum order and freight terms for that place.
4. At least one local fact: a stockist, a served-pharmacy count, or a local market comparison.

Pages without these exist for visitors but carry `noindex` and stay out of the sitemap until the data arrives.

| Level | Pages | When |
|---|---|---|
| States and territories | 36 | Launch, for every state you can legally supply |
| Tier 1 cities (300+ searches) | 9: Delhi, Kolkata, Bengaluru, Mumbai, Hyderabad, Chennai, Ahmedabad, Lucknow, Pune | Launch |
| Tier 2 cities (100 to 299) | 8: Patna, Thiruvananthapuram, Guwahati, Coimbatore, Jaipur, Chandigarh, Bhubaneswar, Kolhapur | Launch |
| Tier 3 cities (10 to 99) | 46, listed in the sheet | Month 2 to 3 |
| Remaining districts | Up to about 700 | In batches of 50, as delivery data and stockists are confirmed |
| Named wholesale markets | 4 with measured demand: Bhagirath Palace, Sadashiv Peth, Chamrajpet, South Delhi | Month 2 to 3 |
| Every other locality | No page. Covered by the pincode checker and the areas list on its city page | Launch |

Locality pages beyond named markets have no measured search demand, so they would be pure doorway risk for no traffic.

**Google Business Profile.** One profile for each real, staffed address, and none for places with no premises. This is the only route into "near me" results, which total about 4,400 searches a month. A stockist network gives you more addresses legitimately.

## 6. Internal linking

- Home links to the hub, price list, catalogue and partner page.
- Hub links to all 36 state pages. State pages link to their cities. Cities link back up and to neighbours.
- Every product page links to its composition, its category and the hub.
- Guides link to the hub and the partner page.
- Breadcrumbs on every page: Home, Generic Medicine Wholesale, State, City.

## 7. Technical rules

- **Sitemaps:** separate files for core pages, locations, products, compositions and guides. Only indexable pages are listed.
- **Structured data:** Organization and WebSite on home; FAQ on hub and city pages; Breadcrumb everywhere; Product on product pages; LocalBusiness only on pages with a real address.
- **Canonicals:** each page points to itself. Filters and search results are not indexed.
- **Titles:** under 60 characters where possible, place name first on location pages.
- **Speed:** server-rendered pages, so the content is in the HTML. The reference site fails on this.

## 8. Launch page count

| Type | Pages |
|---|---|
| Core (home, hub, price list, partner, about, licences, contact, policies) | about 12 |
| States | 36 |
| Cities, tiers 1 and 2 | 17 |
| Guides | 6 |
| Categories and compositions | depends on the product file |
| Products | 566 in the reference catalogue, subject to the brand owner's file |

## 9. What ranking in the top 3 depends on

1. The hub being the best page on the topic: real prices, real licence details, real coverage.
2. Product and composition pages indexed and useful. They build the site's overall strength.
3. Links from real sources: the brand owner's site, pharmacy associations, trade directories, local press.
4. Location pages that are true. Thin ones pull the whole site down.
5. Time. A new domain usually needs several months before difficulty-20 terms move.

## 10. Decisions this still needs from you

1. **Territory.** All-India pages claim all-India supply. Your distribution agreement has to cover it, and each state page needs a lawful supply route.
2. **Premises.** How many real addresses or stockists you have, and where. This sets the number of business profiles.
3. **Delivery data.** Dispatch points, couriers, delivery days and minimum order by state.
4. **Brand consent.** Written permission to use the "UGO Generic" name in the domain and page titles.
5. **Product file.** The brand owner's product master, so product pages are accurate.
