# Software Engineering TSIS #01 — Assignment Baseline

**Owner:** Abdikarim Dosbol  
**Baseline status:** Draft for Checkpoint #01  
**Assignment source:** Lesson #14 - Software Engineering - TSIS #01.pdf (55 slides)  
**Deadline:** December 6, 2026, 23:59:59, Almaty time

This document translates the official assignment into a traceable project checklist. The assignment is the authority when it conflicts with the portfolio brief. Nothing here claims that a requirement has been implemented or verified. Update statuses and evidence as work proceeds.

## 1. Project goal and boundaries

Build and publish an original personal website through a documented AI-assisted (“vibe-coding”) engineering workflow. Show traceability from requirements and design through implementation, testing, code review, deployment, and reflection. The student remains responsible for every claim, design decision, requirement, and submitted line of code.

### Audiences

- Recruiters, internship programs, academic supervisors, exchange programs, and professional contacts.
- The course instructor and teaching assistants evaluating both the website and its engineering evidence.

### In scope

- A public personal portfolio with a concise introduction; KBTU and major; previous high school; completed subjects or a selected learning portfolio; interests, achievements and extracurricular activities; projects or skill evidence; future plans; and professional contact links.
- Complete Kazakh, Russian, and English experiences on desktop and mobile, including essential content, navigation, buttons, validation messages, and page metadata.
- Requirements, Agile plan, content/privacy review, sitemap, desktop/mobile wireframes, editable UML source, architecture/design decisions, maintainable source, repository instructions, tests, AI evidence, deployment evidence, and reflection.
- Free InfinityFree hosting and a free InfinityFree subdomain, served over HTTPS. A separately registered custom domain is optional, but must not be purchased for this assignment.

### Exclusions and safeguards

- No paid hosting, domain, or vibe-coding subscription.
- No public GPA, grades, home address, phone number, private documents, or private photos. The provided GPA is therefore excluded from the public site.
- No fabricated projects, achievements, completed subjects, skill proficiency, or biographical claims.
- Authentication is optional. If omitted, do not create a cosmetic login. If added, it requires real access control and a documented threat model; sensitive content must remain behind authentication.
- Do not publish another person's information or photographs without permission. Identify and license reused components and external assets.
- Do not email or deploy anything as a consequence of reading the assignment; those are later student actions and require actual account access.

## 2. Assignment requirement checklist

Statuses: **Not started**, **In progress**, **Needs evidence**, **Done**, **Blocked**. “Done” requires a linked artifact or recorded verification.

| ID | Requirement | Evidence expected | Status |
|---|---|---|---|
| R-01 | Define target audience, user goals, scope, constraints, risks, and exclusions before code generation. | This baseline and checkpoint approval record | In progress |
| R-02 | Write at least 8 stable-ID functional requirements and 6 non-functional requirements. | Requirements section / report | In progress |
| R-03 | Write at least 6 user stories with Given/When/Then acceptance criteria and stable IDs. | Stories and acceptance criteria | In progress |
| R-04 | Create a prioritized backlog with at least two iterations; record changes after each teacher checkpoint. | Backlog and checkpoint change log | Not started |
| R-05 | Inventory content for all three languages and identify source/owner for each photo, icon, certificate, and external item. | Content inventory and asset register | In progress |
| R-06 | Classify personal details as public, private, or omitted; get permission for others' information/photos. | Privacy classification and permission records | In progress |
| R-07 | Assess oversharing, copyright, false claims, generated-text bias, and account-security risks. | Ethics/privacy risk assessment | Not started |
| R-08 | Provide a clear contact method that avoids unnecessary personal-data exposure. | Approved contact channel in content inventory/site | Not started |
| R-09 | Create sitemap and low-fidelity desktop and mobile wireframes. | Editable sitemap and wireframes | Not started |
| R-10 | Submit one use-case or sequence diagram and one component or class diagram in editable PlantUML or Mermaid. | Diagram source files | Not started |
| R-11 | Explain architecture, page/component structure, navigation, language switching, and storage. | Design/architecture section | Not started |
| R-12 | Record at least two design decisions with trade-offs; identify/license reused components. | Decision records and license/asset register | Not started |
| R-13 | Save exact initial AI prompt and first usable output. | AI evidence log with prompt and output | Not started |
| R-14 | Use semantic HTML, maintainable CSS, and suitable JavaScript or PHP; separate content from presentation where practical. | Reviewed source | Not started |
| R-15 | Keep a repository with meaningful commits, README, and AGENTS.md or equivalent instructions covering scope, commands, conventions, and acceptance criteria. | Repository link, commit history, files | In progress — local repository initialized; owner commit and remote pending |
| R-16 | Inspect generated files/dependencies; remove unused code, placeholders, fabricated claims, secrets, and unnecessary packages. | Review checklist / commit evidence | Not started |
| R-17 | Complete KZ/RU/EN essentials with consistent structure/terminology and switching from every main page. | Translation inventory and deployed checks | Not started |
| R-18 | Set correct page language and UTF-8; verify Kazakh and Cyrillic on deployed site; manually review translations. | Source review and hosted screenshots/checks | Not started |
| R-19 | Map every acceptance criterion to a test and result. | Traceability matrix | Not started |
| R-20 | Execute at least 12 tests across navigation, languages, responsive layouts, links, forms, accessibility, browsers, errors, and deployed site. | Test log with results and evidence | Not started |
| R-21 | Run suitable automated checks and manual user testing with at least one other person; record defects and corrections. | Test evidence, tester/date, defect log | Not started |
| R-22 | Review HTTPS, input validation, secret handling, authentication if used, graceful failure, and source backup. | Security/dependability review | Not started |
| R-23 | Preserve at least 6 meaningful AI exchanges for planning, implementation, testing, debugging, refactoring, and review; record visible tool/model names. | AI evidence PDF/log | Not started |
| R-24 | Use context-rich prompts with requirements, repository map, constraints, and relevant files. | Prompt/evaluation records | Not started |
| R-25 | Request an agentic review against requirements, security, accessibility, and maintainability; personally verify findings. | Review report and verification evidence | Not started |
| R-26 | Record 3 accepted suggestions, 1 corrected suggestion, and 1 rejected suggestion, with reasons/evidence. | AI review decision log | Not started |
| R-27 | Publish using an InfinityFree account and free subdomain via File Manager or FTP, over HTTPS. | Deployment record and public URL | Not started |
| R-28 | Verify the hosted URL: languages, navigation, assets, form, and mobile layout. | Hosted smoke-test evidence | Not started |
| R-29 | Tag/archive submitted release; record public URL, final commit ID, launch date, screenshots, and hosting limitations. | Release and launch record | Not started |
| R-30 | Write a 400–600 word reflection covering prompt-to-launch changes, verification, limits, and next improvement. | Reflection in report | Not started |
| R-31 | Submit exactly the required package and follow the submission email/subject instructions. | Four deliverables and submission record | Not started |

## 3. Initial requirements candidates

These are draft requirements to review at Checkpoint #01. They do not imply that all personal content has been approved for publication.

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The home page shall introduce Abdikarim and provide clear navigation and a language selector. | Must |
| FR-02 | The site shall present approved education information, including KBTU, Information Systems, and the previous high school once its name is confirmed. | Must |
| FR-03 | The site shall present an approved selection of completed subjects or learning evidence with accurate descriptions. | Must |
| FR-04 | The site shall present approved interests, extracurricular activities, achievements, and future study/career plans. | Must |
| FR-05 | The site shall present real projects or other evidence of skills; each claim/link must be verified before publication. | Must |
| FR-06 | Visitors shall be able to switch among Kazakh, Russian, and English from every main page. | Must |
| FR-07 | The selected language shall remain consistent while the visitor navigates the site. | Must |
| FR-08 | The site shall provide an approved professional contact method and relevant public professional links. | Must |
| FR-09 | The site shall provide a short privacy statement describing what personal information is published. | Must |
| FR-10 | Navigation shall let visitors reach all required content sections from desktop and mobile layouts. | Must |

### Non-functional requirements

| ID | Requirement | Priority |
|---|---|---|
| NFR-01 Responsiveness | Essential content and interactions shall work on desktop, tablet, and mobile without horizontal overflow. | Must |
| NFR-02 Usability | Navigation, language state, links, and contact actions shall be understandable and consistent. | Must |
| NFR-03 Accessibility | Use semantic structure, keyboard-usable navigation, visible focus, meaningful alternative text, sufficient contrast, and reduced-motion support where animation is used. | Must |
| NFR-04 Privacy | Public pages shall omit grades/GPA, home address, phone number, private documents, and unapproved third-party content. | Must |
| NFR-05 Security | Serve over HTTPS; validate any inputs; expose no secrets; use no authentication unless it provides real access control with a threat model. | Must |
| NFR-06 Performance | Keep pages and assets lightweight enough to load promptly on ordinary mobile connections; avoid unnecessary dependencies and effects. | Should |
| NFR-07 Maintainability | Keep content, translations, and presentation organized for understandable updates; document setup and conventions. | Must |
| NFR-08 Compatibility | Verify the site in at least two commonly available browser engines or browsers and document the versions used. | Must |
| NFR-09 Language quality | KZ/RU/EN essential content, metadata, and interface messages shall be complete, reviewed, and free of mixed-language leftovers. | Must |

## 4. Draft user stories and acceptance criteria

| Story | Given / When / Then acceptance criteria |
|---|---|
| US-01 Choose a language | **Given** a visitor is on a main page, **when** they choose KZ, RU, or EN, **then** essential visible content and metadata use that language and the choice remains consistent across navigation. (AC-01) |
| US-02 Learn about education | **Given** a visitor wants to understand the student's background, **when** they open Education, **then** KBTU, major, previous high school, and approved completed subjects/learning evidence are presented accurately. (AC-02) |
| US-03 Review experience and interests | **Given** a visitor wants to assess fit, **when** they view experience/interests, **then** only verified responsibilities and achievements appear, with no invented metrics. (AC-03) |
| US-04 Inspect projects or skills | **Given** a visitor wants evidence of skills, **when** they open Projects, **then** each item has a truthful description and only safe, working links. (AC-04) |
| US-05 Contact the student | **Given** a visitor wants to make a professional inquiry, **when** they use the contact section, **then** they find an approved contact route without unnecessary personal data. (AC-05) |
| US-06 Use the site on mobile | **Given** a visitor uses a mobile viewport and keyboard/touch input, **when** they navigate and change language, **then** content remains readable, controls usable, and no horizontal overflow occurs. (AC-06) |

## 5. Content and privacy inventory — initial state

| Content | Current source | Publication classification | Missing verification |
|---|---|---|---|
| Name and Almaty location | User-provided project brief | Candidate public | Confirm preferred displayed form (Latin/Cyrillic/Kazakh spelling) |
| Name, preferred name Dosbol, Almaty | User-provided content/AI instructions | Candidate public | Confirm preferred display spelling/script before final copy |
| Previous school: Specialized Lyceum named after Al-Farabi; 2012–2024; honors certificate; Grade 10 Student Government President; UNICEF project coordinator/training; regional Informatics Olympiad 2nd/3rd places | User-provided content/AI instructions; supporting documents not collected | Candidate public, claims unverified | Confirm exact official English name; optionally supply evidence; approve each claim for publication |
| KBTU / SITE / Information Systems; admitted 2024; currently 3rd year | User-provided content/AI instructions | Candidate public | Confirm official English degree title and year at launch |
| GPA | User-provided project brief | **Omit** under assignment boundary against publishing grades | None; do not add publicly |
| Sensata Group, System Administrator, March 2025–present; listed computer, server, AD, network, printer and account duties | User-provided content/AI instructions | Candidate public, employer-name permission pending | Confirm official employer wording, dates, duties/technologies; permission to name company/logo; never expose internal details |
| Crystal KBTU: Head of Department Jan–May 2025; VP May 2025–May 2026; President Oct 2026–present; current membership/direct responsibility stated as 90 | User-provided content/AI instructions | Candidate public, claims unverified | Clarify May–October 2026 role/date gap; verify whether 90 is membership, direct reports, or both; no unprovided metrics |
| Almaty Marathon: involvement since 2022; Marathon Coordinator; fifth anniversary marathon completed in 2026; 40+ projects; duties across start-kit, village, route, start, finish and volunteer HQ | User-provided content/AI instructions | Candidate public, claims unverified | Confirm meaning/evidence for 40+ projects and whether team-size figure from earlier brief should be used |
| Work & Travel USA 2026: Adare Go Karts Ride Attendant, Wisconsin Dells | User-provided content/AI instructions; employer naming approved by user in that file | Candidate public | Confirm dates and any additional details only if they are to be included |
| Projects | User explicitly states there are no personal or academic projects to include yet | **Omit Projects section for now**; do not invent | Revisit only if user later supplies real projects |
| Completed subjects | Owner supplied: Algorithms and Data Structures, Databases, Web Development, Computer Networks, Machine Learning | Candidate public; course titles listed in About in KZ/RU/EN | No certificates or course descriptions supplied; list titles only and do not claim external proof |
| Portrait photo candidate | Project asset `work/assets/portrait-2026-03.png` (source supplied by user); user confirms it is their photo, explicitly approves public publication, says it was taken at a photoshoot in March 2026, confirms the photographer granted publication permission, approves cropping and color correction, and permits placement wherever needed; image shows only one person in an indoor portrait against a neutral background | **Public use and light editing approved by user; photographer publication permission confirmed** | Use in relevant portfolio section(s) where it serves the layout; avoid unnecessary repetition |
| Event/project photos and other visual assets | None collected | Unknown | Ask about each asset's date/event, ownership/permission, identifiable people/consent, permitted edits, and intended section |
| KBTU exterior image selected for education section | Wikimedia Commons file “Kazakh-British Technical University, Almaty (P1180219).jpg”; photographed by Matti Blume on 2024-04-03; licensed CC BY-SA 4.0 or later; depicts KBTU's main building | User approved use; reuse permitted subject to license | Credit Matti Blume and link the license/source; any adapted image must comply with ShareAlike; preserve attribution in site and report |
| Crystal KBTU group photo | User-uploaded project asset `work/assets/crystal-vienna-ball-2026-02-14.png`; group photograph at the Vienna Ball 2026 on 2026-02-14; user says that sending a photo means required publication permissions are granted | **Treat as approved for publication under user's standing instruction; no repeated consent check** | Use in Leadership & Activities if selected; record photographer/source as unknown unless later supplied; do not edit/crop unless separately approved |
| Almaty Half Marathon volunteer team photo | User-uploaded asset `work/assets/almaty-half-marathon-team-2024.jpg`; group in volunteer shirts at a finish area; user identified event as Almaty Half Marathon 2024; publication approval follows standing instruction | **Treat as approved for publication under user's standing instruction** | Use in volunteering section if selected; photographer/source unknown; do not edit/crop unless separately approved |
| Adare Go Karts / Work & Travel photo | User-uploaded asset `work/assets/adare-go-karts-2026-07-10.jpg`; taken at Adare Go Karts on July 10, 2026; image shows user and another person at a kart track; publication approval follows standing instruction | **Treat as approved for publication under user's standing instruction** | Photographer/source unknown; do not edit/crop unless separately approved |
| GitHub, Instagram, LinkedIn URLs | User-provided content/AI instructions: github.com/doskabol, instagram.com/qucadx/, linkedin.com/in/dosbolabdikarim/ | Candidate public links | Recheck live URLs and current profile accuracy; user must approve inclusion; GitHub university description was noted as outdated earlier and needs update confirmation |
| Email and phone | No approved public email/phone supplied | **Omit unless explicitly provided and approved** | Choose a public contact route; do not use course submission email as website contact by assumption |

Risk review must additionally address oversharing, copyright, false claims, generated-text bias, and account security before release.

## 6. Prioritized two-iteration backlog

The assignment requires at least two iterations. Dates and checkpoint feedback are pending teacher/student confirmation; this is a proposed sequence, not a claim that supervision occurred.

| Iteration | Focus | Planned outcomes | Gate |
|---|---|---|---|
| Iteration 1 — Requirements and design | Approve scope/content/privacy, requirements, stories, backlog, sitemap, low-fi desktop/mobile wireframes, UML, architecture, language/storage plan, and two decision records. | Checkpoint #01 and #02 evidence; no feature implementation until the baseline/design are ready. | Teacher review and student approval; record requested changes. |
| Iteration 2 — Prototype to launch | Generate initial version from exact prompt; implement approved content/design; review code; complete three languages; test, fix defects, deploy to InfinityFree, verify hosted site, prepare evidence/reflection. | Checkpoint #03, #04, and #05 evidence; four submission deliverables. | Hosted release and complete traceability; record checkpoint changes. |

## 7. Architecture and design decisions

**Not decided yet.** The assignment permits semantic HTML, maintainable CSS, and suitable JavaScript or PHP, but does not prescribe a framework or language-switching/storage mechanism. Decide after wireframes and content inventory. Any decision must explain trade-offs, portability/InfinityFree compatibility, maintainability, privacy, and how language state survives navigation.

**Prototype decision (2026-12-06):** user selected separate static pages for About, Experience, Leadership, International, and Contact, with a shared header and saved language preference. The visual reference is a light neutral Bento layout with system fonts only. This updates the earlier one-page proposal; see `outputs/01-design-proposal.md`.

Required design records to complete:

1. Page/component structure and content/presentation separation — **TBD**.
2. Language switching and preference persistence — **TBD**.
3. Two or more additional design decisions/trade-offs — **TBD**.
4. Every reused component, icon, image, font, and license/permission — **TBD**.

The Bento Grid direction, palette, and typography in the portfolio brief are design preferences. Apply them only where they support the assignment's readability, accessibility, responsiveness, performance, and verified storytelling requirements.

## 8. Testing, AI evidence, and release gates

- No test result is recorded yet. Before completion, map every AC to a test and result; execute at least 12 checks covering the assignment's named categories; include automated checks where suitable and one other person's manual test.
- Record test environment/browser/device, steps, expected/actual result, evidence, defect, correction, and retest.
- Preserve at least six meaningful AI exchanges across planning, implementation, testing, debugging, refactoring, and review. Record date, tool/model name when visible, exact prompt, relevant context, useful output, problems found, changes, and verification sources. Include the exact first-generation prompt and first usable output.
- Agentic review must be independently checked. Record at least 3 accepted suggestions, 1 corrected suggestion, and 1 rejected suggestion with reasons/evidence.
- Launch is not complete until the public HTTPS InfinityFree URL is checked in all languages and across required navigation/assets/form/mobile layout; capture screenshots and hosting limitations.
- Release record must include URL, final commit ID, launch date, release tag/archive, screenshots, and known limitations.

## 9. Required submission package

1. **01_Report.pdf** — requirements, backlog, ethics, design decisions, diagrams, traceability, test evidence, launch evidence, and 400–600 word reflection.
2. **02_Source or repository link** — complete source, README, repository instructions, editable diagram sources, and license information.
3. **03_AI_Evidence.pdf** — exact prompts and complete responses for at least six meaningful exchanges, plus evaluation.
4. **04_Demo.txt** — public HTTPS URL, final commit identifier, test credentials only if login exists, and known limitations. Never include passwords for personal, hosting, email, or private repository accounts.

Assignment submission instructions: email `kibo.kz.contact.01@gmail.com` with subject `Software Engineering - TSIS #01 - Dosbol Abdikarim` (confirm required surname/name ordering before sending). Do not CC `z.aldamuratov@kbtu.kz`. The assignment warns that incorrectly formatted or incomplete submissions may be rejected without resubmission. **No submission has been sent.**

## 10. Open questions for Checkpoint #01

These are the facts needed to finalize the content baseline without fabricating personal information:

1. What is the exact official English name of the previous school?
2. Which completed subjects or selected learning portfolio should appear? Give accurate names and short descriptions; no grades.
3. Confirm the Crystal KBTU role/date gap from May to October 2026 and whether “90” means members, direct reports, or both.
4. Confirm the Almaty Marathon “40+ projects” claim and whether the earlier team-size statement should be used; provide evidence if available.
5. Confirm employer naming/duties at Sensata Group, current public contact links, and whether the GitHub profile information has been updated.
6. Have any of the five teacher supervision checkpoints happened? If so, what feedback and changes must be recorded?
7. Photo inventory interview is pending; ask one category at a time and record permission details before using any image.

## 11. Change log

| Date (Almaty) | Change | Evidence / reason |
|---|---|---|
| 2026-12-06 | Initial assignment baseline drafted from the complete 55-slide assignment. | Text extraction and visual review; awaiting Checkpoint #01 and personal-content confirmation. |
| 2026-12-06 | Added the user's detailed content/AI instructions as intake facts; no final website copy prepared. | User-provided attachment `Вставленный текст.txt`; photo and final publication approval still pending. |
| 2026-12-06 | Recorded one uploaded portrait as a candidate visual asset; publication permission and provenance remain unconfirmed. | User-uploaded image; no website use authorized yet. |
| 2026-12-06 | User confirmed the portrait is theirs and explicitly approved public publication. | User confirmation in chat; date/context and remaining asset details still pending. |
| 2026-12-06 | User identified the portrait as taken at a photoshoot in March 2026. | User confirmation in chat. |
| 2026-12-06 | User confirmed the photographer granted permission to publish the portrait. | User confirmation in chat; no other people are visible in the image. |
| 2026-12-06 | User approved cropping and color correction for the portrait. | User confirmation in chat; intended section not yet confirmed. |
| 2026-12-06 | User approved using the portrait wherever needed on the site. | User confirmation in chat; plan placement by design context. |
| 2026-12-06 | Found an online KBTU main-building photo candidate on Wikimedia Commons under CC BY-SA 4.0. | Commons file page records photographer, date, description, and reuse terms; user selection pending. |
| 2026-12-06 | User approved the Wikimedia Commons KBTU building photo for the education section. | User confirmation in chat; attribution and ShareAlike obligations recorded. |
| 2026-12-06 | Reworked the website education section into separate university and previous-school cards, removed the course placeholder, and shortened the contact privacy note. | User asked for direct education content and no wording about grades, address, phone, or documents. The assignment's short privacy-statement requirement remains; completed subjects still need user details before release. |
| 2026-12-06 | Added a personal description to the KBTU card, removed the repeated center masthead from the site header, and replaced the awkward Kazakh portfolio-board title. | User noted the missing university description and broken Kazakh heading. The assignment requires clear education information, but does not prescribe a site masthead/title. |
| 2026-12-06 | Added user-uploaded Crystal KBTU group photo; user identified it as the Vienna Ball 2026 on February 14 and established that any photo they send is approved for publication with necessary permissions. | User standing instruction; do not repeatedly request publication consent for submitted photos. Photographer/source may be recorded as unknown if not supplied. |
| 2026-12-06 | Added user-uploaded Almaty Half Marathon team photo showing volunteers near a finish area; user identified it as the 2024 event. | Publication approval follows user's standing instruction; photographer/source may be recorded as unknown. |
| 2026-12-06 | Added user-uploaded Adare Go Karts photo, dated July 10, 2026. | Year follows the provided Work & Travel USA 2026 context. |
