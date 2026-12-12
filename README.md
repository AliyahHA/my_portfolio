# Portfolio website (Mission 2, deliverable 3)

Plain HTML + CSS + a few lines of JS. No build step.

## Files
- `index.html`: home page (hero, selected work, technology watch, about, contact)
- `projects/*.html`: one page per project
- `projects/_template.html`: blank project page to copy
- `style.css`: the design (light / dark, with a toggle in the top bar)
- `script.js`: theme toggle, language switch and the mobile menu
- `fr/`: the French version (`fr/index.html`, `fr/projects/*.html`). The EN/FR button next to the theme toggle links each page to its translation.

## Every project page has the 5 parts the brief asks for
1. Context / business need
2. Data (source, quality, limitations)
3. Approach (choices, tools, steps)
4. Results + impact / recommendations
5. Limitations + next steps

## Add a project
1. Copy `projects/_template.html` → `projects/my-project.html` and fill it in.
2. In `index.html`, in the `#work` list, turn the matching `<div class="project">` into
   `<a class="project" href="projects/my-project.html">` (see projects 01–02) and add the `→` arrow.
3. Update the "Next project" / "Previous project" links at the bottom of the neighbouring pages.
4. Add the French version in `fr/projects/` (same file name) and in `fr/index.html`, and point each page's language button at the other.

## Placeholders
Anything with a **yellow background and dashed underline** is a placeholder.
Replace the text, then remove `todo` from its `class`. Before submitting:

```bash
grep -rn todo portfolio --include=*.html
```

should print nothing.

## Preview
```bash
python3 -m http.server 8000 --directory portfolio
```
then open http://localhost:8000.

## Notes
- Fonts (Besley, Piazzolla, Martian Mono) load from Google Fonts; without internet the site falls back to system serif fonts.
- The data-model image on the drinking-water page loads from the GitHub repository.
- Deliverable name: `Name_First_Name_3_portfolio_mmyyyy`.
# portfolio
