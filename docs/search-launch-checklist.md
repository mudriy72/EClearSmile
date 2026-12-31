# Search launch and maintenance checklist

Production domain: https://eclearsmile.com. Do not connect domain, publish, create paid services or submit private previews for indexing without owner approval.

## Already in main
Eight patient pages with unique metadata, canonical URLs, practice and doctor JSON-LD, visible FAQs, internal links, sitemap and crawler rules. Search crawlers (including Googlebot, Bingbot, OAI-SearchBot, PerplexityBot, Applebot) are allowed by the general robots rule on public pages. robots.txt is not access control.

## Launch checks
- Confirm final HTTPS domain and canonical redirect behavior; validate all eight URLs and sitemap return 200.
- Verify Google Search Console via DNS or approved method; submit sitemap; inspect homepage URL.
- Verify Bing Webmaster Tools and submit sitemap. Generate IndexNow key and serve its verification file before enabling submissions on actual changed public URLs.
- Check Cloudflare verified bot access, caching, compression and security rules. Do not allow bots into authenticated portals or expose clinical data.
- Confirm Google Business website link and introductory post Learn more button. Link verified social profiles only.
- Validate structured data using Google Rich Results Test and Schema Markup Validator. No invented reviews or ratings.
- Measure mobile and desktop Core Web Vitals with PageSpeed Insights and real-world data when available.
- Optimize original images into appropriately sized WebP/AVIF derivatives, compare visual quality before replacing references; retain originals.
- Add accurate doctor-reviewed video transcripts where available, and video metadata only when the required source facts are confirmed.
- Review FAQ claims and clinical accuracy before launch.

## Monthly review (not activated)
Google Search Console impressions, clicks, CTR and average position by query/page; Bing search metrics; indexing errors; organic landing pages; genuine review count; local visibility; broken links; mobile performance; sampled AI search citations (record prompt, provider, date and citations; results vary). Avoid patient identifiers. No paid tools unless approved. No fake clicks, reviews, bought links or automated mass content.

## Operational prerequisites
Public DNS/hosting and account verification are not yet completed. IndexNow, webmaster tools, external monitoring, social profiles and review invitations are not activated. Patient portal review invitations must be non-incentivized, neutral, not review-gated, and privacy-aware.
