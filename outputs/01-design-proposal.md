# Portfolio Website — Design Proposal

**Status:** Draft for design checkpoint; not implementation or final site copy  
**Assignment constraint:** Free InfinityFree subdomain, HTTPS, no paid hosting/domain  
**Visual direction:** Follow the inspected Nuralim reference's editorial hero and project board, adapted with the requested light-blue palette and the user's real content

## 1. Sitemap

```mermaid
flowchart TD
  Home[Home / Hero]
  About[About & Education]
  Learning[Selected Learning]
  Experience[Work Experience]
  Leadership[Leadership & Volunteering]
  International[International Experience]
  Contact[Contact & Privacy]
  Home --> About
  Home --> Learning
  Home --> Experience
  Home --> Leadership
  Home --> International
  Home --> Contact
```

The user chose separate pages for About, Experience, Leadership, International, and Contact. The home page links into these pages; shared navigation and saved language preference keep movement consistent. A Projects section is intentionally omitted because the user-provided content brief says there are no personal or academic projects to include.

### Reference inspection notes

The requested site was opened and inspected in the browser on desktop and at a 390 px mobile viewport. Its visible design uses a compact top bar, centered board title, language pill, oversized charcoal hero with copy on the left and a monochrome portrait on the right, then a filter row and asymmetrical content cards. Scrolling reveals cards with restrained entrance transitions; mobile condenses the header and stacks cards vertically. This project keeps that composition and hierarchy while using the requested light-blue colors and system fonts; it does not copy the reference's branding, images, biography, or projects.

## 2. Low-fidelity wireframes

### Desktop

```text
┌────────────────────────────────────────────────────────────────────────────┐
│ AD monogram     About  Learning  Experience  Leadership  Contact  KZ RU EN │
├─────────────────────────────────────────────┬──────────────────────────────┤
│ INTRODUCTION / HERO                         │ APPROVED PORTRAIT             │
│ Name + short positioning                    │                              │
│ Interests · Contact action                  ├───────────────┬──────────────┤
│                                              │ Almaty / KBTU │ 3 languages  │
├──────────────────────┬──────────────────────┴───────────────┴──────────────┤
│ EDUCATION            │ SELECTED LEARNING                                  │
├──────────────────────┼──────────────────────┬─────────────────────────────┤
│ SYSTEM ADMIN          │ CRYSTAL KBTU         │ ALMATY HALF MARATHON         │
│ Sensata Group         │ leadership           │ volunteer coordination       │
├──────────────────────┴──────────────────────┼─────────────────────────────┤
│ WORK & TRAVEL USA                            │ APPROVED PHOTO               │
├──────────────────────────────────────────────┴─────────────────────────────┤
│ CONTACT LINKS · PRIVACY NOTE · FOOTER                                      │
└────────────────────────────────────────────────────────────────────────────┘
```

### Mobile

```text
┌──────────────────────────────┐
│ AD       Menu       KZ RU EN  │
├──────────────────────────────┤
│ INTRODUCTION                 │
│ Name + short positioning     │
│ Contact action               │
├──────────────────────────────┤
│ APPROVED PORTRAIT            │
├──────────────────────────────┤
│ Almaty · KBTU · interests    │
├──────────────────────────────┤
│ EDUCATION                    │
├──────────────────────────────┤
│ SELECTED LEARNING            │
├──────────────────────────────┤
│ SYSTEM ADMIN                 │
├──────────────────────────────┤
│ CRYSTAL KBTU                 │
├──────────────────────────────┤
│ ALMATY HALF MARATHON         │
├──────────────────────────────┤
│ WORK & TRAVEL USA            │
├──────────────────────────────┤
│ CONTACT · PRIVACY            │
└──────────────────────────────┘
```

Cards collapse to a readable single column on mobile. The portrait is placed in the hero/about area; event photography appears with its relevant experience card. Keep the same image from repeating without a reason.

## 3. Proposed component and content structure

```mermaid
flowchart LR
  Visitor[Visitor]
  Visitor --> Pages[Semantic static pages]
  Pages --> Header[Shared header and navigation]
  Pages --> Sections[Page-specific content]
  Pages --> Footer[Shared footer]
  Header --> Language[Language selector]
  Language --> Content[Localized content data]
  Sections --> Content
  Sections --> Assets[Approved local and licensed assets]
  Pages --> Styles[Responsive design tokens and CSS Grid]
  Pages --> Behavior[Small JavaScript interactions]
  Behavior --> Preference[Language preference storage]
```

## 4. Architecture proposal and trade-offs

- **Proposed delivery:** static semantic HTML, CSS Grid, and small vanilla JavaScript, hosted on the required InfinityFree free subdomain. This avoids database/account complexity and fits a portfolio with no private authenticated area.
- **Content:** keep KZ/RU/EN strings in separate locale data files or a clearly separated content module, not scattered throughout layout markup. The exact organization is to be fixed before implementation.
- **Language state:** persist the selected language in browser storage and set the document's `lang` attribute correctly (`kk`, `ru`, or `en`). This keeps preference during anchor navigation and reloads. Trade-off: browser storage is device-specific and doesn't create separately shareable language URLs.
- **Contact:** use only approved public professional links initially. A form is not designed until a public email/processing approach is confirmed; avoid a decorative or nonfunctional form.
- **Projects:** omit for now per the user's explicit content instructions. Add only when real projects are supplied.
- **Visual system:** use `#F3F8FC` background, `#E8F2FA` secondary surface, white cards, `#8CC8ED` light accent, `#4A9FD0` blue, `#245477` dark blue, `#183247` text, `#6B8498` secondary text, and `#D7E6F1` borders. Keep the reference's editorial hero, centered header label, language pill, index labels, board filters, image-led cards, and open spacing. Use system fonts only, no remote font imports. Keep mobile cards stacked, with reduced-motion support and keyboard focus.

## 5. Design decisions awaiting review

| Decision | Proposal | Trade-off / open point |
|---|---|---|
| Hosting/runtime | Static HTML/CSS/JS on InfinityFree | Simple and low-maintenance; no server-side form or database |
| Navigation | Separate static pages with a shared header and active state | Direct links/bookmarks and shorter pages; shared navigation must remain consistent across files |
| Language persistence | Browser storage with `kk`/`ru`/`en` document language | Persists on the same device; doesn't encode language in shared URL |
| Contact | Approved profile links; no form yet | Avoids collecting data; assignment test plan must document form as not applicable unless a functional form is later added |
| Projects | Omit | Accurate to current evidence; may leave skills demonstrated through experience/learning instead |

## 6. Content and asset placement map

| Section | Candidate content/assets | Status |
|---|---|---|
| Hero / About | User-approved portrait from March 2026 photoshoot | Available at `work/assets/portrait-2026-03.png` |
| Education | KBTU main building photo by Matti Blume, CC BY-SA 4.0 | User-selected; attribution and license link required |
| Leadership | Crystal KBTU leadership chronology; Vienna Ball 2026 group image | Content facts supplied; photo publication approved under user's standing rule |
| Volunteering | Almaty Half Marathon 2024 volunteer team photo | Content facts supplied; photo publication approved under user's standing rule |
| International experience | Adare Go Karts photo, July 10, 2026 | Content facts supplied; photo publication approved under user's standing rule |
| Projects | None | Omitted until genuine project details are provided |

## 7. Decisions still needed before final copy/implementation

- Confirm official English name of the previous school and the university degree title.
- Choose completed subjects or selected learning evidence to show; provide exact names/descriptions.
- Clarify Crystal KBTU's May–October 2026 role/date gap and what “90” describes.
- Confirm the Almaty Marathon “40+ projects” wording and any team-size figure to include.
- Confirm Sensata Group role details/technologies and whether public naming is acceptable.
- Approve which of GitHub, Instagram, and LinkedIn should appear; check the GitHub profile update.
- Confirm whether any teacher supervision checkpoints have occurred and capture feedback.

Missing content does not prevent structural design. Do not publish unconfirmed claims or placeholder prose as facts.
