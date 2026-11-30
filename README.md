# Dazaet Galicia-Badillo - Personal Research Website

Live static website built for [dazaetgb.github.io](https://dazaetgb.github.io/) (*Crystals in Motion*).

## Updating Content

- **Profile, publications, awards, mentorship, or future Research Group mode:** edit `data/site-data.js`.
- **Add a new reading note / blog post from your computer:**
  1. Add a Markdown file inside `posts/` (see `posts/2026-11-24-google-antigravity-science.md`). Posts are sorted newest-first by `added` (falling back to `date`), so newly added posts appear at the top.
  2. Run `python build_posts.py`.
  3. Commit and push to `main` (`git add -A && git commit -m "Update site" && git push`).
