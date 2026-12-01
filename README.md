# Muazul Islam — Portfolio

A single static page with no build step: `index.html` plus `assets/` (photo and resume PDF).

## Preview locally

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.

## Deploy to GitHub Pages (https://muaz-32.github.io)

You already have a `muaz-32/muaz-32.github.io` repo, which GitHub serves at the root domain.
**This replaces the `index.html` that's in it now.**

```bash
git clone https://github.com/muaz-32/muaz-32.github.io.git /tmp/site
cp -r index.html assets /tmp/site/
cd /tmp/site && git add -A && git commit -m "New portfolio" && git push
```

The site goes live at https://muaz-32.github.io within about a minute.
To check, look at **Settings → Pages** in that repo: Source should be "Deploy from a branch", `main`, `/ (root)`.

## Updating

- **Resume:** replace `assets/Muazul-Islam-Resume.pdf` (keep the same filename).
- **Photo:** replace `assets/photo.webp` and `assets/photo.jpg` (square, about 480 px).
- **Content:** all text is in `index.html`, one section per `<section>`.
