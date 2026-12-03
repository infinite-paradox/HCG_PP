<div align="center">

# HCGG_PP — HTML5, CSS3, Git and GitHub Project Practice

**Twenty-five self-contained static websites, built by hand to practise real front-end craft.**

A single practice repository for modern static web development: 25 independent marketing, editorial and product websites written in plain HTML5 and CSS3, plus five Tailwind CSS builds. No frameworks, no JavaScript, no package manager and no build step.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Play_CDN-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
![JavaScript](https://img.shields.io/badge/JavaScript-0_files-lightgrey?style=flat-square&logo=javascript&logoColor=black)
![Build step](https://img.shields.io/badge/build_step-none-4B5563?style=flat-square)

</div>

---

## 📖 Overview

This repository is a structured practice ground for hand-written front-end development. Each numbered folder under the root is a complete, independently openable website with its own HTML, styling, copy and imagery. Every site is built as a realistic brief — a portfolio, a restaurant, a creative agency, a newsroom, a fintech platform, a cultural institute — so the practice covers real content models rather than isolated demo snippets.

The collection exists to build fluency in the fundamentals that frameworks usually hide: semantic document structure, a deliberate CSS architecture, responsive behaviour, accessibility, metadata and performance-conscious asset delivery. The work moves from a single-page specimen sheet written in one stylesheet to multi-page platforms with layered global/component/page CSS and up to twenty-one secondary pages, and then to five Tailwind CSS builds where the same design quality is achieved with utilities instead of hand-authored rules.

Everything here is static. The sites are complete front-end implementations with no backend, no authentication, no database and no runtime application logic — the interactivity that exists is built from native HTML and CSS (`:target`, `:has()`, `:user-invalid`, `<details>`, form validation) rather than scripts.

---

## 📊 Scope at a Glance

| Area | Verified detail |
| --- | --- |
| Static websites | **25**, numbered `website-01` → `website-25` |
| HTML documents | **240** (25 entry pages plus 215 secondary pages) |
| Secondary pages | **215** inside project-level `pages/` folders |
| Stylesheets | **125** CSS files across the collection |
| JavaScript / TypeScript | **0 files** |
| Hand-authored CSS sites | **20** (`website-01` → `website-20`) |
| Tailwind CSS sites | **5** (`website-21` → `website-25`), via the Tailwind Play CDN |
| Shared asset library | `src/` — **~1.8 GB** of fonts, photography, illustration, audio, video and GIFs |
| Image libraries | **20** themed folders under `src/img/` |
| Font families | **14** locally hosted families under `src/fonts/`, each with its SIL OFL licence |
| Package manager / build tooling | **None** — no `package.json`, no bundler, no task runner |
| Automated tests / CI config | **None present** |

Difficulty is represented honestly in the project documentation, progressing from beginner single-page builds through intermediate multi-page sites to advanced Tailwind implementations. Scope grows in step: one page and one stylesheet at the start, up to twenty-one pages and nine stylesheets later.

---

## 🛠️ Technology Stack

| Layer | Technology | How it is used here |
| --- | --- | --- |
| Structure | **HTML5** | Semantic landmarks, single `h1` per page, `figure`/`figcaption`, `dl` fact lists, captioned data tables, native `<details>`, real forms with `fieldset`, `legend` and native validation, skip links and in-page anchor navigation |
| Styling | **CSS3** | Custom properties as design tokens, Flexbox and Grid layout systems, `clamp()` fluid type and spacing, logical properties, `aspect-ratio`, `object-fit`, pseudo-elements used as design objects, `:has()`, `:target`, `:focus-within`, `:user-invalid`, `@font-face`, keyframes and print styles |
| Utilities | **Tailwind CSS** | Five sites load the official Play CDN; arbitrary values are bound to CSS custom properties so no configuration script is required |
| Typography | **Local webfonts + Google Fonts** | Fourteen families hosted under `src/fonts/` with system fallbacks; some sites additionally load a display face from Google Fonts |
| Media | **Shared `src/` library** | Responsive photography sets (JPG/WebP/PNG), illustrations, favicons, audio, video and GIFs referenced in place through relative paths |
| Local review | **Static HTTP server** | `python -m http.server` is the documented way to serve the repository root when local fonts are blocked over `file://` |
| Version control | **Git / GitHub** | The collection is laid out as a single repository of standalone projects; the inspected working copy contains no `.git` directory, so no commit history or branching model is documented here |

Deliberately absent, and documented as such in the individual projects: frameworks, JavaScript application code, bundlers, preprocessors, CMSs, databases and deployment pipelines.

---

## 📂 Repository Structure

```text
HCG_Projects_AI/
├── src/                                  Shared asset library (referenced, never copied)
│   ├── fonts/                            14 local font families, each with OFL.txt
│   ├── img/                              20 themed photography libraries
│   ├── Illustrations/                    Illustration plates
│   ├── favicon/                          Shared favicons
│   ├── audio/  video/  gif/              Motion and sound assets
│   └── ...
│
├── website-01-personal-portfolio/        Single page · 1 stylesheet
├── website-02-restaurant-cafe/           Single page · 1 stylesheet
│
├── website-03-creative-agency/           ┐
│   …                                     ├ Hand-authored CSS
├── website-20-enterprise-digital-…/      ┘ 3–21 secondary pages, layered stylesheets
│
├── website-21-tailwind-personal-brand/   Tailwind Play CDN · single page
│   …                                     Tailwind builds
└── website-25-tailwind-creative-…/       0–11 secondary pages
```

Every project folder follows the same anatomy: an `index.html` entry point, a `README.md` describing its brief and static limitations, and a `LEARNING-GUIDE.md` that walks its files in study order. Larger projects add `pages/` for secondary documents, a `css/` directory split by responsibility (`variables`, `base`, `layout`, `components`, `pages`), and a `share/` folder for social artwork. Photography and fonts are referenced from `src/` through relative paths such as `../src/` and `../../src/`.

The root intentionally holds no shared stylesheet, no global script and no central build configuration: each website stands alone, and `src/` is a read-only practice library rather than a site of its own.

---

## 🧠 Skills Practiced

- **Semantic markup** — landmarks, heading hierarchy, figures, definition lists, captioned and scoped tables, machine-readable `time`, and `address` blocks.
- **CSS architecture** — design tokens, layered stylesheets, component and page sections, naming conventions and stylesheet ordering without `!important`.
- **Layout systems** — Flexbox for components and rails, Grid for page systems, and fluid `clamp()`-based typography and spacing.
- **Responsive development** — mobile-first composition with deliberate breakpoint changes, from 480 px bands up to 4K shells, including layouts that reflow rather than hide content.
- **Accessibility** — skip links, visible focus rings, 44 px minimum targets, labelled form controls, reduced-motion support, meaningful `alt` text and state that never relies on colour alone.
- **CSS-only interaction** — `:target` confirmation panels, `:has()`-driven previews, native disclosures, form validity styling and hover/focus states with keyboard parity.
- **Metadata and SEO** — per-page titles and descriptions, canonical placeholders, Open Graph and Twitter/X cards, theme colours and favicons.
- **Performance awareness** — WebP derivatives, `srcset`/`sizes`, intrinsic dimensions, lazy loading below the fold, and local font preloading.
- **Documentation** — writing a brief, a design rationale and a file-by-file learning sequence for each build.

---

## ⚙️ Development Standards and Practices

These are the practices actually visible in the source:

- **One visual idea per site.** Each project declares a single design concept in its README and carries it through the markup, token palette and component states.
- **Tokens before components.** Colour, type, spacing and motion values are defined once as custom properties and consumed everywhere else.
- **Stylesheets split by responsibility.** The larger projects separate variables, reset/base, layout primitives, components and page-specific rules, in that cascade order.
- **Progressive enhancement.** Pages remain complete and readable with fonts blocked, with CSS partially unavailable and with motion reduced; nothing essential depends on script.
- **Honest static limitations.** Every project README states plainly what is fictional, what is a static demonstration, and which behaviour is intentionally absent.
- **Documentation alongside code.** Each build ships a README and a LEARNING-GUIDE so the reasoning is reviewable, not just the result.

Not present, and therefore not claimed: automated tests, linters, CI workflows, a shared design-system package, or a formal code review process.

---

## 🚀 Getting Started

No installation is required. There are no dependencies to install and no build or compile step.

**Open a single site directly:**

1. Browse to any `website-NN-…` folder.
2. Open its `index.html` in a modern browser.

Most projects work straight from the filesystem. Projects that load local webfonts or share assets through `../src/` are most reliable when the repository root is served over HTTP, which is the approach their own documentation recommends:

```bash
# from the repository root
python -m http.server 8000 --bind 127.0.0.1
```

Then visit, for example:

```text
http://127.0.0.1:8000/website-03-creative-agency/
```

The five Tailwind projects (`website-21` → `website-25`) load the Tailwind Play CDN and need an internet connection; without it the HTML and local CSS still load, but the utility layer is not generated. Modern browser support is assumed for CSS custom properties, `clamp()`, `aspect-ratio`, `:focus-visible`, `:user-invalid` and native `<details>`.

Start with `website-01-personal-portfolio` to see the smallest build, then follow the numbering to watch the scope grow.

---

## 📌 Project Status

An ongoing front-end practice collection, not a product. Every site is a complete static implementation of its brief, but none is deployed, none is production-hardened, and none claims real users, traffic or business functionality. The people, studios, clients, projects and metrics described inside the sites are fictional practice content, and example domains such as `*.example` are placeholders that will not resolve.

The repository is best read as a body of deliberate practice: a record of how the craft improved from one page and one stylesheet to multi-page, Tailwind-driven systems.

## 🔮 Future Development

The layout is designed to keep growing one sibling folder at a time, and the Tailwind track is the newest direction. No roadmap, release schedule or versioning scheme is published, so any further additions should be read as intended practice rather than committed plans.

## 📄 License

No repository licence file is present, so the collection is not licensed under a stated open-source licence. The locally hosted typefaces under `src/fonts/` remain subject to their own SIL Open Font License, included in each family folder as `OFL.txt`. Rights for the site source and media are otherwise unspecified.

---

<div align="center">

Built by hand with HTML5, CSS3 and Tailwind CSS — one website at a time.

</div>
