# OYA Holding

Static, responsive landing page for the OYA creative-tech umbrella. No dependencies, third-party scripts, or build step.

## Preview

Run `python3 -m http.server 8000` from repository root and visit `http://localhost:8000/`.

## Launch checklist

- Review editorial copy, current venture links, and OYA Education's "in development" status.
- Confirm open-graph artwork/brand assets before adding an OG image. The site currently uses an original text wordmark and conceptual SVG illustrations; it does not pretend to show product screenshots.
- Domain setup is deliberately deferred: review the deployment, then configure the existing `oyaholding.com` domain and verify HTTPS and canonical URL. No CNAME file is introduced in this change.
- Verify that the existing PerfectTap project-page and support URLs continue to resolve. Both links intentionally point to the original GitHub Pages host to remain usable after connecting the corporate domain.
- After DNS is live, verify Google Search Console and submit the sitemap. The homepage publishes an Organization entity with a stable shared founder reference to `https://ohavasus.com/#person`. It does not guarantee a Knowledge Panel.

## Existing game infrastructure

Do not remove or rewrite `app-ads.txt`. It remains unchanged, at the root of the existing repository. Existing PerfectTap support links remain on the new homepage.
