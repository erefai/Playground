# Full SEO & AEO Audit: trybetterbrand.com (Betterbrand)

**Audit Date:** March 8, 2026
**Audited Domain:** https://www.trybetterbrand.com
**Platform:** Shopify (custom theme, Bootstrap 5 by Ecomify)
**Industry:** Health & Wellness Supplements (Respiratory / Lung Health)

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Site Architecture & Technical SEO](#site-architecture--technical-seo)
3. [On-Page SEO Analysis](#on-page-seo-analysis)
4. [Content Strategy & Topical Authority](#content-strategy--topical-authority)
5. [AEO (Answer Engine Optimization) Audit](#aeo-answer-engine-optimization-audit)
6. [E-E-A-T Assessment](#e-e-a-t-assessment)
7. [Competitive Landscape](#competitive-landscape)
8. [Off-Site SEO & Digital PR](#off-site-seo--digital-pr)
9. [Conversion & UX Signals](#conversion--ux-signals)
10. [Priority Action Plan](#priority-action-plan)

---

## 1. Executive Summary

Betterbrand (trybetterbrand.com) is a DTC supplement brand led by Dr. Chris Jackson, a former Army Combat Medic and Doctor of Pharmacy. The flagship product, **BetterLungs**, is a respiratory health supplement featuring NAC, Mullein Leaf, Vitamin D, Elderberry, Ginseng, and Reishi Mushroom. Products are available on the DTC site, Amazon, Walmart, CVS, Walgreens, and GNC.

### Overall SEO Health: Moderate — with significant AEO gaps

**Strengths:**
- Strong founder credibility story (Army Combat Medic + PharmD)
- Flagship product with clear positioning in lung/respiratory niche
- Retail distribution (CVS, Walgreens, GNC) provides brand authority signals
- Third-party testing claims add trust
- 365-day money-back guarantee
- Some blog content targeting informational keywords (NAC, mullein dosage)
- Multi-format product line (capsules, gummies, tincture, tea)

**Critical Weaknesses:**
- Extremely thin blog/content library (only ~3 indexed blog posts found)
- Near-zero presence on Reddit, Quora, and community forums
- Very limited third-party review footprint (only 2 Trustpilot reviews)
- BBB complaints about customer service hurt trust signals
- Site blocks web crawlers (403 on fetch) — potential AI crawler blocking
- No evidence of FAQ schema, HowTo schema, or rich snippet optimization
- Narrow topical authority (almost exclusively lung-focused, missing adjacent topics)
- Brand name confusion ("Better Brand" is generic, competes with bread brand)

---

## 2. Site Architecture & Technical SEO

### 2.1 Indexed Pages (from site: search)

| Page Type | Examples Found | Estimated Count |
|-----------|---------------|----------------|
| Homepage | trybetterbrand.com | 1 |
| Product Pages | /products/betterlungs, /products/better-mushrooms, /products/blg, /products/betterlungs-r-mullein-gummies, /products/lung-detox-protocol, /products/betterlungs-tea | ~8-12 |
| Collection Pages | /collections/all | ~2-3 |
| Static Pages | /pages/our-story, /pages/lungdetoxkit, /pages/drchris, /pages/betterlungs-lp, /pages/reviews | ~5-8 |
| Blog Posts | /blogs/learn/nac-for-lung-health, /blogs/learn/mullein-dosage-guide, /blogs/learn/tagged/thirdpartytested, /blogs/learn/best-mullein-supplements-for-2026 | ~3-5 |
| **Total Estimated Indexed** | | **~20-30 pages** |

### 2.2 Technical Issues Identified

| Issue | Severity | Details |
|-------|----------|---------|
| **403 Blocking on Fetch** | HIGH | Site returns 403 to programmatic fetches. If this also blocks AI crawlers (GPTBot, ClaudeBot, PerplexityBot), the site will be invisible to AI answer engines. |
| **Thin Site Architecture** | HIGH | ~20-30 indexed pages is extremely thin for a supplement brand. Competitors have hundreds. |
| **robots.txt / Sitemap Inaccessible** | MEDIUM | Could not verify robots.txt directives or sitemap structure due to 403 blocking. |
| **Shopify URL Structure** | LOW | Standard Shopify paths (/products/, /collections/, /blogs/, /pages/) are SEO-adequate but not ideal. |
| **Potential Duplicate Product Pages** | MEDIUM | Multiple product URLs for similar BetterLungs variants (capsules, gummies, mullein gummies) — risk of keyword cannibalization. |

### 2.3 Recommendations — Technical

1. **CRITICAL: Audit robots.txt for AI crawler directives.** Ensure GPTBot, ClaudeBot, PerplexityBot, and Google-Extended are NOT blocked. If they are, you are invisible to every AI answer engine.
2. **Audit Cloudflare/WAF rules** — The 403 on fetch suggests aggressive bot blocking. Ensure legitimate crawlers (Googlebot, Bingbot, AI crawlers) pass through.
3. **Expand site to 100+ indexed pages** through content, landing pages, and programmatic SEO.
4. **Consolidate or canonicalize similar product pages** (e.g., BetterLungs Gummies vs. Mullein Gummies vs. BetterLungs Mullein Gummies).
5. **Submit a clean XML sitemap** to Google Search Console and Bing Webmaster Tools.

---

## 3. On-Page SEO Analysis

### 3.1 Title Tag Patterns (from indexed pages)

| Page | Title Tag | Assessment |
|------|-----------|------------|
| Homepage | "Betterbrand \| Supplements For Better Living \| Betterbrand" | WEAK — "Supplements For Better Living" is generic. No primary keyword targeting. Should include "Lung Health" or "Respiratory Supplements." |
| BetterLungs Capsules | "BetterLungs® Capsules" | WEAK — Missing keywords like "lung supplement," "mullein," "NAC." |
| BetterLungs Gummies | "BetterLungs® Gummies - Mullein for Lungs \| Concentrated Formula \| Betterbrand" | BETTER — Includes "Mullein for Lungs." |
| Mullein Gummies | "Mullein Gummies – Betterbrand" | WEAK — Too short, missing benefits/modifiers. |
| Our Story | "Our Story \| How BetterBrand Began – Betterbrand" | OK for branding but not keyword-targeted. |
| Products | "Products – Betterbrand" | WEAK — Should be "Lung Health Supplements" or similar. |
| Lung Detox Kit | "Lung Detox Kit for Natural Cleansing – Betterbrand" | GOOD — Contains target keyword "Lung Detox Kit." |

### 3.2 Title Tag Recommendations

- **Homepage:** "BetterLungs® Lung Health Supplements | Doctor-Formulated | Betterbrand"
- **BetterLungs Capsules:** "BetterLungs® Capsules — NAC & Mullein Lung Support Supplement | Betterbrand"
- **Products Page:** "Lung Health & Respiratory Supplements | Shop All | Betterbrand"
- **General Rule:** Every title should contain a primary keyword + benefit + brand. Max 60 characters.

### 3.3 Meta Description Issues

- Most meta descriptions appear auto-generated or missing based on the sparse SERP snippets observed
- Product pages should include: key ingredients, benefit statement, social proof (e.g., "Trusted by 836K+ customers"), and CTA

### 3.4 Heading Structure Concerns

- Cannot confirm H1 usage without direct page access, but Shopify themes often misuse headings
- Each product page should have exactly ONE H1 with the product name + primary keyword
- H2s should cover: Benefits, Ingredients, How It Works, Reviews, FAQ

### 3.5 Internal Linking

- Blog-to-product linking appears minimal (only 3-5 blog posts total)
- No evidence of ingredient-specific landing pages that could link to products
- No topical hub/spoke architecture

---

## 4. Content Strategy & Topical Authority

### 4.1 Current Content Inventory

**Blog posts found (total: ~4):**
1. "NAC for Lung Health: Your Complete Guide" (Jan 6, 2026)
2. "Mullein Dosage Guide: How Much to Take for Respiratory Wellness" (Jan 6, 2026)
3. "Best Mullein Supplements for Lung Health in 2026" (2026)
4. Third-party testing comparison article (BetterLungs vs. Herbamama)

**Assessment: CRITICALLY THIN.** 4 blog posts is nowhere near enough to establish topical authority for "lung health supplements." Competitors in the supplement space publish 50-200+ articles.

### 4.2 Topical Authority Gap Analysis

To dominate the lung health supplement niche, Betterbrand needs content across these topic clusters:

#### Cluster 1: Lung Health Conditions (Informational)
- "How to improve lung health naturally"
- "Lung health after quitting smoking"
- "COPD natural remedies and supplements"
- "How to clear mucus from lungs"
- "Best exercises for lung capacity"
- "Lung health for vapers"
- "Seasonal allergies and lung function"
- "How to strengthen lungs after COVID"
- "Signs of poor lung health"
- "Lung detox: what works and what doesn't"

#### Cluster 2: Ingredient Deep-Dives (Informational + Commercial)
- "Mullein leaf benefits for lungs" (partially covered)
- "NAC supplement benefits" (partially covered)
- "Elderberry for respiratory health"
- "Reishi mushroom for lungs and immunity"
- "Pine bark extract benefits"
- "Vitamin D and lung function"
- "American ginseng respiratory benefits"
- "Mullein vs. NAC: which is better for lungs?"
- "Mullein tea vs. capsules vs. gummies vs. tincture"

#### Cluster 3: Buyer/Comparison Content (Commercial)
- "Best lung health supplements [current year]"  (partially covered)
- "BetterLungs review: does it work?"
- "BetterLungs vs. [competitor] comparison" (one exists)
- "Lung supplements for smokers: what actually works"
- "Is mullein FDA approved?"
- "How long does it take for lung supplements to work?"

#### Cluster 4: Lifestyle & Prevention (Top of Funnel)
- "Foods that improve lung health"
- "Air quality and your lungs"
- "How pollution affects respiratory health"
- "Breathing exercises for better lung function"
- "Lung health tips for athletes and runners"

### 4.3 Content Recommendations

1. **Publish 8-12 articles per month** targeting the clusters above
2. **Create a comprehensive pillar page:** "The Complete Guide to Lung Health" (3000-5000 words)
3. **Build ingredient pages** for each of the 7 BetterLungs ingredients — these become linkable assets
4. **Create comparison content** (BetterLungs vs. every notable competitor found in search)
5. **Add FAQ sections to every product page** with 8-12 questions each
6. **Create a glossary** of lung health terms to capture long-tail traffic

---

## 5. AEO (Answer Engine Optimization) Audit

### 5.1 What is AEO and Why It Matters in 2026

AEO is the practice of optimizing content to be cited, quoted, or referenced by AI answer engines — including Google AI Overviews, ChatGPT, Perplexity, Claude, and Copilot. In 2026, 44.4% of Google queries trigger AI Overviews (up from 26.6% in 2024). Being absent from AI answers means losing a growing share of visibility.

### 5.2 Current AEO Performance: POOR

| AEO Signal | Betterbrand Status | Impact |
|------------|-------------------|--------|
| **AI Crawler Access** | Likely BLOCKED (403 responses) | CRITICAL — If AI crawlers can't access the site, it cannot be cited |
| **Structured Data / Schema** | No evidence of FAQ, HowTo, Product, or Review schema | HIGH — Schema helps AI engines parse and cite content |
| **Reddit/Quora Presence** | Near ZERO | HIGH — Domains with Reddit/Quora mentions have 4x higher ChatGPT citation rates |
| **Third-Party Review Platforms** | 2 Trustpilot reviews only | HIGH — Domains with Trustpilot/G2/Sitejabber profiles have 3x higher AI citation rates |
| **Referring Domains** | Unknown, likely low for a DTC Shopify brand | HIGH — Sites with 32K+ referring domains are 3.5x more cited by ChatGPT |
| **Content Depth & Breadth** | ~4 blog posts | CRITICAL — Insufficient content to be recognized as an authority |
| **Direct Answer Formatting** | No FAQ sections, no "What is..." formats, no structured Q&A | HIGH — AI engines prefer content structured as clear Q&A |
| **Brand Mentions Across Web** | Mostly retail listings and affiliate sites | MEDIUM — Need organic editorial mentions |

### 5.3 AEO Gap: What Happens When Users Ask AI About Lung Supplements?

When someone asks ChatGPT, Perplexity, or Google AI Overview: **"What is the best lung health supplement?"** — Betterbrand is currently unlikely to be cited because:

1. **No authoritative, crawlable content** answering this exact question exists on the site
2. **No third-party editorial coverage** from health publications ranking Betterbrand
3. **No Reddit/Quora threads** where real users discuss or recommend BetterLungs
4. **No structured FAQ data** for AI to extract clean answers from
5. **AI crawlers may be blocked**, making the entire site invisible

### 5.4 AEO Recommendations — Priority Order

#### CRITICAL (Do Immediately)
1. **Unblock AI crawlers in robots.txt.** Add explicit allow rules:
   ```
   User-agent: GPTBot
   Allow: /

   User-agent: ClaudeBot
   Allow: /

   User-agent: PerplexityBot
   Allow: /

   User-agent: Google-Extended
   Allow: /
   ```
2. **Audit Cloudflare/WAF/Shopify app bot protection** to ensure AI crawlers aren't being 403'd at the firewall level.

#### HIGH PRIORITY (Within 30 Days)
3. **Add FAQ schema (JSON-LD) to every product page.** Each product page should have 8-12 FAQs with clear, direct answers. Example for BetterLungs:
   - "What is BetterLungs?" → Direct 2-sentence answer
   - "What are the ingredients in BetterLungs?" → Bullet list of 7 ingredients
   - "How long does BetterLungs take to work?" → Specific timeline
   - "Is BetterLungs safe for smokers?" → Yes + explanation
   - "Is BetterLungs third-party tested?" → Yes + lab name
   - "What is mullein and how does it help lungs?" → Definition + mechanism
   - "What is NAC and why is it in BetterLungs?" → Definition + mechanism
   - "Can I take BetterLungs with other medications?" → Consult doctor + general safety

4. **Add Product schema with AggregateRating** to all product pages. Include review count, average rating, price, availability, and brand.

5. **Add Organization schema** to the site with founder info, founding date, number of customers, and sameAs links to all social profiles.

6. **Create "What is BetterLungs?" content** — A dedicated page or section that directly answers the question in the first paragraph, then goes deep. This is the #1 content AI engines will look for.

#### MEDIUM PRIORITY (Within 60 Days)
7. **Seed authentic Reddit and Quora presence:**
   - Find subreddits: r/supplements, r/quittingsmoking, r/COPD, r/lunghealth, r/respiratorytherapy
   - Participate genuinely (NOT spamming). Dr. Chris or team members should answer questions about lung health, occasionally mentioning their expertise
   - Create a Reddit AMA: "I'm a Doctor of Pharmacy and former Army Combat Medic who created a lung health supplement. AMA"
   - Answer Quora questions about mullein, NAC, lung health

8. **Build Trustpilot and review platform presence:**
   - Actively solicit Trustpilot reviews from the 836K+ claimed customer base
   - Target 100+ Trustpilot reviews within 60 days
   - Create profiles on relevant review platforms (ConsumerAffairs, Sitejabber)

9. **Pursue editorial mentions** in health publications:
   - Target: Healthline, Verywell Health, Medical News Today, Men's Health, Women's Health
   - Pitch Dr. Chris as expert source for respiratory health articles
   - Submit for "best supplement" roundup articles

10. **Create direct-answer content pages** for high-volume AI queries:
    - "Best supplements for lung health" (comprehensive, unbiased guide that includes BetterLungs)
    - "How to detox your lungs naturally"
    - "Mullein for lungs: what the science says"
    - "NAC for respiratory health: complete guide"

---

## 6. E-E-A-T Assessment (Experience, Expertise, Authoritativeness, Trustworthiness)

### 6.1 Experience
| Signal | Status | Score |
|--------|--------|-------|
| Founder is a practicing pharmacist | YES | Strong |
| Founder is a veteran/combat medic | YES | Strong |
| Customer testimonials on site | YES (claims 836K+ customers) | Moderate — unverifiable |
| Third-party reviews | WEAK (2 Trustpilot reviews) | Weak |

### 6.2 Expertise
| Signal | Status | Score |
|--------|--------|-------|
| Dr. Chris bio/credentials page | YES (/pages/drchris) | Strong |
| Blog content demonstrates expertise | WEAK (only ~4 posts) | Weak |
| Scientific citations in content | UNKNOWN — couldn't fully audit | Unknown |
| Author bylines on blog posts | UNKNOWN | Unknown |

### 6.3 Authoritativeness
| Signal | Status | Score |
|--------|--------|-------|
| Backlink profile | UNKNOWN, likely moderate | Unknown |
| Media mentions | Limited (Yahoo Finance, Drug Store News) | Moderate |
| Retail partnerships (CVS, Walgreens, GNC) | YES | Strong |
| Wikipedia page | NO | N/A |
| Industry awards | UNKNOWN | Unknown |

### 6.4 Trustworthiness
| Signal | Status | Score |
|--------|--------|-------|
| Third-party tested claims | YES (Eurofins Scientific) | Strong |
| GMP certified manufacturing | YES | Strong |
| 365-day money-back guarantee | YES | Strong |
| BBB complaints | YES (negative) | Damaging |
| Trustpilot reviews | 2 reviews (1 negative about payment) | Damaging |
| HTTPS/Security | YES | Baseline |

### 6.5 E-E-A-T Recommendations
1. **Expand Dr. Chris's author presence** — He should be the named author on every blog post, with a visible bio linking to his credentials page
2. **Add scientific citations** to all blog posts and product pages (PubMed links, clinical trial references)
3. **Address BBB complaints publicly** — Respond to every complaint, resolve outstanding issues
4. **Build Trustpilot to 100+ reviews** — The 2-review profile is worse than having no profile
5. **Get Dr. Chris quoted in health media** — HARO/Connectively pitches for respiratory health topics
6. **Create a "Science" or "Research" page** with links to studies supporting each ingredient
7. **Add "Reviewed by [credential]" badges** to content

---

## 7. Competitive Landscape

### 7.1 Direct Competitors in Search

Based on search results for lung health supplement queries:

| Competitor | Strengths vs. Betterbrand | Weaknesses vs. Betterbrand |
|-----------|--------------------------|---------------------------|
| **NutraChamps** | 15-in-1 formula, strong Amazon presence | Less focused brand, no doctor-founder story |
| **Natures Craft** | Amazon bestseller status, wide ingredient list | Generic brand, no DTC authority |
| **Wild & Organic** | USDA Organic certification, multiple formats | Smaller brand |
| **Generic Amazon sellers** | Price competition, Amazon algorithm advantage | No brand story, no retail presence |

### 7.2 Competitive Content Gap

Betterbrand's biggest competitive disadvantage is **content volume**. Competitors and affiliate review sites are creating the content that AI engines cite:

- **thehealthknowledgebase.com** has in-depth ingredient guides that rank for NAC and mullein queries
- **Cleveland Clinic** and **Banner Health** own the medical-authority position for mullein queries
- **Affiliate review sites** (inmybowl.com, prorganiq.com, fitnessclone.com, justsupplementreviews.com) control the "BetterLungs review" narrative — Betterbrand is letting others tell their story
- **Amazon product listings** outrank trybetterbrand.com for branded product queries in many cases

### 7.3 Competitive Recommendations
1. **Own your own review narrative** — Create a comprehensive, honest "BetterLungs Reviews" page on-site that addresses both positive and negative feedback
2. **Outproduce competitor content** — Target 50+ articles within 6 months
3. **Create "vs." comparison pages** for each competitor product (BetterLungs vs. NutraChamps, vs. Natures Craft, etc.)
4. **Win branded search** — Ensure trybetterbrand.com outranks Amazon for "BetterLungs" queries with better title tags, richer content, and schema markup

---

## 8. Off-Site SEO & Digital PR

### 8.1 Current Off-Site Presence

| Platform | Presence | Quality |
|----------|----------|---------|
| Amazon | YES — product listings with reviews | Strong (but competes with DTC) |
| Walmart | YES — product listings | Good |
| Trustpilot | 2 reviews | Very Weak |
| BBB | Profile exists (complaints) | Negative |
| Pinterest | Profile exists | Low impact |
| TikTok | Active (@betterbrand) | Moderate — social signals |
| Reddit | NONE found | Critical gap |
| Quora | NONE found | Critical gap |
| Health publications | Minimal | Critical gap |
| Drug Store News | 1 interview with CEO | Positive |
| Yahoo Finance | 1 press release (retail launch) | Positive |
| Crunchbase | Company profile exists | Neutral |

### 8.2 Off-Site Recommendations

1. **Reddit Strategy (Highest AEO Impact):**
   - Build authentic presence in r/supplements, r/quittingsmoking, r/asthma, r/COPD
   - Dr. Chris AMA on r/supplements or r/IAmA
   - Do NOT use shill accounts — Reddit detects and punishes this

2. **Digital PR Campaign:**
   - Pitch respiratory health stories to Healthline, WebMD, Verywell Health
   - Create a shareable research asset (e.g., "State of Lung Health in America" report)
   - Leverage the retail expansion story (CVS/Walgreens/GNC) for business press

3. **Review Platform Buildout:**
   - Trustpilot: email campaign to existing customers requesting reviews
   - ConsumerAffairs: create brand profile
   - Google Business Profile: if any physical presence exists

4. **Influencer & Creator Strategy (for backlinks, not just social):**
   - Partner with health/wellness bloggers who will write reviews WITH links back to trybetterbrand.com
   - Target respiratory therapists and pharmacists with audiences

---

## 9. Conversion & UX Signals (SEO-Adjacent)

### 9.1 Observations

- **Brand name issue:** "Better Brand" is extremely generic and creates search confusion with "Better Brand" bread/food products. The domain "trybetterbrand.com" adds a prefix that dilutes brand search.
- **365-day guarantee** is a strong trust signal — should be more prominent in meta descriptions and schema
- **"Trusted by 836K+ customers"** — This claim should be backed by verifiable reviews; currently only 2 Trustpilot reviews undermine this claim
- **Multiple product SKUs for similar items** (BetterLungs Capsules vs. BetterLungs Gummies vs. Mullein Gummies vs. BetterLungs Mullein Gummies) may cause decision paralysis and internal cannibalization

### 9.2 Recommendations

1. **Simplify product line presentation** — Create a clear comparison page showing all BetterLungs formats side by side
2. **Add social proof to SERP snippets** via AggregateRating schema
3. **Fix the trust gap** — 836K customers but 2 Trustpilot reviews is a red flag for AI engines evaluating trust

---

## 10. Priority Action Plan

### Tier 1: CRITICAL (Week 1-2)

| # | Action | Expected Impact |
|---|--------|----------------|
| 1 | **Unblock AI crawlers** — Audit robots.txt and WAF/Cloudflare rules for GPTBot, ClaudeBot, PerplexityBot, Google-Extended | Prerequisite for all AEO |
| 2 | **Add FAQ schema (JSON-LD) to all product pages** — 8-12 FAQs each | Rich results + AI citation eligibility |
| 3 | **Add Product schema with AggregateRating** to all product pages | Rich results in SERPs |
| 4 | **Rewrite title tags and meta descriptions** for all key pages with target keywords | Improved CTR + relevance signals |
| 5 | **Add Organization schema** with founder, sameAs links, customer count | Knowledge panel eligibility |

### Tier 2: HIGH PRIORITY (Week 3-6)

| # | Action | Expected Impact |
|---|--------|----------------|
| 6 | **Publish 10 cornerstone articles** covering ingredient guides, condition guides, and buyer guides | Topical authority foundation |
| 7 | **Create pillar page:** "Complete Guide to Lung Health Supplements" | Hub for topical cluster |
| 8 | **Launch Trustpilot review collection campaign** — Target 100+ reviews | Trust signals for AI engines |
| 9 | **Create comparison pages** — BetterLungs vs. top 5 competitors | Capture commercial intent queries |
| 10 | **Add FAQ sections to every product page** (visible on page, not just schema) | User engagement + AEO |

### Tier 3: MEDIUM PRIORITY (Month 2-3)

| # | Action | Expected Impact |
|---|--------|----------------|
| 11 | **Build Reddit presence** — Authentic participation in 5+ subreddits | 4x higher AI citation rate |
| 12 | **Build Quora presence** — Answer 20+ respiratory health questions | Brand visibility + backlinks |
| 13 | **Pursue 10+ editorial backlinks** from health publications | Domain authority + AI citation signals |
| 14 | **Dr. Chris AMA on Reddit** | Brand awareness + authentic discussion |
| 15 | **Publish 8-12 blog posts per month** on an ongoing basis | Sustained authority building |

### Tier 4: ONGOING OPTIMIZATION (Month 3+)

| # | Action | Expected Impact |
|---|--------|----------------|
| 16 | **Monitor AI citation performance** — Track mentions in ChatGPT, Perplexity, Google AI Overviews | Measure AEO progress |
| 17 | **Resolve all BBB complaints** and respond publicly | Trust signal repair |
| 18 | **Create "Science" / "Research" page** with PubMed citations for each ingredient | E-E-A-T authority |
| 19 | **Launch digital PR campaign** with shareable health data assets | Backlinks + media mentions |
| 20 | **Consolidate/canonicalize duplicate product pages** | Fix keyword cannibalization |

---

## Appendix A: Key Pages Identified

- Homepage: https://www.trybetterbrand.com/
- BetterLungs Capsules: https://www.trybetterbrand.com/products/betterlungs
- BetterLungs Gummies: https://www.trybetterbrand.com/products/betterlungs-r-mullein-gummies
- Mullein Gummies: https://www.trybetterbrand.com/products/blg
- BetterMushrooms: https://www.trybetterbrand.com/products/better-mushrooms
- Lung Detox Protocol: https://www.trybetterbrand.com/products/lung-detox-protocol
- Lung Detox Kit: https://www.trybetterbrand.com/pages/lungdetoxkit
- BetterLungs Tea: https://www.trybetterbrand.com/products/betterlungs-tea
- Our Story: https://www.trybetterbrand.com/pages/our-story
- Dr. Chris: https://www.trybetterbrand.com/pages/drchris
- Reviews: https://www.trybetterbrand.com/pages/reviews
- All Products: https://www.trybetterbrand.com/collections/all
- BetterLungs Landing Page: https://www.trybetterbrand.com/pages/betterlungs-lp
- Blog (Learn): https://www.trybetterbrand.com/blogs/learn

## Appendix B: Third-Party Presence

- Trustpilot: https://www.trustpilot.com/review/trybetterbrand.com
- Amazon: https://www.amazon.com/Betterbrand-Mullein-Leaf-Extract-Lungs/dp/B08FF4J72S
- Walmart: https://www.walmart.com/ip/230098851
- Crunchbase: https://www.crunchbase.com/organization/betterbrand
- Pinterest: https://www.pinterest.com/trybetterbrand/
- TikTok: https://www.tiktok.com/@betterbrand
- BBB: https://www.bbb.org/us/tx/san-antonio/profile/vitamins-and-supplements/betterbrands-0825-1000216856

## Appendix C: Competitor Content to Monitor

- The Health Knowledge Base: https://thehealthknowledgebase.com/general-health/best-lung-health-supplement/
- Cleveland Clinic (Mullein): https://health.clevelandclinic.org/mullein-benefits
- Banner Health (Mullein): https://www.bannerhealth.com/healthcareblog/teach-me/should-i-use-mullein-leaf-to-clear-out-my-lungs
- InMyBowl (BetterLungs Review): https://inmybowl.com/betterbrand-betterlungs-review/
- FitnessClone (BetterLungs Review): https://fitnessclone.com/betterbrand-betterlungs-review/
- JustSupplementReviews: https://justsupplementreviews.com/lung-health/betterlungs-review/
- Prorganiq: https://prorganiq.com/blogs/buyers-guide/betterbrand-better-lungs-reviews

---

*This audit was compiled on March 8, 2026 using publicly available search data, indexed page analysis, and web research. For deeper technical analysis, tools like Ahrefs, Semrush, Screaming Frog, and Google Search Console access would provide additional insights into backlink profiles, keyword rankings, Core Web Vitals, and crawl health.*
