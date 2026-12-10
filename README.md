# Field Notes Portfolio

A static, multi-page personal portfolio built with HTML and CSS. No JavaScript is currently required. The shared visual system uses a dark canvas, prominent teal typography, and a subtle engineering-inspired grid.

## Pages

- `index.html` — Home introduction and portrait
- `about.html` — Background, qualifications, interests, and activities
- `projects.html` — Three linked project previews
- `projects/project-1.html` — Project 1 detail page
- `projects/hour-of-code.html` — Hour of Code detail page
- `projects/robotics.html` — Robotics detail page

The project pages share navigation and styling but use flexible, project-specific content structures. Replace clearly labeled content and image placeholders with the actual material.

## Image organization

- `assets/images/profile/` — Home portrait
- `assets/images/projects/project-1/` — Project 1 images
- `assets/images/projects/hour-of-code/` — Hour of Code images
- `assets/images/projects/robotics/` — Robotics images

Image placeholders preserve the planned portrait, cover, and gallery proportions. Replace the SVG placeholder assets while keeping the corresponding image frames and aspect ratios.

## Preview locally

Open `index.html` in a browser, or serve the repository root with a local static server. For example, with Python installed:

```text
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish with GitHub Pages

Enable GitHub Pages for the branch and root folder containing these files. Page and asset links are relative so they work from both the repository root and its project subpages.
