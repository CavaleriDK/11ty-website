# Lighthouse Score Improvement Plan

This document outlines strategies to improve Lighthouse scores across all four categories: Performance, Accessibility, Best Practices, and SEO.

## Current Setup

The site uses `@netlify/plugin-lighthouse` with thresholds set to **1.0 (100%)** for all categories in `netlify.toml`:
- Performance: 1.0
- Accessibility: 1.0
- Best Practices: 1.0
- SEO: 1.0

## Analysis Summary

Based on codebase analysis, the site already implements many best practices:
- Lazy loading images (`loading="lazy"`, `decoding="async"`)
- Async CSS loading with `fetchpriority="low"`
- CSS minification via `cssmin` filter
- Proper ARIA attributes and semantic HTML
- Preconnect hints for external resources

---

## Performance Improvements

### 1. Image Optimization
**Current State:** Uses `@11ty/eleventy-img` for image optimization.

**Recommendations:**
- [ ] Ensure all images have explicit `width` and `height` attributes to prevent layout shifts (CLS)
- [ ] Review `eleventy.config.js:73-97` - the `image` shortcode already sets good defaults
- [ ] Consider adding `sizes` attribute to responsive images for better resource selection
- [ ] Audit third-party image services (screenshot.11ty.dev, indieweb-avatar.11ty.dev) for performance

### 2. Critical CSS
**Current State:** Inline CSS is minified in `base.njk:110`.

**Recommendations:**
- [ ] Review which CSS is inlined vs async-loaded in `base.njk:62-127`
- [ ] Consider extracting above-the-fold critical CSS for key pages
- [ ] Audit the async.css bundle size (generated from `src/css/async.njk`)

### 3. JavaScript Optimization
**Current State:** Uses `type="module"` for JS, `is-land` for lazy hydration.

**Recommendations:**
- [ ] Audit JavaScript bundle sizes in `src/js/eleventy-js.njk`
- [ ] Review all `is-land` implementations for proper lazy loading
- [ ] Consider deferring non-critical scripts
- [ ] Check for unused JavaScript

### 4. Font Loading
**Current State:** Uses Google Fonts with preconnect.

**Recommendations:**
- [ ] Review `robotoMonoGoogleFontsCss.js` - ensure font-display: swap is used
- [ ] Consider self-hosting critical fonts
- [ ] Verify preconnect hints in `base.njk:107-108`

### 5. Third-Party Resources
**Recommendations:**
- [ ] Audit external service calls:
  - Screenshot service: `v1.screenshot.11ty.dev`
  - Avatar service: `v1.indieweb-avatar.11ty.dev`
  - OpenGraph service: `v1.opengraph.11ty.dev`
- [ ] Consider lazy loading these resources
- [ ] Add appropriate caching headers

---

## Accessibility Improvements

### 1. Images
**Current State:** Most images have alt attributes via shortcodes.

**Recommendations:**
- [ ] Audit `eleventy.config.js` shortcodes for consistent alt text:
  - `communityAvatar` (line 29-41)
  - `avatar` (line 42-65)
  - `getScreenshotHtml` (line 98-154)
- [ ] Ensure all decorative images have `alt=""` or `aria-hidden="true"`
- [ ] Review `defaultAvatarHtml` for meaningful alt text

### 2. Color Contrast
**Current State:** Has dark mode support in CSS.

**Recommendations:**
- [ ] Audit color contrast ratios in:
  - `src/_includes/index.css` (color variables on lines 1-18)
  - Link colors: `--link-color_light: #222` vs `--link-color_dark: #fff`
- [ ] Check contrast for code blocks, blockquotes, and secondary text

### 3. Keyboard Navigation
**Recommendations:**
- [ ] Ensure all interactive elements are keyboard accessible
- [ ] Review focus states in CSS
- [ ] Audit `is-land` components for keyboard support

### 4. ARIA & Semantic HTML
**Current State:** Uses semantic HTML and ARIA attributes.

**Recommendations:**
- [ ] Verify all navigation landmarks have proper labels
- [ ] Audit `tablist/tabpanel` implementations in `syntax-chooser-tablist.11ty.js`
- [ ] Review `breadcrumb` navigation in `layouts/docs.njk`

### 5. Skip Links
**Current State:** Has skip link implementation in `index.css:562-584`.

**Recommendations:**
- [ ] Verify skip link targets exist (`#skip-content`)
- [ ] Test visibility on focus

---

## Best Practices Improvements

### 1. HTTPS
**Recommendations:**
- [ ] Ensure all resources use HTTPS
- [ ] Audit external links for mixed content

### 2. Security Headers
**Current State:** Some headers defined in `netlify.toml:107-118`.

**Recommendations:**
- [ ] Review and expand security headers
- [ ] Consider adding CSP headers

### 3. JavaScript Errors
**Recommendations:**
- [ ] Test for console errors in production build
- [ ] Review error handling in JS components

### 4. Deprecated APIs
**Recommendations:**
- [ ] Audit for deprecated browser APIs
- [ ] Check for outdated library usage

---

## SEO Improvements

### 1. Meta Tags
**Current State:** Has Open Graph tags in `base.njk:41-51`.

**Recommendations:**
- [ ] Verify all pages have unique, descriptive titles
- [ ] Ensure meta descriptions are present and unique
- [ ] Review `eleventyComputed` settings in `base.njk:13-25`

### 2. Structured Data
**Recommendations:**
- [ ] Consider adding JSON-LD structured data for:
  - Documentation pages (TechArticle schema)
  - Blog posts (Article schema)
  - Organization information

### 3. Crawlability
**Current State:** Has RSS feeds defined.

**Recommendations:**
- [ ] Verify robots.txt is present
- [ ] Check sitemap.xml generation
- [ ] Review canonical URLs

### 4. Mobile Friendliness
**Current State:** Has responsive CSS with media queries.

**Recommendations:**
- [ ] Verify viewport meta tag (present in `base.njk:31`)
- [ ] Test touch targets are appropriately sized
- [ ] Review breakpoints in CSS

---

## Starter Project Scores

The site displays Lighthouse scores for starter projects via Speedlify integration:
- Data source: `https://eleventy-starters--speedlify.netlify.app/`
- Component: `speedlify-score` web component
- Filter: `lighthousePerfectScore` checks for `lighthouse.total === 400`

**Note:** These scores are for external starter projects, not the 11ty.dev website itself.

---

## Implementation Priority

### High Priority (Immediate Impact)
1. Fix any images missing alt text
2. Ensure all images have width/height
3. Review JavaScript bundle sizes
4. Fix any color contrast issues

### Medium Priority
1. Add structured data
2. Optimize font loading
3. Review third-party resource loading
4. Expand security headers

### Low Priority
1. Consider self-hosting fonts
2. Implement more aggressive caching
3. Add prefetch hints for common navigation paths

---

## Testing Recommendations

1. **Local Testing:**
   ```bash
   # Install sharp module dependencies first
   npm install

   # Run production build
   npm run build-production

   # Use Lighthouse CLI or Chrome DevTools
   ```

2. **CI/CD Testing:**
   - Netlify Lighthouse plugin runs automatically on deploy
   - Review deploy previews for Lighthouse reports

3. **Manual Testing:**
   - Use Chrome DevTools Lighthouse tab
   - Test with keyboard navigation
   - Use screen reader testing tools

---

## Files to Review

| File | Purpose |
|------|---------|
| `eleventy.config.js` | Image shortcodes, filters |
| `src/_includes/layouts/base.njk` | Base template, meta tags |
| `src/_includes/index.css` | Core styles, color variables |
| `src/css/async.njk` | Async CSS bundle |
| `netlify.toml` | Lighthouse thresholds, headers |
| `src/_includes/site-card.njk` | Starter project cards |

---

*Last updated: December 2024*
