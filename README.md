# Mary Ajemyan: Portfolio

Personal portfolio site, hosted free on GitHub Pages. Plain HTML/CSS/JS, so there's nothing to build or install.

## Files

| File | What it is |
|---|---|
| `index.html` | Main page: hero, about, experience, projects, education, skills, contact |
| `projects/project-template.html` | Case-study page for one project. Copy it once per project. |
| `styles.css` | All styling. Colors are at the top in `:root`. |
| `script.js` | Mobile menu and fade-in animations (no edits needed) |
| `assets/` | Resume PDF, favicon, and `images/` for photos and renders |

## Filling in content

1. **Search for `EDIT`** in `index.html`. Every spot that needs your info has an `EDIT` comment.
2. **Resume:** upload your PDF as `assets/Mary_Ajemyan_Resume.pdf` (or change the links to match your file name).
3. **Images:** upload to `assets/images/`. Then replace each placeholder, for example
   ```html
   <div class="project-media placeholder">...</div>
   ```
   with
   ```html
   <img class="project-media" src="assets/images/my-render.jpg" alt="CubeSat bracket, exploded view">
   ```
   Keep images under ~500 KB each (export JPGs at around 1600 px wide) so the site loads fast.
4. **Projects:** copy `projects/project-template.html` to something like `projects/cubesat-bracket.html`, fill it in, and point the card's `href` on `index.html` at it.
5. **Add or remove** jobs and projects by copying or deleting the blocks marked `COPY THIS ... BLOCK`.

## Editing on GitHub (no software needed)

Open a file on github.com → click the pencil icon → edit → **Commit changes**. The live site updates in about a minute.

## Changing the look

Edit the variables at the top of `styles.css`. For example, change `--accent` to swap the orange for another color.

## ⚠️ Before posting internship work

Check with your former supervisor or the company's public release / export control office before publishing images or technical details from internships (JPL, CRANE, Heart). Content may be proprietary or export-controlled (ITAR/EAR).
