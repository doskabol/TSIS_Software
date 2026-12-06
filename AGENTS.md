# Repository instructions

## Scope

Maintain a static personal portfolio for Dosbol Abdikarim for Software Engineering TSIS #01. Deployable runtime files must work from InfinityFree’s `htdocs` over HTTPS. Use no paid hosting/domain services. Do not claim the user-provided live URL has been verified unless a hosted check is recorded.

## Architecture and conventions

- Keep the project dependency-free: semantic HTML5 pages, shared `styles.css`, small vanilla `app.js`, and local `assets/`. Do not add a bundler/framework or package manager unless the assignment and architecture record justify it.
- Keep `index.html` plus `about.html`, `experience.html`, `leadership.html`, `international.html`, and `contact.html` as separate static pages. Navigation must use relative `./*.html` paths and work without server-side routing.
- Keep CSS maintainable with custom properties and reusable classes. Use native system font stacks; no remote font imports or font packages.
- Keep translations in the `content` dictionary in `app.js`; keep its `en`, `ru`, and `kk` keys in parity. User-facing labels are KZ/RU/EN. Declare UTF-8, update `<html lang>`, title, description, accessible names, image alt text, and active navigation when a language changes.
- Persist only the selected language and theme in `localStorage`; normalize stored language to `en`, `ru`, or `kk`. Do not store personal form data.
- Use relative paths for local styles, scripts, favicon, and images. Preserve attribution and license terms for third-party assets. Do not edit user event photos unless separately authorized.
- Do not add code comments unless requested.

## Privacy and content integrity

- Never publish student IDs, IIN, grades/GPA, home address, personal phone numbers, private documents, credentials, API keys, or internal employer information.
- Do not invent projects, completed subjects, achievements, dates, statistics, skills, skill levels, or consent. If source evidence is missing, omit the claim or label it as pending in internal documentation.
- Do not add a contact form or imply server-side submission exists. The current contact page links to professional profiles only.
- Identify the source/owner and rights for each image, icon, and font. Keep personal information and credentials out of the public deploy folder.

## Accessibility, security, and hosting

- Use semantic landmarks, meaningful image alt text, keyboard-usable controls, visible `:focus-visible`, adequate text contrast, and `prefers-reduced-motion` support.
- Escape or avoid untrusted HTML input. Current generated markup may use only fixed translation strings and fixed local asset paths; no user input is rendered.
- Add `rel="noopener noreferrer"` to external links opened in a new tab.
- Keep `.htaccess` HTTPS redirect rules simple and test on the actual host before release.
- Keep documentation/evidence outside `infinityfree-upload/`. That folder is the deployment artifact and must contain only runtime HTML/CSS/JS, `.htaccess`, and approved assets.

## Commands

- Local preview: `python3 -m http.server 8000`
- Open `http://localhost:8000/`
- Syntax check: `node --check app.js`
- No package install or build command is required.

## Definition of Done

- All six pages load directly from static paths, with `index.html` at the document root and no missing local assets.
- KZ/RU/EN dictionaries are complete and consistent; language, page metadata, accessibility labels, and preference persistence work across navigation.
- No broken links, fabricated content, exposed private identifiers/secrets, untranslated interface strings, or unjustified dependencies remain.
- Mobile and desktop layouts, keyboard operation, reduced motion, and at least two browser environments have been checked and recorded.
- Assignment requirements are mapped to test cases; required manual peer testing, defect notes, source backup, deployment evidence, and public HTTPS smoke checks are complete before launch is marked done.
- README, asset register, editable diagrams, audit report, and AI evidence reflect the current code. Never report a test, commit, peer review, or deployment that was not actually verified.
