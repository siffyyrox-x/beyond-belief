# Beyond Belief

A no-build static editorial site for CST308. Original SVG artwork, no photographs.

## Preview
Open index.html, or run `python -m http.server 8000` in this folder.

## Deploy to Vercel
1. Upload the contents of this folder to a GitHub repository.
2. Import the repository at https://vercel.com/new.
3. Select Other as Framework Preset; leave build and install commands blank; output directory is `.`.
4. Deploy. Vercel provides a free project subdomain subject to availability.

## Edit before submission
- Edit index.html: add the independently written 500-word group introduction, methodology, conclusion, contributors and verified sources.
- Edit articles/*.html: replace all placeholder blocks with each author's own 1500–1700 words and APA references. Adjust article count for actual group size.
- Interviews: put ONLY consented public excerpts in assets/audio/ and add `src` to the appropriate audio element; replace pending labels and transcript notes. Keep full recordings and signed consent forms private. Delete unused interview cards.
- The current website assumes four group members and four proposed interview roles. Adjust for group size.
- Confirm faculty accepts a custom-coded site instead of a Wix/WordPress-style builder. Academic text is deliberately not generated because the assignment penalizes AI-generated writing.
- The Google Fonts stylesheet loads optionally; local serif/sans-serif fallbacks work offline.

No backend, dependencies, API keys or build tools required.
