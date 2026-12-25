# Technical SEO Audit Checklist

What I check when a site is not showing up properly in Google. Start with P1.

Need this done for you? [Message me on LinkedIn](https://www.linkedin.com/in/dilipkumar01/).

P1 = blocks search visibility, P2 = weakens it, P3 = polish.

## 1. Crawling
- [ ] P1 `robots.txt` does not return a server error and does not block important pages, CSS or JavaScript
- [ ] P1 No 5xx errors during a full crawl
- [ ] P2 XML sitemap lists only canonical URLs that return 200
- [ ] P2 Sitemap is submitted in Google Search Console
- [ ] P2 Internal links do not point to 404 pages
- [ ] P3 No redirect chains or loops

## 2. Indexing
- [ ] P1 Important pages have no accidental `noindex` (meta tag or `X-Robots-Tag` header)
- [ ] P1 Canonical tags point to the preferred, live URL
- [ ] P1 Only one version of the site resolves (https, and either www or non-www)
- [ ] P2 Search Console page indexing report reviewed, with each exclusion reason explained
- [ ] P2 Duplicate URLs from parameters, filters or trailing slashes are handled

Note: blocking a URL in `robots.txt` does not remove it from the index. To keep a page out of results, allow crawling and use `noindex`.

## 3. Page experience
Google's "good" thresholds for Core Web Vitals, measured at the 75th percentile of real visits:

| Metric | Good |
|---|---|
| Largest Contentful Paint | 2.5 s or less |
| Interaction to Next Paint | 200 ms or less |
| Cumulative Layout Shift | 0.1 or less |

- [ ] P2 Key templates checked in PageSpeed Insights, mobile first
- [ ] P2 Pages work on small screens without horizontal scrolling
- [ ] P2 HTTPS everywhere, with no mixed content

## 4. Structure and markup
- [ ] P2 Important pages are reachable within a few clicks of the home page
- [ ] P2 No orphan pages
- [ ] P2 Each page has a unique title and a clear main heading
- [ ] P3 Structured data passes the Rich Results Test and matches visible content

## 5. Reporting template

| Issue | Pages affected | Priority | How to fix | Owner | Status |
|---|---|---|---|---|---|
| | | | | | |

## Tools
Google Search Console, PageSpeed Insights, Screaming Frog SEO Spider, Rich Results Test.

## Need help?

**Free:** stuck using this checklist? [Open an issue](https://github.com/dilipkumar06/technical-seo-audit-checklist/issues) and describe what happened. I'll help you there.

**Done for you:** Want a full technical SEO audit with a prioritised fix list? I can do it. I've worked in SEO since 2020. [Message me on LinkedIn](https://www.linkedin.com/in/dilipkumar01/) with your website address, and I'll suggest a package and quote.
