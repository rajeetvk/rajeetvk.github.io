# rajeetvk.github.io

Personal portfolio of Arjeet Singh, live at **https://rajeetvk.github.io**.

A static site with no build step: plain HTML, CSS and JavaScript, served by GitHub Pages from the root of `main`.

```
.
├── index.html                    # the whole page
├── 404.html                      # GitHub Pages not-found page
├── cv.pdf                        # kept so older links to /cv.pdf still work
└── assets/
    ├── Arjeet_Singh_Resume.pdf   # current resume, linked from the page
    ├── css/style.css             # design tokens, layout, components (light + dark)
    └── js/main.js                # theme toggle, mobile nav, scroll-spy, reveal, copy email
```

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Updating

- **Resume:** replace `assets/Arjeet_Singh_Resume.pdf` (and `cv.pdf`), then bump the `?v=` query string in `index.html` so browsers fetch the new file.
- **Content:** every section is a plain block in `index.html`, in page order: hero, highlights, experience, projects, skills, education, contact.
