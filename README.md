# Personal website: Francis Osei Tutu Afrifa

A single-file static site. No build step, no API keys, no dependencies beyond Google Fonts.

## Deploy to GitHub Pages (about 5 minutes)

1. On GitHub, create a new public repository named exactly `OT-Afrifa.github.io` (username + `.github.io` makes it your root site).
2. Clone it, drop `index.html` in the root, and push:

```bash
git clone https://github.com/OT-Afrifa/OT-Afrifa.github.io.git
cd OT-Afrifa.github.io
cp /path/to/index.html .
git add index.html
git commit -m "Launch personal site"
git push
```

3. Go to the repo Settings > Pages. Source should already read "Deploy from a branch" with `main` and `/ (root)`. If not, set it.
4. The site goes live at https://ot-afrifa.github.io within a couple of minutes.

## CV link

The hero has a `CV (PDF)` button pointing at `cv.pdf`. Export your CV to PDF, name it `cv.pdf`, and put it in the repo root next to `index.html`. Until then the link 404s, so either add the file or delete that button.

## Editing

Everything lives in `index.html`. Sections to keep current:

- The "Now" block: update each semester. A stale Now section is worse than none.
- Publications: add new papers at the top of the list with the year tag.
- The hero meta line: after the defense, change "PhD candidate" to "PhD" and update the affiliation when you move.

## Optional next steps

- Custom domain (e.g., francisafrifa.com, ~$12/year): add a CNAME file with the domain and point DNS at GitHub Pages.
- Google Analytics or Plausible if you want traffic numbers for job-market season.
- A /research page with figures from the MWR papers (check AMS reuse policy; authors can typically reuse their own figures with attribution).
