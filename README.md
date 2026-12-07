# marianajbr.github.io

Mariana Jaber's personal academic site. Pure HTML/CSS/JS, no build step,
no framework.

Live at: **https://marianajbr.github.io**
Repo: **github.com/MarianaJBr/marianajbr.github.io**

## Structure

```
index.html                     ← homepage: bio, research overview, projects, contact
students/
  index.html                   ← thesis & internship projects (open, in progress, defended)
cv/
  CV.pdf                       ← hosted CV, compiled on Overleaf
pairs/
  index.html                   ← PAIRS project page (team, objectives, method, publications)
  visuals/
    *_cosmic_web_weighted_data.html  ← 3D Plotly cosmic-web visualizations (spine, nexus,
                                       blended), linked from pairs/index.html
```

The homepage is the front door — About, Research (a short overview, no
detailed bibliography), Projects, and Contact. Each project gets its own
folder; PAIRS is the first. As more projects start, add a new folder
(e.g. `next-project/index.html`) and a card for it in the homepage's
Projects section.

## Updating the live site

1. Go to `github.com/MarianaJBr/marianajbr.github.io` and open the file you
   want to change.
2. Click the **pencil icon** (top-right of the file view) to edit in the
   browser, or use **Add file → Upload files** to replace a file wholesale —
   GitHub will offer to overwrite when the filename and path match.
3. Commit the change.
4. Wait ~30–60 seconds, then refresh.

No "enable Pages" step is needed — that's already configured
(**Settings → Pages → Deploy from a branch → main → / (root)**).

## Editing

**Homepage (`index.html`)** sections and their anchors: `#about`,
`#research`, `#projects`, `#contact`. The Research section here is
intentionally a short overview with no publication list — the full
bibliography lives on the PAIRS page (linked from there).

**PAIRS page (`pairs/index.html`)** sections and anchors: `#about`, `#team`,
`#objectives`, `#method`, `#research` (full publication list), `#funding`.
Its nav and footer link back to the homepage's `#about` and `#contact`
sections rather than out to the old Wix site.

**Students page (`students/index.html`)** is linked from the homepage nav
("For students") and from a card in the Projects section. Each project is a
card with a status, and the filter buttons at the top (All / Open /
Defended / In progress) show or hide cards by that status. To change a
project's status, update three things on its card:

| Status      | `pcard-wrap` attribute    | `pcard` class    | badge                                                 |
|-------------|---------------------------|------------------|-------------------------------------------------------|
| Open        | `data-status="open"`      | `open-card`      | `<span class="status-badge badge-open">Open</span>`   |
| In progress | `data-status="progress"`  | `progress-card`  | `<span class="status-badge badge-progress">In progress</span>` |
| Defended    | `data-status="defended"`  | `defended-card`  | `<span class="status-badge badge-defended">Defended</span>` |

Cards are grouped in the order defended → in progress → open.

## Visuals

The PAIRS page's cosmic-web objective links to three self-contained Plotly
exports in `pairs/visuals/`, each bundling its own data (no extra files
needed): `spine_cosmic_web_weighted_data.html`,
`nexus_cosmic_web_weighted_data.html` and
`blended_cosmic_web_weighted_data.html` (~5–16 MB each). The folder also
holds two versions without the CF3 data (`spine_cosmic_web_weighted.html`,
`nexus_cosmic_web_weighted.html`) that are not linked from any page, and
`spine_cosmic_web.html`, which is now an empty placeholder.

Note: raw Plotly HTML exports often need a small CSS fix to actually
display — the exported wrapper `<div>` has no explicit height, and the plot
div is set to `height:100%`, which resolves to zero unless `html`/`body`/the
wrapper are given an explicit height first. All three linked files already
have that fix applied. If you export a fresh Plotly HTML file later, add this to its
`<head>` before uploading it:

```html
<style>
  html, body { height: 100%; margin: 0; background: #0a0a0a; }
  body > div { height: 100vh; width: 100%; }
</style>
```

## CV

`cv/CV.pdf` is the hosted CV, linked from the homepage hero ("Download CV"),
the homepage nav, the PAIRS page footer, and the students page nav. It's generated from LaTeX on
Overleaf — to update it: download the freshly compiled PDF from Overleaf,
then in this repo replace `cv/CV.pdf` with the new file (same name and path,
so GitHub offers to overwrite it). No link changes needed afterward.
