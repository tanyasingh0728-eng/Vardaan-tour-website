# On-page SEO checklist

Read this before creating or changing any page. It covers blog posts and service pages.
Technical SEO (sitemaps, robots.txt, Core Web Vitals) is covered separately.

## 1. Head and metadata
- [ ] Title tag: 50–60 characters, primary keyword near the start
- [ ] Meta description: 150–160 characters, with keyword, benefit and soft CTA
- [ ] Canonical URL set to prevent duplicates
- [ ] Open Graph: `og:title`, `og:description`, `og:image` (1200×630), `og:url`, `og:type`
- [ ] Twitter Card: `summary_large_image`, title, description, image
- [ ] Language attribute on `<html>` (e.g. `lang="en"`)
- [ ] Viewport meta tag for responsive rendering
- [ ] Favicon and `apple-touch-icon`
- [ ] Charset meta: `<meta charset="utf-8">`

## 2. URL structure
- [ ] Short slug, under 60 characters
- [ ] Primary keyword in the slug
- [ ] Hyphens only, never underscores
- [ ] Lowercase only
- [ ] No stop words ("the", "a", "of") unless necessary
- [ ] Logical hierarchy: `/services/[slug]`, `/blog/[slug]`

## 3. Headings
- [ ] Exactly one H1 per page, containing the primary keyword
- [ ] Logical H2 → H3 hierarchy, never skipping levels
- [ ] H2s use supporting keywords and questions from the cluster
- [ ] No keyword stuffing; write naturally

## 4. Copy and body
- [ ] Primary keyword in the first 100 words
- [ ] Direct answer to the query in the first paragraph
- [ ] Length matches the SERP average (within 20% of the top 3)
- [ ] Short paragraphs (1–4 sentences)
- [ ] Readability: 8th–10th grade level
- [ ] Active voice preferred
- [ ] Bold key phrases, sparingly
- [ ] Bullets and numbered lists where appropriate

## 5. FAQ section (every blog post)
- [ ] 4–8 questions from **DataForSEO** question keywords + "People Also Ask"
- [ ] Direct answers, 2–4 sentences each
- [ ] FAQ schema (JSON-LD) applied

We use DataForSEO, not Semrush (location India, language `en`):
- Question volumes: `/v3/dataforseo_labs/google/keyword_suggestions/live`, with a regex
  filter for keywords starting how/what/when/where/which/why/is/are/can/does/do/will/should
- People Also Ask: `/v3/serp/google/organic/live/advanced` with `people_also_ask_click_depth: 2`

## 6. Images
- [ ] Alt text describes the image, plus the keyword where natural
- [ ] Descriptive filenames with hyphens, e.g. `emergency-plumber-toronto.webp`
- [ ] WebP, compressed under 200 KB
- [ ] Width and height attributes specified (prevents CLS)
- [ ] Lazy loading (`loading="lazy"`) below the fold
- [ ] Responsive `srcset` where needed
- [ ] Featured/hero image for social sharing

## 7. Internal links
- [ ] 3–5 internal links per post
- [ ] Link to related blog posts and relevant service pages
- [ ] Descriptive anchor text, never "click here" or "read more"
- [ ] Contextually placed in body copy
- [ ] Breadcrumbs on every page

## 8. External links
- [ ] 2–3 external links to authoritative sources (.gov, .edu, major industry)
- [ ] Relevant to the topic
- [ ] Open in a new tab with `rel="noopener"`
- [ ] `rel="nofollow"` for sponsored links

## 9. Schema markup (JSON-LD in `<head>`)
- [ ] Article schema on blog posts
- [ ] LocalBusiness schema, most specific subtype (for Vardaan: `TravelAgency`)
- [ ] Service schema on service pages
- [ ] FAQ schema wherever an FAQ section exists
- [ ] BreadcrumbList schema on every page
- [ ] Organization schema site-wide
- [ ] Author/Person schema for bylines

## 10. E-E-A-T signals
- [ ] Author byline with name on every blog post
- [ ] Author bio with credentials (years, qualifications)
- [ ] Link to the author's dedicated page
- [ ] Published date displayed
- [ ] "Last updated" date when refreshed
- [ ] Real stories, numbers and opinions from the business voice file
- [ ] Cite authoritative sources
- [ ] About page with full company credentials
- [ ] Contact page with real address, phone and hours

## 11. Accessibility
- [ ] Semantic HTML5: `<header>`, `<nav>`, `<main>`, `<article>`, `<footer>`
- [ ] ARIA labels on interactive elements where needed
- [ ] Colour contrast meets WCAG AA (4.5:1 body text)
- [ ] Focus indicators visible on interactive elements
- [ ] Alt text on all images (empty `alt=""` for decorative)
- [ ] Descriptive link text
- [ ] Skip-to-content link for keyboard users

## 12. Mobile and responsive
- [ ] Responsive layout
- [ ] Touch targets minimum 48×48 px
- [ ] Body font minimum 16 px
- [ ] No horizontal scroll at any viewport
- [ ] No intrusive interstitials

## 13. Social preview
- [ ] OG image optimised: 1200×630, under 1 MB
- [ ] Twitter Card image: 1200×600
- [ ] Compelling `og:description`, different from the meta description if valuable

## 14. Conversion elements (service pages only)
- [ ] Primary CTA above the fold
- [ ] Phone number with click-to-call (`tel:`)
- [ ] Multiple CTA placements throughout the page
- [ ] Trust signals: reviews, ratings, licences, years
- [ ] Testimonials with names (photos where possible)
- [ ] Service-area coverage listed
- [ ] Business hours displayed
- [ ] Physical address with embedded map

## 15. Long-form content (1,500+ words)
- [ ] Table of contents with anchor links at the top
- [ ] Jump links for each H2
- [ ] Back-to-top button

---

## Notes for this website
- Blog posts live in `project/blog/` and use root links (`/auli`, `/assets/...`), because the page sits one folder down. `project/blog/places-to-visit-in-auli.html` is the model to copy.
- Every page must keep the Google Ads and Analytics code in its `<head>`.
- When a page's address changes, add a 301 line to `project/_redirects`.
- Never invent author names, credentials, reviews or prices. Ask for them, or leave them out.
