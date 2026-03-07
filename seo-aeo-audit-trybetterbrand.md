# Full SEO & AEO Audit: trybetterbrand.com (Betterbrand)

**Audit Date:** March 7, 2026
**Website:** https://www.trybetterbrand.com
**Industry:** Health Supplements (Respiratory / Lung Health)
**Platform:** Shopify

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Site Overview & Architecture](#site-overview--architecture)
3. [On-Page SEO Audit](#on-page-seo-audit)
4. [Content Strategy & Topical Authority](#content-strategy--topical-authority)
5. [AEO (Answer Engine Optimization) Audit](#aeo-answer-engine-optimization-audit)
6. [Technical SEO](#technical-seo)
7. [Off-Page SEO & Brand Presence](#off-page-seo--brand-presence)
8. [Competitive Landscape](#competitive-landscape)
9. [E-E-A-T Assessment](#e-e-a-t-assessment)
10. [Priority Recommendations](#priority-recommendations)

---

## 1. Executive Summary

Betterbrand (trybetterbrand.com) is a Shopify-based DTC supplement brand focused primarily on respiratory/lung health. The flagship product is **BetterLungs**, available in capsules, gummies, tincture, and tea formats. Founded by Dr. Chris Jackson (PharmD, former Army Combat Medic), the brand claims 836,000+ customers and retail presence at CVS, Walgreens, and GNC.

### Overall Grade: **B-**

| Category | Score | Notes |
|----------|-------|-------|
| On-Page SEO | B | Good title tags, room for improvement on meta descriptions and heading hierarchy |
| Content Strategy | B+ | Strong blog/topical cluster around mullein; needs expansion |
| AEO Readiness | C | Major gaps in structured data, FAQ schema, and AI-optimized content |
| Technical SEO | C+ | 403 blocks on crawlers, potential indexation issues, Shopify limitations |
| Off-Page SEO | B- | Multi-channel presence but weak third-party review profile |
| E-E-A-T | B+ | Strong founder credentials; needs more clinical citation depth |

---

## 2. Site Overview & Architecture

### Indexed Pages (via site: search)

| Page Type | Example URLs | Status |
|-----------|-------------|--------|
| Homepage | `/` | Indexed |
| Product Pages | `/products/betterlungs`, `/products/betterlungs-r-mullein-gummies`, `/products/better-mushrooms`, `/products/blg`, `/products/betterlungs-tea`, `/products/lung-detox-protocol` | Indexed |
| Collection Pages | `/collections/all` | Indexed |
| Blog/Learn | `/blogs/learn/mullein-faq-guide`, `/blogs/learn/how-to-use-mullein-for-lungs`, `/blogs/learn/mullein-tea-benefits-for-lung-health`, and ~10+ more | Indexed |
| Info Pages | `/pages/our-story`, `/pages/lungdetoxkit`, `/pages/reviews`, `/pages/betterbrand-features` | Indexed |

### Issues Identified

- **CRITICAL: 403 Forbidden on Direct Fetch** — The site returns 403 errors to non-browser crawlers. This may block AI crawlers (GPTBot, ClaudeBot, PerplexityBot, etc.) from indexing content for AI-powered search results, directly undermining AEO.
- **Duplicate/Legacy Product Pages** — `/products/betterlungs-old` is still indexed in Google. This creates potential duplicate content and confuses crawlers about the canonical product page.
- **Slug Inconsistencies** — `/products/blg` (Mullein Gummies) uses a non-descriptive slug. Compare with `/products/betterlungs-r-mullein-gummies` which is more SEO-friendly but creates potential confusion with two gummy products.
- **International Subdirectory** — `/en-ca/products/betterlungs-tea` suggests a Canadian version exists. hreflang implementation should be verified.

---

## 3. On-Page SEO Audit

### Title Tags

| Page | Title Tag | Assessment |
|------|-----------|------------|
| Homepage | "Betterbrand \| Supplements For Better Living \| Betterbrand" | **Weak** — Brand repeated twice. No keyword targeting. Should include "Lung Health Supplements" or "BetterLungs" |
| BetterLungs Capsules | "Lung Support Supplement – BetterLungs® \| Betterbrand" | **Good** — Contains primary keyword + brand |
| BetterLungs Gummies | "BetterLungs® Gummies - Mullein for Lungs \| Concentrated Formula \| Betterbrand" | **Good** — Keyword-rich, descriptive |
| Our Story | "Our Story \| How BetterBrand Began – Betterbrand" | **Adequate** — Could benefit from adding "Respiratory Health" or "Lung Supplements" |
| Collections | "Products – Betterbrand" | **Weak** — Generic, no keywords |
| Mullein FAQ | "Mullein for Lungs: Complete FAQ Guide \| Betterbrand" | **Strong** — Exact-match for high-volume query |
| Lung Detox Kit | "Lung Detox Kit for Natural Cleansing – Betterbrand" | **Good** — Targets "lung detox" keyword |

### Recommendations

1. **Homepage title** should be: `BetterLungs® Lung Health Supplements | Breathe Better Naturally | Betterbrand`
2. **Collections page** should be: `All Lung & Respiratory Health Supplements | Betterbrand`
3. Remove duplicate brand mention from homepage title
4. Keep all titles under 60 characters

### Heading Hierarchy (Estimated from Content)

- Product pages appear to use product names as H1s (good)
- Blog posts use descriptive H1s targeting long-tail queries (good)
- **Potential issue**: Shopify themes often misuse headings for styling. Needs HTML source verification.

### Internal Linking

- Blog posts reference products (good for topical relevance)
- Product pages likely link to related products
- **Missing**: No visible content hub/pillar page linking strategy. The blog posts about mullein are individual articles without a clear hub connecting them.

---

## 4. Content Strategy & Topical Authority

### Existing Content Clusters

#### Mullein Cluster (STRONG)
- Mullein for Lungs: Complete FAQ Guide
- How to Use Mullein for Lung Support
- Mullein Tea Benefits for Lung Health
- Why Mullein Leaf Works for Lung Cleansing
- Mullein Tea for Lungs
- Simple Ways to Use Mullein for Lung Health
- What's the Best Form of Mullein Extract?
- Mullein Dosage Guide

#### Lung Health Cluster (MODERATE)
- How Smokers Can Support Lung Recovery Naturally
- Lung Detox Kit page
- Lung Detox Protocol product page

#### Third-Party Testing Cluster (THIN)
- Blog tagged "ThirdPartyTested" (comparison articles)

### Content Gaps (High-Priority Topics Missing)

1. **NAC (N-Acetyl Cysteine)** — A key ingredient with no dedicated content
2. **Pine Bark Extract** — No educational content despite being in the formula
3. **Elderberry for respiratory health** — Missing dedicated content
4. **Reishi Mushroom for lungs** — No targeted content
5. **COPD natural support** — Brand origin story mentions COPD but no content targeting it
6. **Vaping lung recovery** — Huge search demand, minimal content
7. **Seasonal allergy lung support** — Mentioned in reviews as a use case but no content
8. **Lung health for former smokers** — Only one article; needs expansion
9. **Comparison content** — "BetterLungs vs [competitor]" pages (only one exists)
10. **Glossary/education hub** — "What is an expectorant?", "What is a demulcent?", etc.

### Content Quality Assessment

**Strengths:**
- Articles reference the brand's PharmD founder and clinical trial data (81% efficacy stat)
- FAQ guide format is excellent for AEO
- Dosage guide provides specific, actionable information
- Timeline of benefits (Week 1, Month 1, etc.) is highly useful

**Weaknesses:**
- Content appears primarily product-focused rather than genuinely educational
- Limited citation of external peer-reviewed research
- No video content strategy visible
- No podcast or expert interview content
- Blog lacks author bylines with credentials (critical for health/YMYL content)

---

## 5. AEO (Answer Engine Optimization) Audit

### What is AEO?

AEO focuses on optimizing content so that AI-powered answer engines (Google AI Overviews, ChatGPT, Perplexity, Claude) cite your content when users ask questions. This is increasingly critical as zero-click searches grow.

### Current AEO Readiness: **POOR (C Grade)**

#### 5.1 Structured Data / Schema Markup

**Status: LIKELY INADEQUATE**

No evidence found of:
- **FAQPage schema** on blog FAQ content
- **Product schema** with full attributes (price, availability, reviews, ingredients)
- **Article schema** with author, datePublished, dateModified
- **Organization schema** with founder, founding date
- **MedicalEntity schema** or health-related structured data
- **Review/AggregateRating schema** for customer reviews
- **BreadcrumbList schema** for navigation
- **HowTo schema** on dosage/usage guides

**Impact:** Without structured data, the site is invisible to AI answer engines looking for machine-readable signals. Google's Rich Results (FAQ dropdowns, product ratings in SERPs, etc.) are also unavailable.

#### 5.2 AI Crawler Access

**Status: CRITICAL FAILURE**

The site returns **403 Forbidden** to non-browser user agents. This means:
- GPTBot (ChatGPT) — **BLOCKED**
- ClaudeBot (Claude/Perplexity) — **BLOCKED**
- Google-Extended (Gemini) — **BLOCKED** (likely)
- Other AI crawlers — **BLOCKED**

**Impact:** If AI crawlers cannot access the site, Betterbrand's content will NEVER appear as a cited source in AI-generated answers. Competitors who allow AI crawling will be cited instead, even if Betterbrand's content is superior.

#### 5.3 Content Format for AI Extraction

| Element | Present? | Notes |
|---------|----------|-------|
| Direct question-and-answer pairs | Partial | FAQ guide exists but not structured with schema |
| Concise, quotable definitions | Weak | Most content is narrative, not structured for extraction |
| Bulleted/numbered lists | Moderate | Some articles use lists |
| Data tables | Weak | Ingredient comparisons should be in tables |
| "What is X" definitions | Weak | Limited definitional content |
| Statistics/data points | Moderate | 81% clinical trial stat, 836K customers |
| Step-by-step instructions | Moderate | Dosage guide provides this |
| Expert attribution | Moderate | Dr. Chris mentioned but not consistently |

#### 5.4 Entity Optimization

For AI search engines to cite Betterbrand, the site needs to establish clear **entities**:

- **"Betterbrand"** — Needs a Knowledge Panel (currently none visible)
- **"BetterLungs"** — Should be established as a distinct product entity
- **"Dr. Chris Jackson"** — Needs stronger web presence as a medical authority
- **"Mullein for lungs"** — Betterbrand should own this topic

**Current entity optimization: WEAK** — No Wikipedia/Wikidata presence, no Knowledge Panel, limited structured data connecting the brand to its products and founder.

---

## 6. Technical SEO

### Platform: Shopify

**Known Shopify SEO Limitations:**
- Limited URL structure control (forced `/products/`, `/collections/`, `/blogs/` prefixes)
- Duplicate content from collection-filtered URLs
- Limited schema customization without apps
- robots.txt is partially locked
- No server-side rendering control

### Identified Technical Issues

| Issue | Severity | Details |
|-------|----------|---------|
| 403 on non-browser requests | **CRITICAL** | Blocks SEO crawlers and AI bots |
| Legacy product pages indexed | HIGH | `/products/betterlungs-old` still in Google index |
| Non-descriptive slugs | MEDIUM | `/products/blg` provides no SEO value |
| Potential duplicate URLs | MEDIUM | Collection-filtered URLs may duplicate product pages |
| International hreflang | MEDIUM | `/en-ca/` exists; proper hreflang needed |
| robots.txt inaccessible | HIGH | Cannot verify crawl directives |
| sitemap.xml inaccessible | HIGH | Cannot verify all pages are included |

### Page Speed (Estimated)

- Shopify sites typically perform adequately on Core Web Vitals
- Heavy product imagery may affect LCP (Largest Contentful Paint)
- Third-party scripts (reviews, analytics, chat) likely impact TBT (Total Blocking Time)
- **Recommendation:** Run Google PageSpeed Insights on key pages

### Mobile Optimization

- Shopify themes are generally responsive
- Supplement brands often have image-heavy pages that can be slow on mobile
- **Recommendation:** Test mobile usability via Google Search Console

---

## 7. Off-Page SEO & Brand Presence

### Multi-Channel Presence

| Channel | Status | Notes |
|---------|--------|-------|
| Amazon | Active | Multiple product listings, "Small Business Brand" |
| Walmart | Active | Product listings with customer reviews |
| eBay | Active | Third-party listings visible |
| CVS | Listed | Retail presence claimed |
| Walgreens | Listed | Retail presence claimed |
| GNC | Listed | Retail presence claimed |
| Trustpilot | **Weak** | Only 2 reviews despite 836K+ claimed customers |
| BBB | **Negative** | Complaints about unfulfilled orders |

### Review Profile Assessment

**MAJOR GAP:** The brand claims 836,000+ customers but has virtually no third-party review presence:
- **Trustpilot:** 2 reviews — severely undermines credibility
- **BBB:** Complaints present — unresolved delivery issues
- **Google Business:** Unknown
- **Amazon:** Reviews exist but not assessed in detail

**Impact on AEO:** AI answer engines weight third-party trust signals heavily. A brand with 836K customers should have thousands of verified third-party reviews. The near-zero Trustpilot presence is a red flag for both consumers and AI systems evaluating E-E-A-T.

### Press/Media Presence

- The site has a `/pages/betterbrand-features` page suggesting press coverage
- No major health publication features found in search results
- **Missing:** Healthline, WebMD, Medical News Today, or other authoritative health site mentions

### Backlink Profile (Estimated)

Without access to Ahrefs/SEMrush data, the backlink profile appears:
- **Moderate** from marketplace listings (Amazon, Walmart)
- **Weak** from editorial/health authority sites
- **Present** from review aggregator sites
- **Missing** from high-authority health/medical publications

---

## 8. Competitive Landscape

### Direct Competitors in Lung Health Supplements

1. **Zazzee** — Extra Strength Mullein 10:1 Extract (Amazon-focused)
2. **Dr. Tobias** — Lung Health Supplement (established supplement brand)
3. **HERBIFY** — Mullein Drops (tincture competitor)
4. **Herbamama** — Mullein supplement (Betterbrand has a comparison article against them)
5. **Generic Amazon sellers** — 15-in-1 mullein extract products at lower price points

### Competitive SEO Observations

- Betterbrand has **first-mover advantage** in branded "lung supplement" space
- Keyword "mullein for lungs" is highly competitive with Betterbrand's FAQ guide ranking
- Price point (~$40-45/bottle) is premium vs. competitors at $15-25
- Competitors are primarily Amazon-native brands without strong DTC presence
- **Opportunity:** Most competitors lack the PharmD founder story and clinical trial data

---

## 9. E-E-A-T Assessment

### Experience

| Signal | Status | Score |
|--------|--------|-------|
| Founder's military/medical background | Strong | A |
| Clinical trial data (Citruslabs study) | Moderate | B |
| Customer testimonials on site | Present | B |
| Third-party verified reviews | Weak | D |
| User-generated content | Minimal | C |

### Expertise

| Signal | Status | Score |
|--------|--------|-------|
| PharmD credentials | Strong | A |
| Scientific ingredient explanations | Moderate | B |
| Peer-reviewed citations | Weak | C- |
| Author bylines on blog content | Missing | D |
| Expert contributor content | Missing | D |

### Authoritativeness

| Signal | Status | Score |
|--------|--------|-------|
| Domain age/history | Moderate | B |
| Brand mentions in press | Weak | C |
| Backlinks from authority sites | Weak | C |
| Industry recognition/awards | Not visible | D |
| Retail partnerships (CVS, GNC) | Strong | A- |

### Trustworthiness

| Signal | Status | Score |
|--------|--------|-------|
| Third-party lab testing (Eurofins) | Strong | A |
| GMP certification | Strong | A |
| 365-day money-back guarantee | Strong | A |
| BBB complaints | Negative | D |
| Trustpilot review gap | Negative | D |
| SSL/HTTPS | Present | A |

### Overall E-E-A-T: **B** (Strong foundation, execution gaps)

---

## 10. Priority Recommendations

### CRITICAL (Do Immediately)

#### 1. Fix AI Crawler Access (AEO Impact: HIGHEST)
- **Issue:** 403 errors block all AI crawlers from indexing content
- **Action:** Update Cloudflare/server rules to allow GPTBot, ClaudeBot, PerplexityBot, GoogleOther, and other AI crawler user agents
- **Impact:** Without this fix, all other AEO efforts are wasted
- **Effort:** Low (server configuration change)

#### 2. Implement Comprehensive Schema Markup (AEO Impact: HIGH)
- **Action:** Add the following structured data across the site:
  - `FAQPage` schema on all FAQ content and product FAQ sections
  - `Product` schema with price, availability, aggregateRating, brand, ingredients
  - `Organization` schema with founder, foundingDate, logo
  - `Article` schema with author credentials on all blog posts
  - `BreadcrumbList` schema on all pages
  - `Review` / `AggregateRating` schema for customer reviews
  - `MedicalWebPage` or `HealthTopicContent` where applicable
- **Impact:** Enables rich results in Google SERPs and makes content machine-readable for AI engines
- **Effort:** Medium (Shopify app or custom Liquid code)

#### 3. Remove/Redirect Legacy Product Pages
- **Action:** 301 redirect `/products/betterlungs-old` to `/products/betterlungs`
- **Action:** Rename `/products/blg` to `/products/mullein-gummies` with 301 redirect
- **Impact:** Eliminates duplicate content, consolidates link equity
- **Effort:** Low

### HIGH PRIORITY (Next 30 Days)

#### 4. Add Author Bylines with Credentials to All Blog Content
- **Issue:** Health/YMYL content without visible author credentials is penalized by Google
- **Action:** Add "Written by Dr. Chris Jackson, PharmD" or "Reviewed by Dr. Chris Jackson, PharmD" to every blog post with a linked author bio page
- **Impact:** Major E-E-A-T boost, especially for AI answer engine citation
- **Effort:** Low-Medium

#### 5. Create an Author/Expert Bio Page
- **Action:** Create `/pages/dr-chris-jackson` with full credentials, publications, media appearances
- **Action:** Link from all blog posts and product pages
- **Impact:** Establishes the expert entity for Google's Knowledge Graph
- **Effort:** Low

#### 6. Optimize Homepage Title Tag
- **Current:** "Betterbrand | Supplements For Better Living | Betterbrand"
- **Recommended:** "BetterLungs® Lung Health Supplements | Breathe Better Naturally | Betterbrand"
- **Impact:** Captures high-intent homepage traffic for core keywords
- **Effort:** Very Low

#### 7. Build Third-Party Review Presence
- **Action:** Actively request Trustpilot reviews from existing customers (email/SMS campaigns)
- **Action:** Respond professionally to BBB complaints
- **Action:** Claim Google Business Profile if not done
- **Target:** 500+ Trustpilot reviews within 6 months
- **Impact:** Trust signals for both users and AI engines
- **Effort:** Medium (ongoing)

### MEDIUM PRIORITY (Next 60 Days)

#### 8. Fill Content Gaps for Topical Authority
Create dedicated, authoritative content for:
- "NAC for Lung Health: What the Research Says" (targets NAC keyword cluster)
- "Pine Bark Extract Benefits for Respiratory Health"
- "Elderberry for Lungs and Immune Support"
- "Reishi Mushroom and Respiratory Health"
- "Vaping Lung Recovery: A Science-Based Guide"
- "COPD Natural Support: What Supplements May Help"
- "Lung Health for Former Smokers: Complete Recovery Guide"
- "Best Supplements for Seasonal Allergies and Breathing"

Each should:
- Include Dr. Chris Jackson's byline
- Cite peer-reviewed studies (PubMed links)
- Use FAQ schema for question-answer sections
- Include comparison tables
- Be 2,000+ words for pillar content

#### 9. Create a Pillar Page / Content Hub
- **Action:** Create `/pages/lung-health-guide` as a comprehensive pillar page
- **Action:** Interlink all mullein, NAC, lung health blog posts to this hub
- **Action:** Use this as the definitive "lung health" resource
- **Impact:** Establishes topical authority and improves internal link architecture
- **Effort:** Medium

#### 10. Optimize Content for AI Answer Extraction
For all existing and new blog content:
- Start articles with a 2-3 sentence direct answer to the title question
- Use `<h2>` headings phrased as questions ("What is mullein?", "How does NAC help lungs?")
- Include quotable statistics and data points early in content
- Add comparison tables for ingredients and products
- Include "Key Takeaways" or "Quick Answer" boxes at the top
- Structure FAQ sections with exact questions users ask

### LOWER PRIORITY (Next 90+ Days)

#### 11. Pursue High-Authority Health Backlinks
- **Action:** Pitch expert commentary to Healthline, WebMD, Verywell Health
- **Action:** Submit clinical trial data to health publications
- **Action:** Create linkable assets (infographics, original research)
- **Impact:** Dramatically improves domain authority and AI citation likelihood

#### 12. Build Knowledge Panel Presence
- **Action:** Create/update Wikidata entry for Betterbrand
- **Action:** Ensure consistent NAP (Name, Address, Phone) across all platforms
- **Action:** Claim all Google features (Business Profile, Merchant Center)
- **Impact:** Brand entity establishment in Google's Knowledge Graph

#### 13. Video Content Strategy
- **Action:** Create YouTube content featuring Dr. Chris explaining lung health topics
- **Action:** Embed videos on corresponding blog posts
- **Impact:** Video results in SERPs, YouTube SEO, additional E-E-A-T signals

#### 14. International SEO
- **Action:** Verify hreflang implementation for `/en-ca/` pages
- **Action:** Determine if separate content strategy needed for Canadian market
- **Impact:** Prevents international duplicate content issues

---

## Summary Scorecard

| Category | Current | Potential | Key Blocker |
|----------|---------|-----------|-------------|
| On-Page SEO | B | A | Title tag optimization, heading structure |
| Content Strategy | B+ | A+ | Content gaps in ingredient education |
| AEO Readiness | C | A | 403 blocks + no schema markup |
| Technical SEO | C+ | A- | Crawler access, legacy redirects |
| Off-Page SEO | B- | A | Third-party reviews, authority backlinks |
| E-E-A-T | B | A+ | Author bylines, peer-reviewed citations |

### The Single Most Impactful Change

**Unblock AI crawlers.** Until trybetterbrand.com allows GPTBot, ClaudeBot, PerplexityBot, and other AI user agents to access the site, the brand is invisible to the fastest-growing search channel. This single configuration change could transform their AEO performance overnight.

---

## Sources

- [Betterbrand Homepage](https://www.trybetterbrand.com/)
- [BetterLungs Capsules](https://www.trybetterbrand.com/products/betterlungs)
- [BetterLungs Gummies](https://www.trybetterbrand.com/products/betterlungs-r-mullein-gummies)
- [BetterMushrooms](https://www.trybetterbrand.com/products/better-mushrooms)
- [Mullein FAQ Guide](https://www.trybetterbrand.com/blogs/learn/mullein-faq-guide)
- [Our Story](https://www.trybetterbrand.com/pages/our-story)
- [All Products](https://www.trybetterbrand.com/collections/all)
- [Lung Detox Kit](https://www.trybetterbrand.com/pages/lungdetoxkit)
- [BetterLungs on Amazon](https://www.amazon.com/Betterbrand-Mullein-Leaf-Extract-Lungs/dp/B08FF4J72S)
- [BetterLungs on Walmart](https://www.walmart.com/ip/Betterbrand-BetterLungs-Daily-Respiratory-Health-Supplement-Mullein-Leaf-Elderberry-Vitamin-D-Ginseng-Reishi-Mushroom-Lung-Health-Allergy-Sinus-Mucus/230098851)
- [Trustpilot Reviews](https://www.trustpilot.com/review/trybetterbrand.com)
- [BBB Profile](https://www.bbb.org/us/tx/san-antonio/profile/vitamins-and-supplements/betterbrands-0825-1000216856/complaints)
- [JustSupplementReviews - BetterLungs Review](https://justsupplementreviews.com/lung-health/betterlungs-review/)
- [FitnessClone - BetterLungs Review](https://fitnessclone.com/betterbrand-betterlungs-review/)
- [Google Rich Results Test](https://search.google.com/test/rich-results)
