# SEO Demo Site (Ready to Deploy)

This package contains a single-page static website (`index.html`) built to demonstrate basic SEO best practices:
- Title tag, meta description
- H1/H2 headings, structured content
- `alt` text for images
- JSON-LD Recipe structured data

## Files
- `index.html` — the site
- `README.md` — this file

---

## Quick ways to publish this page (pick one)

### Option A — GitHub Pages (recommended if you have a GitHub account)
1. Create a new repository on GitHub (e.g. `yourusername.github.io` or any repo).
2. If you want the root domain like `yourusername.github.io`, name the repo `yourusername.github.io`.
3. Upload the files (drag-and-drop on GitHub or push with git).
   ```
   git init
   git add index.html
   git commit -m "Initial SEO demo"
   git branch -M main
   git remote add origin https://github.com/yourusername/your-repo.git
   git push -u origin main
   ```
4. In the repo Settings → Pages, choose `main` branch as the publishing source and save.
5. Your site will be live at `https://yourusername.github.io/` or `https://yourusername.github.io/repo-name/` within a few minutes.

**Official docs:** https://docs.github.com/en/pages/quickstart

### Option B — Netlify Drop (fast: drag & drop)
1. Go to https://app.netlify.com/drop
2. Drag the entire `seo-demo-site` folder or the `index.html` file into the drop area.
3. Netlify will publish the site to a generated URL immediately.

**Official docs:** https://app.netlify.com/drop

---

## Free SEO checks you can run (after the page is live)

1. **Google Lighthouse** — Open the live page in Chrome → DevTools (F12) → Lighthouse → Generate report.  
   *Checks Performance, Accessibility, Best Practices and SEO.*  
   Docs: https://developer.chrome.com/docs/devtools/lighthouse

2. **Google Rich Results Test** — Paste your page URL (or paste code) to see which rich results Google can generate from your structured data.  
   Tool: https://search.google.com/test/rich-results

3. **Google Search Console** — Add your site (domain or URL-prefix), verify ownership, and use the URL Inspection tool to request indexing.  
   Docs: https://support.google.com/webmasters/answer/34592

4. **SEO Minion (browser extension)** — On-page analysis for meta tags, headings, broken links, SERP preview, and more.  
   Chrome store: https://chrome.google.com/webstore/detail/seo-minion/giihipjfimkajhlcilipnjeohabimjhi

5. **Neil Patel Free SEO Analyzer** — Paste your live URL to get a quick audit and suggestions.  
   Tool: https://neilpatel.com/seo-analyzer/

---

## Notes
- Google Search Console and Rich Results Test need a publicly accessible URL (not `file://`).
- If you need help deploying, paste the repo URL or the Netlify-generated URL here and I'll walk you through the next steps (indexing, Search Console, Lighthouse audit).
