# Pravin Rajasegar | Portfolio

[Live website](https://pravin-rajasegar.vercel.app/) · [Mobile preview](docs/mobile.png) · [Résumé](resume.pdf)

I'm a B.Tech Information Technology student at Sri Manakula Vinayagar Engineering College in Puducherry. This site brings together my software projects, hackathon experience and education for people interested in my work.

![Desktop homepage showing my introduction, portrait and links to my projects and résumé](docs/desktop.png)

## How the site was built

1. **Organized the content.** I used my résumé as the starting point and checked the project descriptions against the GitHub repositories. The homepage highlights my IIT Madras hackathon finalist result, education and internship interests.
2. **Built a single HTML page.** The navigation links jump to sections using IDs such as `#projects` and `#contact`. Each project links to its source code. The email button uses `mailto:` to open the visitor's email app.
3. **Styled the layout with CSS.** Flexbox places the introduction and portrait side by side. CSS Grid arranges the project cards. The design uses a cream background, orange accents and a locally hosted Space Grotesk font.
4. **Adapted the page for phones.** At 850 pixels and below, the portrait moves above the introduction and the cards stack vertically. At 520 pixels and below, the navigation and spacing become more compact. CSS crops the portrait into a circle on small screens while keeping the original PNG intact.
5. **Prepared the public résumé.** The downloadable PDF omits my phone number and the generic LinkedIn homepage link. My email and GitHub profile remain available.
6. **Published and tested the site.** The static files were deployed directly with the Vercel CLI. The live homepage and portrait were checked against the local files, and the layout was tested in Chromium at 390 and 1440 pixels.

## Featured projects

| Project | What it does |
| --- | --- |
| [RoadFlow-AI](https://github.com/pravin1508/RoadFlow-AI) | An Android app I co-built to detect road damage on the device, score road health and map hazards. |
| [CleanCity](https://github.com/pravin1508/CLEAN-CITY) | A web app for reporting waste, locating reports on a map and tracking cleanups. |

## Run locally

From the project directory, start a static server with Python 3.

```sh
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000/). The portfolio uses HTML and CSS only. It requires no package installation, database or build step.

## Update the site

| File | Purpose |
| --- | --- |
| `index.html` | Page content, links, metadata and CSS in the embedded style block |
| `pravin.png` | Original 276 × 354 portrait |
| `resume.pdf` | Public résumé linked from the introduction |
| `space-grotesk-latin-wght-normal.woff2` | Local variable font |
| `LICENSE` | SIL Open Font License for Space Grotesk |
| `docs/` | Desktop and mobile screenshots for this README |

After editing, check the page at desktop and phone widths. Test the project links, résumé and email button. Review replacement files for private contact details before publishing.

## Deploy on Vercel

With Node.js and npm installed, run the following from the project directory.

```sh
npx vercel login
npx vercel link
npx vercel --prod
```

For the existing site, select the Vercel project `pravin-rajasegar` during linking. For a separate copy, create a new project and serve the repository root as a static site. The original deployment used the CLI. Automatic deployment on GitHub pushes requires connecting the repository in Vercel's Git settings.
