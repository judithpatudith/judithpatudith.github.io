# Site to-do list

Open ideas and fixes from the December 2026 SEO / accessibility / performance pass.
Hugo only publishes `content/`, so this file is not on the website.

## Typos

- [ ] CV: "masters student" → "master's student" (PDF and `content/cv.md`)
- [ ] CV: "Oversaw tutorials and documentation HashiCorp's products" → add "for" (PDF and `content/cv.md`)
- [ ] CV: "Lead emergency drills" → "Led emergency drills" (PDF and `content/cv.md`)
- [ ] CV: "The Journal of molecular diagnostics" → "The Journal of Molecular Diagnostics" (PDF and `content/cv.md`)
- [ ] Post "GitHub: 10 Tips for Good Pull Requests": heading "PR's should be self-explanatory" → "PRs should be self-explanatory"

## Content

- [ ] Write the first counseling post (the homepage and descriptions now promise counseling reflections)
- [ ] Add a short safety note to counseling posts, e.g. "This blog is educational, not therapy. If you're in crisis, call or text 988 in the US."
- [ ] Decide about the "Digital communication for the analog generation" draft; if publishing, add a `summary` so its post card doesn't show raw "# Who is…" text
- [ ] Write an About page that tells the career path as a story

## Getting ready for the professional site

- [ ] Plan contact and boundaries: how people reach you, a note that the site doesn't take clinical inquiries yet, and your program's / licensing board's rules on online presence
- [ ] Move to a custom domain (e.g. judithmalnick.com) before there's much to move; GitHub Pages supports it for free
- [ ] Consider a real photo instead of the "hi" avatar (it's also the social preview image)
- [ ] Revisit the AI license limits in `assets/rsl/license.rsl`: use is limited to the US and EU, and to non-commercial users

## CV page

The page currently shows the PDF embed; the CV text lives in `content/cv.md` and feeds `/cv/index.md` and `llms.txt` for agents. If you'd like an on-page HTML CV again (`layouts/_default/cv.html` + `assets/css/site.css`):

- [ ] Hide the theme's `#` heading anchors on the CV page
- [ ] Centered header: name, degrees on one line, download link as a pill button
- [ ] Each role: title (accent color) and company on one line, dates right-aligned, location small and muted
- [ ] Small uppercase section labels with a thin divider, like the PDF
- [ ] Put the CV on the same translucent card as posts, with a reading width
- [ ] Optional: fold older roles (2005–2014) and publications into "Show more" sections

## Performance / technical

- [ ] Draw the 🔍 and 🌙 header buttons with Font Awesome icons instead of Noto Emoji (saves ~420 KB of emoji font per page; buttons look slightly different)
- [ ] The theme's 404 page still loads Font Awesome 6 from cdnjs (`themes/loficode/layouts/404.html`)
- [ ] Hugo: local and CI are on 0.170.1, latest is 0.172.3. When upgrading, bump `hugo-version` in `.github/workflows/` too, or `brew pin hugo` to keep them in step
- [ ] Sass `@import` warnings (~100, 179 lines in 63 theme files): only matters when moving to Dart Sass 3; migrate to `@use` then. The workflow pins Sass 1.108.1
- [ ] Optional: show a "Last edited" date on posts again (hidden by the empty override `layouts/partials/post/gitInfo.html`)
