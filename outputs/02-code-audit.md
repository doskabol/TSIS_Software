# Portfolio Code Audit — TSIS #01

**Date:** 2026-12-06  
**Scope:** six static HTML shells, `app.js`, `styles.css`, `assets/`, README, repository instructions, and assignment baseline.  
**Outcome:** source-level critical and localization fixes applied. Not approved for deployment yet.

## Audit summary

| Severity | File / line or component | Finding | Exact fix / status |
|---|---|---|---|
| Critical | `styles.css:37–38` | A malformed rule joined the `.section` block and `.page-heading` declaration, so the CSS parser could discard heading rules and following declarations. | Split the declarations into separate valid rules. Brace counts now balance; visual verification is still pending because the local preview opened blank in Chrome. |
| Critical | `outputs/00-assignment-baseline.md` (privacy inventory) | A numeric GPA had been copied into the project-planning document even though the assignment says to omit grades from public materials. | Removed the numeric value. Current project files contain only the instruction to omit GPA, not the grade itself. |
| Medium | `app.js:63–78, 117–136` | A stale or unsupported language value could leave `<html lang>` and the selected language state inconsistent. | Normalize to a supported locale (`en`, `ru`, or `kk`) before rendering; use that value for metadata, pressed states, and persisted preference. |
| Medium | `app.js` locale copy (`en`, `ru`, `kk`) | RU/KZ copy contained English job wording (`Ride Attendant`), the untranslated activity label `Event Village`, and IT wording that read as an English leftover. | Replaced the role and event-area wording with Russian/Kazakh equivalents and expanded the technical-support wording. Product, organization, and technology names remain in their official forms. |
| Medium | `app.js:71–78`; all six HTML shells | Translation must also update document language, title, description, navigation/controls’ accessible names, image alt text, and active-page state. | Verified locale dictionaries have the same 95 keys, every referenced `t.*` key exists, UTF-8 is declared in each shell, and the render path updates document language, title, description, accessible labels, and active navigation. Desktop Chrome check on 2026-12-06 confirmed locale switching and language persistence through navigation. |
| Medium | `styles.css:1, 63` | Light-blue accent text and a white active-language label on the brighter accent did not meet normal-text contrast. | Use dark blue for interactive/link text and white text on the dark-blue action fill. Measured examples: muted text on white 5.66:1; white on action blue 8.05:1; dark-theme accent on dark surface 7.31:1. |
| Medium | `app.js` internal home-board links | Two dynamic board links lacked an explicit relative prefix, which made root-directory hosting assumptions less clear. | Changed local links to `./about.html` and `./leadership.html`; HTML shells and runtime assets use relative paths. Local references were checked for existence. |
| Medium | `app.js` external links | New-tab GitHub/LinkedIn/source links require opener isolation. | Added `rel="noopener noreferrer"` to all runtime and static `_blank` links. No contact form exists, so form validation and XSS handling do not apply. |
| Medium | Assignment requirements FR-03 / FR-05; `about.html` and page content | There is no Projects page/section because the owner confirms no personal or academic projects are available. The owner supplied five completed subject titles, now listed on About in KZ/RU/EN; supporting documents were not supplied. The title list does not replace the project evidence requirement. | Not fabricated. This remains a release blocker until Abdikarim supplies real material or the instructor confirms an acceptable alternative. |
| Medium | Assignment requirements R-15, R-19–R-29; project root and `outputs/00-assignment-baseline.md` | A local `.git` repository is now initialized but has no commit or remote; the traceability matrix is still a draft, and required test/manual-user/deployment evidence is not complete. | Not fabricated or marked complete. Set up the repository, complete the matrix and test log, conduct the required manual review, and verify the public HTTPS InfinityFree site before release. |
| Medium | `app.js:27, 42`; `outputs/00-assignment-baseline.md:127–128` | Public copy includes quantitative claims such as 90 organization participants, 40+ event projects, and volunteer teams up to 100 people; the baseline still marks their definitions/evidence for confirmation. | Values come from user-supplied project context, not generated research. Keep them flagged for owner confirmation and add evidence/definitions before the academic release. |
| Minor | `styles.css` (responsive layout rules) | Some layout declarations are repeated across base, redesign, and breakpoint rules. This is valid CSS but makes future edits harder to review. | Consolidated the light/dark palette tokens into one block each; remaining responsive overrides are retained pending a visual regression review. |
| Minor | `about.html`, `experience.html`, `leadership.html`, `international.html`, `contact.html` | Each page shell is compressed onto a single long line, which makes line-level review and merge conflict resolution harder. | No runtime change needed. Recommend formatting the static shells before the final submission snapshot. |
| Minor | Local browser validation | The browser first showed stale content, then a blank page after navigation; an HTTP request to the local server returned 200, but the current build could not be reliably inspected at desktop/mobile widths. | Recorded as unverified. Do not treat responsive, interaction, cross-browser, or deployment checks as passed. |

## Checks completed

- `node --check app.js` passes.
- English, Russian, and Kazakh dictionaries each contain 95 keys; their key sets match and all `t.*` references resolve.
- No `Lorem ipsum`, `TODO`, `Your Name`, broken dictionary keys, or console logging was found in runtime source.
- All six HTML files declare UTF-8 and include semantic header, navigation, main, and footer elements.
- Static local stylesheet/script/favicon links resolve; `_blank` links include `noopener noreferrer`.
- A UTF-8 round trip preserved `ӘҒҚҢӨҰҮҺІ`.
- Runtime HTML/JS/CSS scan found no GPA value, IIN, student ID, home address, phone number, or credential/API-key strings. The assignment baseline mentions the policy to omit GPA but no numeric grade.
- No external script, stylesheet, font package, build dependency, analytics, or contact form is present.
- The local KBTU photo is attributed in the UI and `ASSET-CREDITS.md`. Image inspection showed ordinary size/color-profile/device metadata; the metadata fields surfaced by `sips` contained no GPS coordinates.
- Responsive overflow, keyboard flows, manual translations, another browser engine, and the InfinityFree-hosted site are **not verified**.

## Code review recommendations

1. FR-03 now lists five owner-supplied completed subjects; add supporting evidence only if available. For FR-05, ask the instructor how to satisfy project evidence while the owner has no projects. Keep unsupported claims out of the site.
2. Add the acceptance-criteria traceability matrix and the assignment’s required test log before the release snapshot; cover language switching, persistence, keyboard/touch controls, page links, and 360/390/414/1280+ widths.
3. Run a manual translation review with a fluent Kazakh and Russian reader, paying particular attention to official names, technical terminology, image descriptions, and natural wording.
4. Consolidate duplicate CSS overrides and format all HTML/JS/CSS consistently; then test the reduced-motion, focus-visible, contrast, and mobile-menu states in two browsers.
5. Create the first meaningful commit in the initialized repository, add a remote only if approved, retain a clean source backup, upload only the documented static runtime files to InfinityFree `htdocs`, and verify the final HTTPS URL and asset paths before claiming deployment.

## InfinityFree static package verification

Prepared `infinityfree-upload/` with `index.html` at its root. It contains exactly six HTML files (`index.html`, `about.html`, `experience.html`, `leadership.html`, `international.html`, `contact.html`), `app.js`, `styles.css`, and the six local assets in `assets/` (five images plus `favicon.svg`). There is no bundler, package manifest, build command, server-side route, or `dist/` folder.

- Local HTTP server check: all 14 runtime pages/assets returned HTTP 200.
- Every local `href`/`src` in the six HTML shells is relative and resolves from the prepared folder; external source/profile links remain intentionally absolute HTTPS links.
- A browserless harness executed the actual `app.js` across all six static pages in KZ/RU/EN and checked page copy/title, `<html lang>`, description metadata, selected-language state, and stored preference. The cross-page persistence simulation passed.
- A desktop Chrome check of the supplied InfinityFree URL was completed on 2026-12-06: HTTPS, homepage in all three locales, and all five subpage routes loaded, with language preference preserved through navigation. Mobile, second-browser, peer, and HTTP-to-HTTPS redirect checks remain open.

Upload the **contents** of `infinityfree-upload/` directly to InfinityFree `htdocs`, preserving `index.html` at the `htdocs` root. Do not upload the parent project folder or its documentation/evidence directories.
