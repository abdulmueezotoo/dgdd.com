# mueez.dev — dgdd.com

Portfolio website of **Abdul Mueez Otoo** — Web & Mobile Developer in training.
Built with plain **HTML, CSS & JavaScript**. No frameworks, no build step, no node_modules. Just vibes.

## Structure

```
.
├── index.html              # Portfolio homepage (hero, about, skills, projects, contact)
├── css/style.css           # All styling — dark, modern, responsive
├── js/main.js              # Typed hero, mobile nav, scroll-spy, reveal animations
├── projects/
│   ├── calculator.html     # Working calculator (vanilla JS, keyboard support)
│   ├── todo.html           # To-do app (add/complete/delete/filter + localStorage)
│   └── html-basics.html    # Cleaned-up version of the original tutorial page
├── assets/img/             # Optimized images used by the site
└── archive/                # The original dgdd.com files, preserved for history
    ├── DOCUMENTS/          # All original HTML experiments + styles.css
    ├── IMAGES/             # Original images, gifs, videos
    └── SHOTS/              # Original screenshots
```

## Run it locally

Any static file server works:

```bash
python3 -m http.server 8000
# or
npx serve .
```

Then open <http://localhost:8000>.

## Deploy to GitHub Pages

1. Push this branch and merge the PR into `master`.
2. In the repo: **Settings → Pages** → Source: **Deploy from a branch** → Branch: `master`, folder `/ (root)`.
3. Your site is live at `https://abdulmueezotoo.github.io/dgdd.com/` (or a custom domain).

## Notes

- The **email button** currently uses the GitHub noreply address
  (`abdulmueezotoo@users.noreply.github.com`). Swap it for a real email in `index.html`
  (search for `mailto:`) when you're ready.
- Placeholder project cards ("Flutter Mobile App", "Next Big Thing") are ready to be
  replaced with real projects in `index.html` — just copy the card markup and swap the text/links.
- Original code lives in `archive/` untouched except for fixing Windows-specific
  `C:\Users\...` image paths to relative paths so the archive renders anywhere.

## History

Started as a W3Schools-era HTML playground (`hello world`, a calculator with no brain,
a "video not available" page with an adult-content popup). Revamped in 2026 into this
portfolio. Growth over time. 🚀
