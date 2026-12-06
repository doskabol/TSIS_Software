# TSIS #01 — submission draft set

**Author:** Dosbol Abdikarim  
**Project:** Personal portfolio website  
**Course:** Software Engineering  
**Draft status:** Prepared from the current source, project records, and a desktop Chrome check of the supplied public site on 2026-12-06. Complete all items marked **PENDING / NOT VERIFIED** before exporting or submitting.

---

## 04_Demo.txt — plain-text draft

```text
Software Engineering — TSIS #01
Personal Portfolio Website
Author: Dosbol Abdikarim

Public URL supplied by the project owner: https://24b032172.infinityfree.me/
Hosted HTTPS desktop smoke check: PASSED for the supplied URL in Chrome on 2026-12-06; mobile/second-browser checks pending
Final Git commit: PENDING — local repository initialized; the owner will create the first commit
Login credentials: None required; the current site has no login feature.

Known limitations:
- The site is static HTML, CSS, and vanilla JavaScript. It has no server-side application or database.
- The Contact page contains LinkedIn and GitHub links only. There is no contact form or email backend.
- Language and theme choices are stored in browser localStorage; they are not synchronized across devices or browsers.
- Five completed course titles were supplied and are listed in About. Supporting documents/certificates were not supplied. The owner confirms there are no personal or academic projects to list yet.
- Mobile visual testing, second-browser testing, and peer testing remain to be recorded. The public HTTPS desktop smoke check was completed on 2026-12-06; attach screenshots if the assignment requires them.
```

Do not replace the commit line with a guessed value. Create the release commit and record its actual hash before final submission.

## 02_Source — source-package handoff text

The project source is in the submitted source archive or repository, not in the static deployment folder alone. Include the six HTML pages, `app.js`, `styles.css`, `.htaccess`, `assets/`, `diagrams/`, `README.md`, `AGENTS.md`, and `ASSET-CREDITS.md`. Include the requirements/design/audit documents and AI evidence log as project evidence. Exclude macOS `__MACOSX` metadata, caches, personal credentials, and unrelated temporary files.

**Current workspace fact:** A local Git repository is initialized, but it has no commits or remote URL yet. `infinityfree-upload.zip` is the deployable static site package, not a substitute for a version-controlled source link.

## 01_Report.pdf — engineering report draft

### Project status and evidence rule

This report draft describes the code that is present and separates source checks from tests that still need a real browser, peer, or hosted site. The supplied URL (`https://24b032172.infinityfree.me/`) was opened in desktop Chrome on 2026-12-06. The home page rendered over HTTPS after the host JavaScript challenge; KZ/RU/EN selection and navigation among the six static pages worked in that browser, and the selected English language persisted during navigation. This is a desktop smoke check only. Do not claim mobile responsiveness, second-browser operation, peer testing, or `.htaccess` HTTP-to-HTTPS redirect behavior as verified.

### Task #01 — requirements and Agile plan

#### Audience, scope, constraints, and risks

**Audiences:** recruiters and internship programs; academic supervisors and exchange programs; professional contacts; and the TSIS #01 instructor evaluating both the portfolio and its engineering process.

**Scope:** a public portfolio with home, education/about, work experience, leadership/volunteering, international experience, and contact pages. The static prototype also includes KZ/RU/EN copy, responsive CSS, a theme control, local image assets, and language/theme preference storage.

**Constraints:** InfinityFree shared hosting under `htdocs`; static HTML/CSS/JS/PHP support; no build tool is needed; no paid hosting/domain; native system fonts; local relative asset paths; and no backend, login, database, or contact form in the current implementation.

**Risks:** unsupported biography or numerical claims; missing completed-subject/project evidence; mixed-language or awkward translations; third-party photo/license problems; layout/accessibility defects not caught by source scans; browser storage unavailable or cleared; `.htaccess`/HTTPS behavior differing on the host; and a supplied URL that has not been checked from a public browser.

**Exclusions:** invented projects, grades, private identifiers/documents, personal phone/address, unapproved employer internals, fake login, and any claim that a test or deployment occurred without recorded evidence.

#### Functional requirements

| ID | Requirement |
|---|---|
| FR-01 | The home page introduces Dosbol Abdikarim and links to the portfolio pages. |
| FR-02 | About presents KBTU, Information Systems, previous school, skills, and future plans using approved content. |
| FR-03 | The site presents confirmed completed subjects or selected learning evidence; five course titles are now listed in About; supporting learning evidence remains pending. |
| FR-04 | Experience describes the system-administration role and technologies based on approved information. |
| FR-05 | Leadership and international pages describe verified organization, volunteering, and Work & Travel experiences. |
| FR-06 | Visitors can switch KZ/RU/EN on each static page. |
| FR-07 | The selected language is restored after a page navigation/reload using localStorage. |
| FR-08 | Contact provides approved professional contact routes; current routes are LinkedIn and GitHub. |
| FR-09 | The contact page includes a concise privacy statement. |
| FR-10 | Local pages and assets load from relative paths without server-side routing. |

#### Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-01 Responsiveness | Support desktop, tablet, and mobile without clipping or horizontal overflow; visual verification is pending. |
| NFR-02 Usability | Keep navigation and language/theme controls consistent across all pages. |
| NFR-03 Accessibility | Use semantic landmarks, meaningful alt text, keyboard focus visibility, adequate contrast, and reduced-motion support. |
| NFR-04 Privacy | Omit grades, IIN/student IDs, address, phone, private documents, and secrets. |
| NFR-05 Security | Avoid untrusted HTML input, use HTTPS at launch, and protect external new-tab links. |
| NFR-06 Performance | Use local images and no unnecessary libraries, remote fonts, analytics, or build dependencies. |
| NFR-07 Maintainability | Keep translations in a parity-checked dictionary and document file layout and deployment. |
| NFR-08 Compatibility | Verify at least two browsers before launch; this remains pending. |
| NFR-09 Language quality | Keep visible essential content, metadata, and accessibility labels aligned across `en`, `ru`, and `kk`. |

#### User stories and acceptance criteria

| Story / AC | Given / When / Then |
|---|---|
| US-01 / AC-01 Choose language | **Given** a visitor is on any portfolio page, **when** they select KZ, RU, or EN, **then** page content and document metadata use that language and the preference persists to another page. |
| US-02 / AC-02 Learn education | **Given** a visitor opens About, **when** they review education, **then** KBTU, major, and previous school are described accurately; the five owner-supplied completed course titles appear in a separate block; supporting documents are not claimed. |
| US-03 / AC-03 Review experience | **Given** a visitor opens Experience or Leadership, **when** they read the page, **then** responsibilities and quantitative claims are supported by approved content and clearly defined. |
| US-04 / AC-04 Inspect skills/projects | **Given** a visitor wants skill evidence, **when** they inspect the site, **then** truthful skills and real project/evidence descriptions are shown; the owner confirms there are no personal or academic projects to list yet; skills and the five completed course titles are presented as available evidence. |
| US-05 / AC-05 Contact | **Given** a visitor wants to make a professional inquiry, **when** they open Contact, **then** they find the approved LinkedIn/GitHub routes and are not shown a nonfunctional form. |
| US-06 / AC-06 Use on mobile | **Given** a visitor uses a 360–414 px viewport and keyboard/touch controls, **when** they navigate and switch language, **then** content remains readable and controls usable with no overflow; device verification is pending. |

#### Two-iteration prioritized backlog

| Iteration | Priority and work | Exit evidence |
|---|---|---|
| 1 — Requirements/design | Confirm audiences, content/privacy, FR/NFR, stories, backlog, sitemap, wireframes, architecture, design decisions, and asset rights. | Checkpoint feedback and approved requirements/design records. Some records exist as drafts; checkpoint approvals are not recorded. |
| 2 — Implementation/release | Build the static pages, translations, responsive styles, and assets; review code; complete evidence; test; prepare InfinityFree package; deploy and verify. | Traceability matrix, required test log, peer test, public HTTPS smoke test, release archive/commit, reflection. Several release gates remain open. |

### Task #02 — content, privacy, and ethics

#### Page and language inventory

The translations are stored in `app.js` under `en`, `ru`, and `kk`. The HTML shells have English defaults which `app.js` updates on load.

| Page | Content blocks represented in code | Language treatment |
|---|---|---|
| `index.html` | Hero introduction, location, education/experience/leadership/international preview cards, category filters, photo descriptions. | Hero, headings, filter labels, card copy, image alt text, and page metadata use the three locale dictionary entries. |
| `about.html` | KBTU and Information Systems; previous school; technology list; future plans; KBTU photo credit. | Locale dictionary supplies all prose and alt text. Skills are listed without proficiency ratings. |
| `experience.html` | Sensata Group system-administration role, dates, responsibilities, supported systems. | Locale dictionary supplies heading, role, dates, duties, and page description. |
| `leadership.html` | Crystal KBTU role progression, volunteer coordination, Vienna Ball, Almaty Half Marathon. | Locale dictionary supplies copy, dates, labels, captions, and photo alt text. Numerical claims require owner evidence/definition. |
| `international.html` | Work & Travel USA, Wisconsin Dells, Adare Go Karts role and photo. | Locale dictionary supplies copy, role, date, caption, and alt text. |
| `contact.html` | LinkedIn and GitHub; concise privacy statement. No form or email address. | Privacy copy is localized; profile names are service proper names. |

The project has no separate Projects page because the owner confirms there are no personal or academic projects to include yet. Five completed course titles are listed on About: Algorithms and Data Structures, Databases, Web Development, Computer Networks, and Machine Learning. No certificates or other supporting course evidence were supplied, so the site presents titles only.

#### Asset inventory and rights

| Asset | Source/owner recorded | Use and rights status |
|---|---|---|
| `portrait-2026-03.png` | Provided by the user; user confirmed photographer publication permission. | Portrait; public use approved. User approved crop/color adjustment in prior instructions. |
| `kbtu-building-960.jpg` | Matti Blume via Wikimedia Commons, CC BY-SA 4.0. | KBTU imagery; attribution/source/license link is displayed in the site and listed in `ASSET-CREDITS.md`. |
| `almaty-half-marathon-team-2024.jpg` | User-provided photo; photographer/source not recorded. | User says publication approval applies to photos they send; identified as Almaty Half Marathon 2024. Do not edit/crop without separate approval. |
| `crystal-vienna-ball-2026-02-14.png` | User-provided photo; photographer/source not recorded. | User says publication approval applies to photos they send; identified as Vienna Ball 2026 on 14 February 2026. Do not edit/crop without separate approval. |
| `adare-go-karts-2026-07-10.jpg` | User-provided photo; photographer/source not recorded. | User says publication approval applies to photos they send; identified as Adare Go Karts on 10 July 2026. Do not edit/crop without separate approval. |
| `favicon.svg` | Local project monogram; created for this site. | No third-party asset/font license is used. |

#### Data classification

| Classification | Examples in this project | Handling |
|---|---|---|
| Public, owner-provided | Name, Almaty, KBTU/program, employer/roles, event experiences, public profile links, approved photos. | Publish only as currently approved and re-confirm uncertain claims before final report. |
| Local browser preference | Selected language and light/dark theme. | Stored in localStorage; not sent to a backend by this site. |
| Private / do not publish | Student ID, IIN, home address, personal phone, grades/GPA, private documents, credentials/API keys, internal company details. | Excluded from public code and deployment package. |
| Omitted pending evidence | Supporting documents for the five completed course titles, personal/academic projects (owner says none yet), unclear role/team-size metrics. | List only the user-supplied course titles; do not invent project work or claim certificates. |

#### Privacy and ethical risks

- **Oversharing:** public professional biographies reveal employer, dates, event affiliations, and identifiable people in group photos. Mitigation: publish only user-approved material and exclude private identifiers/documents.
- **Copyright and attribution:** the KBTU photo is CC BY-SA 4.0; preserve attribution and license/source link and honor ShareAlike if adapting it. User photos are used under the user's standing publication instruction; photographers for group images are not recorded.
- **Third-party consent:** user states required publication permissions are granted for submitted group photos. Keep this permission note; do not crop/edit those photos without separate approval.
- **AI text accuracy:** AI may overstate achievements, roles, dates, or metrics. Treat user-supplied copy as owner claims, flag uncertain numbers, and require owner review before release.
- **Account security:** no authentication or secrets are present or needed. Do not include InfinityFree account credentials in the website or submission files.

### Task #03 — software design and architecture

The project is a multi-page static site. Six HTML files provide directly addressable pages. Each shell references `./styles.css` and deferred `./app.js`; local photos and favicon are under `./assets/`. `app.js` contains three translation objects, renders page-specific markup, updates `<html lang>`, titles, descriptions, ARIA labels and active navigation, and reads/writes only `portfolio-language` and `portfolio-theme` in localStorage. No server-side route or backend is used.

Editable sources: `diagrams/sitemap.mmd`, `diagrams/usecase_or_sequence.mmd`, and `diagrams/component_architecture.mmd`.

#### Design decisions and trade-offs

1. **Separate static pages instead of an SPA.** This keeps direct `.html` routes compatible with shared hosting, avoids a build step, and makes page sections simple to inspect. Trade-off: the shared header shell is repeated across six HTML files and must stay synchronized.
2. **One client-side translation dictionary instead of three directory trees.** This keeps page structure consistent and allows a single selector and saved preference. Trade-off: JavaScript must run for localized rendering; the static no-JS fallback is English and the preference is browser-local only.
3. **Native system fonts and local images instead of remote font/image services.** This avoids extra dependencies and remote requests; trade-off: typography varies slightly by operating system. The Commons image is local and credited; user images remain local assets.

### Task #04 and #05 — implementation and multilingual quality

The runtime uses HTML5, CSS3 custom properties/classes, and vanilla JavaScript. No npm packages, framework, bundler, analytics, remote fonts, database, or form backend are present. The page shells include UTF-8 charset, viewport, semantic header/nav/main/footer landmarks, and local relative paths. Image alt text is generated from each locale dictionary. The language button uses KZ/RU/EN labels while the matching HTML language codes are `kk`/`ru`/`en`.

Source verification performed a UTF-8 round trip with `Ә, Ғ, Қ, Ң, Ө, Ұ, Ү, Һ, І`, checked dictionary parity and key references, and inspected reduced-motion/focus styles. This is source-level verification, not a fluent editorial review. Request a Kazakh and Russian speaker to review naturalness and terminology before submission.

### Task #06 — testing, security, and quality

#### Requirements traceability

| Acceptance criterion | Test mapping | Current result |
|---|---|---|
| AC-01 language, metadata, and persistence | TC-02–TC-05 | Passed in a browserless app.js harness and source checks; browser visual interaction still pending. |
| AC-02 education | TC-03, TC-10 | KBTU and school copy render. Five completed course titles are listed in About. Supporting documents were not supplied; criterion is partial. |
| AC-03 experience/leadership accuracy | TC-03, TC-11 | Copy is present and privacy scan passed; metric definitions/evidence and owner review remain pending. |
| AC-04 projects/skills evidence | TC-03 | Skills list renders. No Projects page or project descriptions because the owner confirms no personal/academic projects exist yet; criterion remains partial and should be discussed with the instructor. |
| AC-05 contact | TC-10, TC-15 | LinkedIn/GitHub links exist; no form is implemented, so form validation is not applicable. Verify live profile destinations. |
| AC-06 mobile use | TC-12–TC-14 | Not verified in a real responsive browser or second browser. |

#### Test log (do not represent unrun checks as passed)

The assignment requires at least 12 executed test cases. The following are recorded based on checks actually run in this workspace; environment, source, and method are stated. Pending checks remain open.

| ID | Test | Result | Evidence / limitation |
|---|---|---|---|
| TC-01 | JavaScript syntax check (`node --check app.js`) | PASS | Command completed without syntax error. |
| TC-02 | Locale dictionary key parity and translation references | PASS | Three dictionaries have 95 matching keys; all `t.*` references resolved. |
| TC-03 | Render each of six pages in KZ/RU/EN | PASS (harness) | Actual app.js executed in a browserless Node VM with a mocked DOM; expected locale copy appeared on all 18 page/language combinations. Not a real-browser visual test. |
| TC-04 | Language metadata and selected-state updates | PASS (harness/source) | Checked `html lang`, title/description presence, selected language state, and stored preference. |
| TC-05 | Preference across separate static page loads | PASS (harness) | Shared localStorage simulation restored KZ/RU across page reload/navigation. |
| TC-06 | Static package root `/` resolves to `index.html` | PASS | Python local HTTP server returned 200 and non-empty index response. |
| TC-07 | Six direct HTML routes | PASS | `index.html` and five subpages returned HTTP 200 from the prepared package. |
| TC-08 | CSS, JS, favicon, and five image routes | PASS | All local runtime files returned HTTP 200 and non-empty responses. |
| TC-09 | Local `href`/`src` references | PASS | Six shells checked; local paths are relative and resolved from package root. |
| TC-10 | Semantic shell, UTF-8, image alt templates, external link relations | PASS (source check) | Static inspection found UTF-8 and landmarks; external `_blank` links include `noopener noreferrer`; runtime alt text is localized. This does not replace assistive-technology testing. |
| TC-11 | Placeholder and sensitive-token scan | PASS (source scan) | No TODO/Lorem/Your Name, GPA value, IIN, phone/address, or credentials found in runtime HTML/JS/CSS. |
| TC-12 | Selected text contrast ratios | PASS (calculation) | Calculated representative CSS token pairs; not a full rendered contrast audit of every element/state. |
| TC-13 | Responsive layout at 360–414 px and 1280 px+ | PARTIAL | Desktop Chrome view was inspected at 2400 px screenshot width; no mobile viewport was tested. Responsive acceptance remains open. |
| TC-14 | Keyboard, touch, reduced motion and second-browser review | NOT RUN | Requires manual browser review in at least two browsers. |
| TC-15 | Contact form validation/XSS behavior | N/A | No form or user-input submission exists in the current code. Verify that Contact continues to present only the real profile links. |
| TC-16 | Public HTTPS/InfinityFree smoke test | PARTIAL PASS | On 2026-12-06, Chrome loaded the supplied HTTPS URL after the host JavaScript challenge. Home rendered in KZ/RU/EN; Contact, About, Experience, Leadership, and International routes opened, and English persisted across navigation. No second browser, mobile viewport, direct HTTP redirect, or screenshot export was tested. |
| TC-17 | Localized completed-subject block | PASS (source check) | The five owner-supplied subjects appear in all three locale dictionaries, the About template uses the translated keys, all three dictionaries have 95 matching keys, and source/deployment `app.js` files match. No supporting documents were provided. |

This log contains 12 checks that passed at source/harness/local-server level, one partial live-host check, and explicit pending/not-applicable cases. It does **not** satisfy the full test-evidence requirement because mobile, second-browser, manual peer, and host redirect checks remain incomplete.

#### Peer manual testing template

```text
Tester (with consent): ____________________   Date/time/time zone: ____________________
Device/OS: ________________________________   Browser/version: _______________________
Viewport: _________________________________   Language: ______________________________
Scenario and steps: _________________________________________________________________
Expected result: ____________________________________________________________________
Actual result: ______________________________________________________________________
Defect/severity: ____________________________________________________________________
Fix/commit and retest: _______________________________________________________________
Tester notes/sign-off: _______________________________________________________________
```

No peer test result is currently recorded. Fill this template only after another person actually tests the site.

#### Security checklist

| Check | Current evidence/status |
|---|---|
| Secrets, keys, personal identifiers in runtime files | Source scan found none of the specified values. Re-scan before release. |
| User input, XSS, form backend | No form/user input/backend exists. Do not imply submissions are received. |
| External new-tab links | Source uses `rel="noopener noreferrer"`. |
| Third-party runtime dependencies | None found; fonts and site assets are local. |
| Stored data | Only selected theme/language preferences are stored in browser localStorage. |
| HTTPS | `.htaccess` is supplied; behavior on the actual host is not verified. |
| Source backup/access | Git repository not present; create a versioned backup before release. |
| File upload scope | Upload only prepared runtime contents, not reports or personal project evidence. |

### Task #07 — agentic code review decision draft

These decisions are grounded in fixes and recommendations already recorded in `outputs/02-code-audit.md`. The “rejected” item describes an unsafe approach considered for the requirement gap; it is not a claim that a specific reviewer proposed fabricated content.

| Decision | Suggestion | Engineering reason/evidence |
|---|---|---|
| Accepted | Normalize the language to `en`, `ru`, or `kk` before changing page state. | Prevents unsupported stored values from producing invalid `html lang` or selection state; implemented and exercised in the app.js harness. |
| Accepted | Give active language controls and link states adequate contrast. | Contrast calculations identified low-contrast accent usage; updated dark-blue action/link tokens and calculated representative ratios. |
| Accepted | Add `rel="noopener noreferrer"` to external links opened in a new tab. | Limits opener access and referrer exposure; static/runtime links were checked. |
| Corrected | Retain a privacy statement for the assignment, but shorten it to describe only local language/theme preferences. | Earlier verbose wording listed private categories the owner asked not to discuss on the site. The final note satisfies the short privacy requirement without publishing those details. |
| Rejected | Fill the missing Projects section with invented sample work or placeholder achievements. | This would violate factual-integrity requirements. The owner confirms no projects are available; keep that section omitted and ask the instructor whether the skills/course evidence is an acceptable alternative. |

Treat this as a draft decision record; the student should confirm and explain the final decisions in their own reflection.

### Task #08 — deployment summary and reflection

| Field | Draft value/status |
|---|---|
| Hosting target | InfinityFree shared hosting |
| Public HTTPS URL | `https://24b032172.infinityfree.me/` (provided by owner; not independently verified here) |
| Deploy package | Contents of `infinityfree-upload/` into `htdocs`, with `index.html` at its root |
| Commit ID | **Pending:** local repository initialized; owner will make the first commit |
| Launch date | **Pending verification.** December 6, 2026 was supplied as the requested date, but this workspace has no deployment record proving a launch occurred then. |
| HTTPS redirect | `.htaccess` prepared; test on InfinityFree before marking complete. |
| Known limitations | No form/backend; preferences use localStorage; no personal projects yet and no supporting course documents; browser-responsive, peer, cross-browser, and hosted checks incomplete. |

#### Reflection draft (about 500 words; revise after real deployment)

This portfolio began as a request to turn my background into a professional website and became a static multi-page project for the Software Engineering TSIS #01 assignment. During planning, I narrowed the scope to information that can be represented truthfully from my current records: my Information Systems studies at KBTU, system-administration work, Crystal KBTU leadership, volunteering, and Work & Travel experience. The site now separates About, Experience, Leadership, International, and Contact into direct HTML pages, while the home page summarizes those areas. This structure fits shared hosting and avoids a framework build step.

The implementation uses HTML5, CSS custom properties, and vanilla JavaScript. The three language dictionaries are kept together in `app.js`; selecting a language changes the document language, page text, title, description, and interface labels. The selected language and theme are stored locally in the visitor’s browser. That choice keeps the site simple and avoids a server database, but it also means a preference does not follow a person to another device. The site has no contact form, backend, or login, so it does not pretend to receive messages or protect private pages.

Using AI helped me move faster through copy refinement, localization structure, CSS debugging, source checks, and the creation of editable diagrams and report drafts. The code review also showed why generated output needs evidence: polished descriptions can make unverified dates, counts, or responsibilities sound certain. I kept the quantitative leadership and event claims flagged for owner confirmation. I did not invent projects or courses. I supplied five completed course titles, which are now listed in the About page; no supporting documents were supplied. I confirmed that I have no personal or academic projects to list yet, so the project-evidence requirement remains a limitation to discuss with the instructor.

The checks completed so far include JavaScript syntax validation, locale-key parity, a browserless execution harness across all six pages and three languages, persistence simulation between page loads, UTF-8 checks, relative-path scans, local HTTP status checks, external-link review, and selected contrast calculations. These checks demonstrate that the static package is structured correctly and that the language logic works in the harness. They do not prove that the layout is sound on real phones, that screen-reader behavior is effective, or that the public InfinityFree host serves every file correctly.

The project owner supplied a public HTTPS URL, and I checked it in desktop Chrome on 2026-12-06. The site rendered in all three languages and each static page opened through the shared navigation. This does not verify mobile behavior, a second browser, peer use, or the host’s HTTP-to-HTTPS redirect. Before submission, I still need mobile and second-browser checks, a peer test, screenshots, a real Git commit, and a completed requirements traceability matrix. My next improvement is to attach course evidence if available, ask the instructor how to handle the absence of projects, and repeat the full release checklist against the hosted site.

**Before export:** verify the final word count after edits; attach hosted screenshots, actual commit, peer-test results, responsive/cross-browser evidence, and a live URL check. Do not delete the status caveats until the corresponding work is done.

## 03_AI_Evidence.pdf — structure guide and capture template

Use one section per exchange. Paste the exact user prompt and relevant AI response from the Codex chat export; the summaries below are navigation aids, not verbatim prompt transcripts. Record the tool/model name only as shown in the UI. Remove unrelated private material before exporting.

| Stage | Prompt summary to locate the exact chat text | Evaluation notes to complete |
|---|---|---|
| 1. Requirements & Design | Analyze the TSIS #01 assignment and plan an SDLC-based portfolio. | What requirements were extracted? Which assumptions were rejected? What evidence/checkpoint remains? |
| 2. Initial Multi-page Generation | Start the personal portfolio using approved background and assignment requirements. | Which files were first generated? What was useful, wrong, or unsupported? Show first usable version. |
| 3. Trilingual KZ/RU/EN Implementation | Keep About/Experience/Leadership/International/Contact as pages; use native fonts and support KZ/RU/EN. | Compare dictionary structure, `html lang`, persistence, metadata, and translation review evidence. |
| 4. Content & Privacy Refinement | Improve descriptions, education, technology list, and use approved event/portrait photos without inventing claims. | Record owner-approved content; show asset rights/alt text, the five completed course titles, and the confirmed absence of projects. |
| 5. Code Audit & Debugging | Audit localization, accessibility, privacy, relative paths, security, and InfinityFree readiness; apply fixes. | Link `outputs/02-code-audit.md`; distinguish automated/source checks from unrun browser/peer checks. |
| 6. Deployment & Documentation Prep | Prepare the static InfinityFree folder, diagrams, `.htaccess`, and submission drafts. | Show package path checks and report only deployment behavior actually verified on the public host. |

For each stage, add: **date; exact prompt; full relevant response; code/files changed; student evaluation; accepted/corrected/rejected advice; verification method/result; screenshot or chat-export page reference.** At least six meaningful exchanges are required. This guide does not substitute for the exact logs.

## Export checklist

- `01_Report.pdf`: export the Task #01–08 material and attach diagrams/test evidence; do not label pending checks as passed.
- `02_Source`: use the source archive or repository with editable diagrams, README, AGENTS, and licenses. Commit ID is pending until the owner creates a commit.
- `03_AI_Evidence.pdf`: paste exact prompts and relevant responses for at least six exchanges using the guide above.
- `04_Demo.txt`: use the plain-text block above; retain the verified URL, add the actual Git commit hash, and attach a screenshot of the live home page before final submission.


## Owner-supplied course update — 2026-12-06

The owner states there are no personal or academic projects to include at this time. The owner supplied these completed subjects for the Education page: Algorithms and Data Structures, Databases, Web Development, Computer Networks, and Machine Learning. The site lists the localized course titles only; no certificates or additional course evidence were supplied.
