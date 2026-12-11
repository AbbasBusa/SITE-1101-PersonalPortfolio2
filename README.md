# Field Notes Portfolio

A static, multi-page personal portfolio built with HTML and CSS. The current pages do not reference JavaScript files. The site presents Busa Abbas's background, interests, and engineering projects in a dark visual system with bright teal typography and a subtle engineering-inspired grid.

## Pages

- `index.html` — Home introduction and portrait
- `about.html` — Background, qualifications, interests, and activities
- `projects.html` — Three linked project previews
- `projects/project-1.html` — Logic gates project detail page
- `projects/hour-of-code.html` — Hour of AI community event detail page
- `projects/robotics.html` — Line-following robotics project detail page

The project pages share navigation and styling while presenting project-specific content: logic-gate objectives and process, the Hour of AI event, and robotics design, testing, and programming.

## Image organization

- `assets/images/profile/busa-abbas.jpeg` — Home portrait
- `assets/images/projects/project-1/` — `P1_4.jpeg` cover and project preview; `P1_1.jpeg` circuit detail; `P1_5.jpeg` portrait process image
- `assets/images/projects/hour-of-code/` — `P2_1.jpeg` cover and project preview; `P2_4.jpeg` activity photograph
- `assets/images/projects/robotics/` — `P3_5.jpeg` cover and project preview; `P3_2.jpeg` build photograph; `P3_4.jpeg` testing photograph; `P3_3.jpeg` programming photograph

## Preview locally

Open `index.html` in a browser, or serve the repository root with a local static server. For example, with Python installed:

```text
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish with GitHub Pages

GitHub Pages deployment source is `Deploy from a branch`, using the `main` branch and `/` (root) folder. The published site is available at [https://abbasbusa.github.io/SITE-1101-PersonalPortfolio2/](https://abbasbusa.github.io/SITE-1101-PersonalPortfolio2/). Page and asset links are relative so they work from the repository root and its project subpages.
