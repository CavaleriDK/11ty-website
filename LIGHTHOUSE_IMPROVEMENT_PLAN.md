# Lighthouse Score Improvement Plan for 11ty.dev

## Overview

This document outlines a comprehensive plan for identifying and improving pages on the 11ty.dev website that do not achieve perfect Lighthouse scores (100,100,100,100 for Performance, Accessibility, Best Practices, and SEO).

## Current Configuration

The website uses `@netlify/plugin-lighthouse` configured in `netlify.toml` with thresholds set to 1.0 (perfect scores required) for all categories:
- Performance: 1.0
- Accessibility: 1.0
- Best Practices: 1.0
- SEO: 1.0

---

## Phase 1: Testing Strategy

### Option A: Use Google PageSpeed Insights API

Create a script to test pages using the PageSpeed Insights API:

```javascript
// scripts/lighthouse-test.js
import "dotenv/config";

const PAGESPEED_API_KEY = process.env.PAGESPEED_API_KEY;
const BASE_URL = "https://www.11ty.dev";

// Key pages to test
const PAGES_TO_TEST = [
  "/",
  "/docs/",
  "/blog/",
  "/docs/config/",
  "/docs/collections/",
  "/docs/filters/",
  "/docs/plugins/",
  "/docs/plugins/image/",
  "/docs/data/",
  "/docs/pagination/",
  "/docs/layouts/",
  "/speedlify/",
];

async function testPage(path) {
  const url = encodeURIComponent(`${BASE_URL}${path}`);
  const apiUrl = `https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=${url}&key=${PAGESPEED_API_KEY}&category=performance&category=accessibility&category=best-practices&category=seo&strategy=mobile`;

  const response = await fetch(apiUrl);
  const data = await response.json();

  const scores = {
    performance: Math.round(data.lighthouseResult.categories.performance.score * 100),
    accessibility: Math.round(data.lighthouseResult.categories.accessibility.score * 100),
    bestPractices: Math.round(data.lighthouseResult.categories["best-practices"].score * 100),
    seo: Math.round(data.lighthouseResult.categories.seo.score * 100),
  };

  return { path, scores, isPerfect: Object.values(scores).every(s => s === 100) };
}

async function runTests() {
  console.log("Testing Lighthouse scores for 11ty.dev pages...\n");

  const results = [];
  for (const path of PAGES_TO_TEST) {
    console.log(`Testing: ${path}`);
    const result = await testPage(path);
    results.push(result);

    const status = result.isPerfect ? "PERFECT" : "NEEDS IMPROVEMENT";
    console.log(`  ${status}: P=${result.scores.performance} A=${result.scores.accessibility} BP=${result.scores.bestPractices} SEO=${result.scores.seo}\n`);

    // Rate limiting - 1 request per second
    await new Promise(r => setTimeout(r, 1000));
  }

  console.log("\n=== SUMMARY ===");
  console.log("Pages needing improvement:");
  results
    .filter(r => !r.isPerfect)
    .forEach(r => console.log(`  ${r.path}: P=${r.scores.performance} A=${r.scores.accessibility} BP=${r.scores.bestPractices} SEO=${r.scores.seo}`));
}

runTests();
```

### Option B: Local Lighthouse CLI Testing

```bash
# Install lighthouse CLI
npm install -g lighthouse

# Test individual pages
lighthouse https://www.11ty.dev/ --output=json --output-path=./reports/homepage.json
lighthouse https://www.11ty.dev/docs/ --output=json --output-path=./reports/docs.json
```

---

## Phase 2: Common Issues and Fixes

### Performance Issues

#### 1. Large Images
**Problem**: Unoptimized images increase page load time.
**Solution**: The site already uses `@11ty/eleventy-img` for optimization. Ensure all images use it:
```javascript
// Already configured in eleventy.config.js
eleventyConfig.addPlugin(eleventyImagePlugin, {
  formats: process.env.NODE_ENV === "production" ? ["avif", "jpeg"] : ["auto"],
  urlPath: "/img/built/",
  defaultAttributes: {
    loading: "lazy",
    decoding: "async",
  },
});
```

**Action Items**:
- Audit images not going through the image plugin
- Ensure `loading="lazy"` is on all below-the-fold images
- Add explicit `width` and `height` attributes to prevent layout shifts

#### 2. Render-Blocking Resources
**Problem**: CSS/JS blocking first paint.
**Solution**:
- Inline critical CSS
- Defer non-critical JS
- The site uses `<is-land>` for lazy-loading components - verify all interactive components use it

#### 3. Unused JavaScript
**Problem**: JS libraries loaded but not fully used.
**Solution**:
- Review `speedlify-score.js`, `seven-minute-tabs.js`, etc.
- Ensure they're only loaded on pages that need them via `<is-land>`

#### 4. Font Loading
**Problem**: Custom fonts can delay text rendering.
**Solution**: Check `getGoogleFontsCss` in data files:
- Use `font-display: swap`
- Consider preloading critical fonts
- Self-host fonts if possible

### Accessibility Issues

#### 1. Color Contrast
**Problem**: Text doesn't meet WCAG contrast requirements.
**Action Items**:
- Run automated accessibility audit
- Check all link colors, especially light text on colored backgrounds
- Verify code syntax highlighting colors meet contrast ratios

#### 2. Missing Alt Text
**Problem**: Images without descriptive alt attributes.
**Solution**: The shortcodes provide alt text - verify all usages:
```javascript
// From eleventy.config.js
shortcodes.image = async function (filepath, alt, widths, classes, sizes, attributes) {
  // alt parameter is required
}
```

#### 3. Form Labels and ARIA
**Problem**: Form inputs without labels, missing ARIA attributes.
**Action Items**:
- Audit search functionality (Pagefind)
- Verify filter components have proper ARIA
- Check `<filter-container>` web component accessibility

#### 4. Focus Indicators
**Problem**: Custom styles may remove focus outlines.
**Action Items**:
- Ensure `:focus-visible` styles are visible
- Check all interactive elements (links, buttons, tabs)

#### 5. Heading Hierarchy
**Problem**: Skipped heading levels (h1 -> h3).
**Action Items**:
- Audit all templates for proper heading hierarchy
- Each page should have exactly one h1

### Best Practices Issues

#### 1. HTTPS and Security Headers
**Problem**: Missing security headers.
**Solution**: Add to `netlify.toml`:
```toml
[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
```

#### 2. Console Errors
**Problem**: JavaScript errors in console.
**Action Items**:
- Test all pages for JS errors
- Fix any 404s for assets
- Ensure all external resources are available

#### 3. Deprecated APIs
**Problem**: Using deprecated browser APIs.
**Action Items**:
- Review third-party scripts for deprecation warnings
- Update any outdated dependencies

### SEO Issues

#### 1. Meta Descriptions
**Problem**: Missing or duplicate meta descriptions.
**Solution**: Ensure all pages have unique descriptions in frontmatter:
```yaml
---
title: Page Title
description: Unique description for this specific page
---
```

**Action Items**:
- Audit all documentation pages for descriptions
- Add descriptions to blog posts if missing

#### 2. Canonical URLs
**Problem**: Missing or incorrect canonical URLs.
**Solution**: Verify canonical tags are present in `layouts/base.njk`

#### 3. Structured Data
**Problem**: Missing or invalid schema.org markup.
**Action Items**:
- Add JSON-LD structured data for:
  - Organization
  - WebSite (with search action)
  - Breadcrumbs
  - Blog posts (Article)

#### 4. robots.txt and Sitemap
**Action Items**:
- Verify sitemap.xml is generated and valid
- Check robots.txt allows proper crawling

---

## Phase 3: Page-Specific Improvements

### Homepage (`/`)

Priority fixes:
1. **Largest Contentful Paint (LCP)**: Optimize hero section
   - Preload any hero images
   - Inline critical CSS for above-the-fold content
2. **Cumulative Layout Shift (CLS)**: Reserve space for dynamic content
   - Set dimensions on all images
   - Reserve space for sponsor images

### Documentation Pages (`/docs/*`)

Priority fixes:
1. **Performance**: Code blocks can be large
   - Consider lazy-loading large code examples
   - Ensure syntax highlighting CSS is minimal
2. **Accessibility**: Table of contents navigation
   - Verify TOC links have proper ARIA
   - Skip links for main content

### Blog Pages (`/blog/*`)

Priority fixes:
1. **Images**: Blog posts may have unoptimized images
   - Audit all blog post images
   - Ensure eleventy-img processes them
2. **YouTube Embeds**: Using lite-youtube-embed (good!)
   - Verify accessibility of video embeds

### Speedlify/Starters Page

Priority fixes:
1. **Many external images**: Screenshot services
   - Lazy load all screenshots
   - Provide appropriate fallbacks
2. **Performance data loading**: Via `<is-land>` (good!)
   - Verify no blocking requests

---

## Phase 4: Implementation Checklist

### Quick Wins (Can do immediately)
- [ ] Add security headers to netlify.toml
- [ ] Audit and fix missing meta descriptions
- [ ] Add width/height to all images
- [ ] Verify all images have alt text
- [ ] Check heading hierarchy in templates

### Medium Effort
- [ ] Audit and optimize font loading
- [ ] Review and minimize CSS bundle
- [ ] Add structured data (JSON-LD)
- [ ] Improve color contrast where needed
- [ ] Add skip navigation links

### Larger Projects
- [ ] Comprehensive accessibility audit with screen reader
- [ ] Critical CSS extraction and inlining
- [ ] Service worker for caching (if appropriate)
- [ ] Core Web Vitals monitoring setup

---

## Phase 5: Monitoring and Maintenance

### Set Up Continuous Monitoring

1. **PageSpeed Insights API Integration**
   - Run automated tests on deploy
   - Store historical data

2. **Real User Monitoring (RUM)**
   - Consider adding Web Vitals tracking
   - Monitor Core Web Vitals over time

3. **CI/CD Integration**
   - The Netlify Lighthouse plugin already runs on builds
   - Consider adding pre-merge checks

### Regular Audits
- Monthly manual Lighthouse runs on key pages
- Quarterly comprehensive accessibility review
- Annual security header review

---

## Resources

- [Google PageSpeed Insights](https://pagespeed.web.dev/)
- [Lighthouse Documentation](https://developer.chrome.com/docs/lighthouse/)
- [Web Vitals](https://web.dev/vitals/)
- [WCAG Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [Eleventy Image Plugin](https://www.11ty.dev/docs/plugins/image/)
- [is-land Component](https://github.com/11ty/is-land)

---

## Next Steps

1. Run the PageSpeed Insights API script to get current scores for all pages
2. Prioritize pages with lowest scores
3. Address issues category by category (Performance → Accessibility → Best Practices → SEO)
4. Re-test after each fix to validate improvements
5. Document all changes made
