# Abdikarim Dosbol — Personal Portfolio

**Author:** Dosbol Abdikarim, Information Systems student at Kazakh-British Technical University (KBTU).  
**Live URL supplied for the assignment:** [https://24b032172.infinityfree.me/](https://24b032172.infinityfree.me/) — opened successfully in desktop Chrome on 2026-12-06; mobile and second-browser checks remain pending.  
**Status:** Static portfolio prototype and deployment package; academic content, test evidence, and launch verification remain in progress.

## Overview

A personal portfolio for education, IT work, student leadership, volunteering, and international experience. The site has a home page and five separate content pages. Its interface and content support Kazakh (KZ, document language `kk`), Russian (RU, `ru`), and English (EN, `en`). A small vanilla JavaScript dictionary renders the selected language and saves language and theme preferences in the browser.

## Technology

- HTML5 semantic page shells
- CSS3, custom properties, responsive layouts, system font stacks
- Vanilla JavaScript; no framework, package manager, bundler, server-side code, or runtime dependency
- Browser `localStorage` for language and theme preferences
- Static hosting target: InfinityFree `htdocs`; `.htaccess` requests HTTPS redirect

## Project structure

```text
.
├── index.html
├── about.html
├── experience.html
├── leadership.html
├── international.html
├── contact.html
├── app.js
├── styles.css
├── .htaccess
├── assets/
├── diagrams/                     # editable Mermaid sources
├── infinityfree-upload/          # exact static package for htdocs
├── infinityfree-upload.zip       # clean archive of the deploy package
├── 02_Source.zip                 # source/evidence snapshot; no Git history
├── outputs/
│   ├── 00-assignment-baseline.md
│   ├── 01-design-proposal.md
│   └── 02-code-audit.md
├── SUBMISSION_DRAFT.md
└── docs/
    └── ai-evidence.md
```

`infinityfree-upload/` is the prepared runtime copy. It includes the six HTML pages, `app.js`, `styles.css`, `.htaccess`, and `assets/`; `index.html` is at that folder’s root. `diagrams/` contains editable `sitemap.mmd`, `usecase_or_sequence.mmd`, and `component_architecture.mmd` sources. Planning and evidence files are not runtime dependencies.

`02_Source.zip` is a source/evidence snapshot without Git history; `infinityfree-upload.zip` is only the runtime upload package. A local Git repository is initialized; no commit history or remote repository URL exists yet.

## Local preview

From the project root:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/`. No build step is used. The same static files are also served from `infinityfree-upload/` for package checks.

## InfinityFree deployment

Open the InfinityFree File Manager, enter `htdocs`, then upload the **contents** of `infinityfree-upload/` directly into `htdocs`. Do not nest the folder itself. Keep `index.html` directly at `htdocs/index.html`, with the sibling HTML pages, `app.js`, `styles.css`, `.htaccess`, and `assets/` beside it. No `dist/`, `npm install`, PHP backend, or rewrite-based page routing is required. The language switcher is client-side; every section already has its own `.html` file.

The supplied public URL opened over HTTPS in desktop Chrome on 2026-12-06 after the host JavaScript challenge. The `.htaccess` HTTP-to-HTTPS redirect itself was not tested. Mobile, second-browser, and peer checks remain pending.

## Assets, fonts, and licenses

- User-provided portrait and event photographs: publication permission is recorded in the project content history and `ASSET-CREDITS.md`; photographer/source is unknown for event group photos unless separately listed.
- KBTU building photograph: Matti Blume, Wikimedia Commons, CC BY-SA 4.0; attribution and source/license links are included in the site and `ASSET-CREDITS.md`.
- `favicon.svg`: local project-created monogram.
- Fonts: native system font stacks only; no remote font files or font packages are used.
- Icons: inline SVG in the HTML header; no third-party icon package.

## Current evidence and limitations

`SUBMISSION_DRAFT.md` contains draft text for the four assignment deliverables. The local Git repository is initialized, but there is no commit hash or remote repository URL yet. About now lists five user-supplied completed course titles; supporting course documents are not supplied. The owner confirms there are no personal or academic projects to list yet. The supplied URL was opened in desktop Chrome over HTTPS on 2026-12-06. Mobile visual checks, peer testing, second-browser checks, and host redirect behavior remain unverified.
