# Verification — 3 November 2026

## Homepage order correction — 11 November 2026

- Changed both homepage previews to Luka Pavlič, Marjan Heričko, Tina Beranič, Luka Četina and Alen Rajšp, as requested. Alphabetical people lists and portrait sizing are unchanged. Generated HTML assertions confirmed the exact sequence in both languages.
- `npm run verify` passed: 0 errors/warnings/hints; 79 static pages, 76 translated routes, 2,744 internal links/assets and all 5 calendar cases. No new visual review for this order-only correction. Development server remains running; no push or deployment.

## People ordering and homepage portraits — 11 November 2026

- Both people lists now sort core members and collaborators separately by surname, then given name with Slovenian collation. Both homepages feature exactly Marjan Heričko, Luka Pavlič, Tina Beranič, Luka Četina and Alen Rajšp in that order. Generated HTML assertions confirmed all four pages.
- Homepage uses five desktop columns with centered portraits at approximately two thirds of the former four-column portrait width; text and tags are centered too. Responsive rules use three columns below 1000px and two below 760px, with smaller portraits.
- `npm run verify` passed: 0 errors/warnings/hints across 26 files; 79 static pages, 76 translated routes, 2,744 internal links/assets and all 5 calendar cases. `git diff --check` passed.
- Safari desktop light: visually reviewed all five homepage portraits, centered names/roles/tags and the first alphabetical row on the people page. Accessibility state confirmed all core/collaborator ordering. No new mobile-width or theme review was performed. Server remains running at http://127.0.0.1:4321/; no push or deployment.

## Luka Četina biography — 11 November 2026

- Replaced the biography and short description in both languages with the user-supplied wording and added ORCID https://orcid.org/0009-0000-0267-1092. Generated HTML assertions confirmed both descriptions and links.
- `npm run verify` passed: 0 errors/warnings/hints across 26 files; 79 static pages, 76 translated routes, 2,740 internal links/assets and all 5 calendar cases.
- Safari desktop light: visually reviewed the complete Slovenian description and ORCID button, then switched to the equivalent English profile and confirmed the translated content and ORCID in accessibility state. No mobile/theme review. Development server remains running; no push or deployment.

## Portrait optimization — 11 November 2026

- Resized both new portraits to 500 × 500 pixels, matching the four existing portraits, and compressed their JPEGs: Alen Rajšp 476,753 → 37,507 bytes; Luka Četina 119,688 → 39,556 bytes. The original crop and temporary uploads are preserved. This supersedes the earlier byte-identical import state documented below.
- `npm run verify` passed: 0 errors/warnings/hints; 79 static pages, 76 translated routes, 2,740 internal links/assets and all 5 calendar cases.
- Visually reviewed both optimized Slovenian profiles in Safari desktop light; faces and existing layout render correctly. No new mobile/theme review. Development server remains running; no push or deployment.

## User-supplied portraits — 11 November 2026

- Copied the supplied Luka Četina and Alen Rajšp JPEGs unchanged into `public/images/` and linked both Slovenian and English content entries. Byte comparisons confirm the copies match; generated HTML assertions confirm both images on both people lists and all four profiles. Temporary uploads remain for the user to remove; `temp/.gitkeep` preserves the import directory.
- `npm run verify` passed: 0 errors/warnings/hints across 26 files; 79 static HTML pages, 76 translated routes, 2,740 internal links/assets and all 5 calendar cases.
- Safari desktop light: visually reviewed Luka’s Slovenian profile and Alen’s English profile; both portraits display with intact faces and normal spacing. Confirmed both image alternatives on the Slovenian people list. No mobile-width or additional theme review was performed.
- Development server left running at http://127.0.0.1:4321/ (PID 5822). No deployment or push occurred.

## Default Light theme — 11 November 2026

- Changed the shared first-paint theme and selector default to **Light**, independent of OS appearance. Existing explicit choices still apply. Explicit System is now stored as `system`, so it can be distinguished from a first visit. Missing/invalid preferences, storage reset or denied storage fall back to Light. README updated.
- Executed the actual inline first-paint script and TypeScript-transpiled header script in a mocked browser context: **12 combinations** of light/dark OS appearance and absent/light/dark/system/invalid/blocked storage passed. Assertions covered the first paint, selector value, all three choices, persistence and cross-tab preference reset.
- `npm run verify` passed: **0 errors/warnings/hints across 26 files; 79 static HTML pages, 76 translated routes, 2,732 internal links/assets; all 5 calendar cases**.
- Safari: reloaded `/coming-soon/`, confirmed the selector displays Light and visually reviewed the light page. The existing browser preference was retained; the fresh-visitor/dark-OS default was verified by the script scenarios rather than changing OS settings or clearing browser data. No new phone-width review, deployment or push.

## Standalone Coming soon correction — 11 November 2026

This supersedes the bilingual launch-page routing described in the earlier configurable-landing-page entry below.

- Moved the launch page to **`/coming-soon/`**, English only; removed `/en/coming-soon/`, `/sl/coming-soon/` and the unused Slovenian launch content. Full `/en/` and `/sl/` homepages remain generated and directly accessible. `coming-soon` in `settings.json` or `DEFAULT_PAGE` now sends only the root `/` to `/coming-soon/`.
- Launch header has a non-linked wordmark and no language selector or full-site navigation. Its canonical/OpenGraph URL points to `/coming-soon/`; no alternate-language links to the full site are emitted. Contact and theme controls remain. Sitemap and README reflect the standalone route.
- `npm run verify` passed: **0 errors/warnings/hints across 26 files; 79 static HTML pages, 76 translated routes, 2,732 internal links/assets and all 5 calendar cases**. Added a regression assertion that scans every launch-page `href`, including metadata, and rejects `/en/` or `/sl/` destinations; verifies English language, single h1 and main landmark as well as the configured root redirect.
- Safari: entered `/coming-soon/` directly and visually confirmed the standalone English page without language controls or a clickable wordmark. Entered `/en/` and `/sl/` directly and confirmed their respective full homepage headings/navigation. Entered `/` and confirmed navigation to `/coming-soon/`; the accessibility state lists only the skip link and email contact as page links. No mobile-width review was performed.
- Development server remains running. No deployment or push occurred.

## Configurable landing page — 11 November 2026

- Added `/en/coming-soon/` and `/sl/coming-soon/` with paired editable page content, existing brand assets/tokens, the shared first-paint theme and persistent theme controls, equivalent language switching and verified contact destination. A minimal shared-layout option omits full navigation and the institutional footer on these two pages only. Both are included in the sitemap.
- `settings.json` selects `defaultPage`, currently **coming-soon**. `DEFAULT_PAGE` overrides it at build time; the Pages workflow reads the repository Actions variable of the same name. Supported values are **sl**, **en**, **coming-soon**; invalid values fail the build. README explains GitHub Settings, file editing, precedence and the need to rebuild after changing a repository variable. Existing full-site pages remain directly accessible.
- Separate build assertions passed for `sl` → `/sl/`, `en` → `/en/` and `coming-soon` with base `/lab` → `/lab/en/coming-soon/`. An invalid selection failed with the expected explanatory error. The final build was restored to the file default and root base. Regular verification now asserts the configured root redirect and its fallback link.
- `npm run verify` passed: **0 errors/warnings/hints across 26 files; 80 static pages, 78 translated routes, 2,745 internal links/assets and all 5 calendar cases**.
- Safari desktop: entered `/` and confirmed navigation to the English Coming soon page; visually reviewed its heading, contact button, existing logo, whitespace and footer. Switched SL to the equivalent Kmalu page, selected Dark and visually reviewed the translated page, dark colours and visible select focus. No new phone-width review was performed; the earlier mobile verification limitation remains.
- No push, remote setting change or deployment was performed. The development server remains running.

## GitHub Pages deployment — 11 November 2026

- The user supplied the organization and repository. Production origin is now **https://agenticlab-um-si.github.io**, base **/**; `.git` is part of the repository clone URL only. `astro.config.mjs` defaults to that origin and retains `SITE_URL`/`BASE_PATH` overrides. This resolves the earlier pending production-origin configuration.
- Updated `.github/workflows/pages.yml`: pushes to `main` and manual dispatch trigger setup, `npm ci`, `npm run verify`, upload of `dist/`, and deployment dependent on the build. Node comes from `.nvmrc` (24). Build receives explicit production URL/base and read-only permissions; deploy receives Pages write and OIDC permissions and uses the `github-pages` environment. Deployment is restricted to `main`, with serialized Pages runs. Action references follow the official GitHub documentation/action READMEs checked during this change.
- `npm run verify` passed locally: **0 errors/warnings/hints across 25 files; 78 static HTML pages, 76 translated routes, 2,726 internal links/assets; all 5 calendar cases passed**. The link count is lower because production-absolute metadata URLs are excluded by the internal-link checker.
- Additional local assertions passed: workflow parses as YAML; push branch, build environment, verification step, deployment dependency and token permissions match the intended configuration; all **76 sitemap URLs** use the production origin with `/en/` or `/sl/`; both homepages have correct canonical, alternate-language and image URLs; robots points to the production sitemap; root redirects to `/en/`.
- README and `.env.example` now document the real origin, root base, automatic deployment and one-time repository **Settings → Pages → Source: GitHub Actions** setup. No remote settings were changed, workflow dispatched, deployment performed or push made. Remote Actions execution and Pages hosting remain unverified until the changes are pushed and Pages is enabled. No layout changes or new browser review for this configuration change; the development server remains running.

## GitHub Pages actions update — 14 December 2026

- Updated `actions/configure-pages` to `v6` and `actions/upload-pages-artifact` to `v5`. The configuration action and the artifact upload it calls use Node.js 24. [Configure Pages v6](https://github.com/actions/configure-pages/releases/tag/v6.0.0) · [Upload Pages Artifact v5](https://github.com/actions/upload-pages-artifact/releases/tag/v5.0.0)
- Parsed the workflow YAML and verified the push trigger on `main`, manual dispatch, `npm run verify`, `dist` artifact path and deployment dependency on the build. The local verification passed with 79 HTML pages, 76 translated routes, 2,752 internal links and assets, and all 5 calendar cases.
- The updated workflow and the custom-domain response are pending verification after the next push to `main`.

## Default language — 11 November 2026

- Root `/` now redirects to `/en/` using the existing base-aware helper. Its HTML language, description and primary fallback link are English; Slovenian remains available through `/sl/` and language controls.
- `npm run verify` passed: 0 errors/warnings/hints across 25 files; 78 static pages, 76 translated routes, 2,880 internal links/assets and all 5 calendar cases.
- In Safari, entered `http://127.0.0.1:4321/` and confirmed automatic navigation to `/en/` with the English homepage heading and navigation. No layout changes were made. Development server remains running; no deployment or push occurred.

## Maintenance check — 11 November 2026

- Checked the npm registry and updated Astro **7.4.5 → 7.4.11**, `tailwindcss` and `@tailwindcss/vite` **4.3.4 → 4.3.5**; updated package ranges and lockfile. TypeScript remains **5.9.3**, within the existing declared range; the available major-version migration to 7.0.2 was not needed for this maintenance check. Other direct dependencies match current registry versions.
- `npm run verify` passed both before and after the update. Final result: **0 errors, warnings or hints across 25 files; 78 static HTML pages, 76 translated routes, 2,880 internal links/assets; all 5 calendar cases passed.**
- Fresh registry-backed `npm audit --json` after installation: **0 vulnerabilities**. Registry access initially hit sandbox DNS restrictions and was rerun with network permission. npm reported an unapproved optional `fsevents@2.3.3` install script; no additional script approval was applied, and verification and development serving passed.
- Safari desktop: visually inspected the Slovenian homepage; clicked English and confirmed the equivalent English homepage; opened References, reloaded after the dependency update and selected Publications. The filter selected state updated and the accessible message reported **6 references shown**; visually reviewed the reference heading, navigation and filter controls. No new mobile-width or theme audit was performed; the earlier mobile verification limit remains.
- Restarted the background development server with Astro 7.4.11. CLI status confirmed it running at **http://127.0.0.1:4321/** (PID 2699); a direct HTTP request to `/sl/` returned **200**, and server logs confirmed `/en/references/` returned **200**. The server is intentionally left running.
- No deployment or push occurred.

## Automated checks actually run

| Check | Actual result |
| --- | --- |
| `npm install` | Installed dependencies; updated Astro after initial audit exposed older-version advisories. Lockfile included. |
| `npm run check` (part of final `npm run verify`) | **0 errors, 0 warnings, 0 hints** across 23 checked files. |
| `npm run build` (part of final verification) | **Passed: 64 static HTML pages.** No backend adapter or runtime service. |
| `node scripts/verify.mjs` | **Passed:** 62 translated routes, 1,989 internal links/assets; equivalent language routes, correct language metadata, titles/descriptions, single h1, no skipped heading levels, alt attributes, local images, cross-page anchors, default portraits and collaborators with absent optional fields. |
| `node scripts/check-calendar.mjs` | **Passed:** 5 local-day, timezone, multi-day, explicit past-status and date-only cases. |
| Subpath build: `SITE_URL=https://agentic-lab.test BASE_PATH=/agentic-lab npm run verify` | **Passed:** 64 pages, 62 translated routes and 1,863 internal links/assets. Absolute metadata links are excluded from the internal-link count. The `.test` origin was used only for this check; no production domain is claimed. |
| Additional subpath metadata inspection | **Passed:** 62 sitemap URLs with the test origin/base, correct canonical, language and photograph URL generation. Rebuilt afterward with normal local configuration. |
| `npm audit --json` with network access | **Passed: 0 vulnerabilities.** An initial sandbox DNS failure was rerun successfully with network permission. |
| Python HTMLParser pass over generated HTML | **Passed:** unique IDs, main landmarks, image alternatives and no unrequested embedded services/forms across 64 pages. |
| Contrast calculation from actual theme tokens | **Passed:** 22 foreground/background pairs meet **4.5:1**; lowest tested pair **4.56:1**. Values in `contrast.json`. This is a token-level calculation, not a complete automated browser accessibility audit. |
| Content/institution external URL requests | **24 URLs checked.** Institutional pages, Crossref, GitHub and ORCID: 200. MDPI/DOI: 403; LinkedIn: 999 automated-access restriction. Raw results in `external-links.json`; provenance in `SOURCES.md`. |

The final normal-base build is in `dist/`; no test origin is embedded in it. There is no lint command configured, and no lint result is claimed.

## Safari review actually performed

Using the requested Safari browser through native computer-use controls:

- Viewed English and Slovenian homepages; reviewed hero typography, thematic research composition, section rhythm, official portraits and footer.
- Inspected the About page and individual Luka Pavlič profile, including the correct leadership role, verified contact and automatically related publications.
- Clicked SL on the English person detail page and verified navigation to the equivalent Slovenian profile and translated interface/content.
- Selected Dark using the keyboard, visually reviewed its surfaces, text, thematic accents and focus outline; navigated to References and verified persistence.
- Selected explicit Light and visually inspected it. Selected System afterward and observed the light system appearance. Live OS-theme switching was not tested by changing the user's OS settings.
- Selected Publications and verified that exactly two entries remained, the selected state updated and the accessible live message announced “2 references shown”. Also observed the restored full list.
- Scrolled the homepage and References; the compact header remained visible.
- Reviewed keyboard operation of the theme select and its visible focus state. Full screen-reader testing is not claimed.
- Tried Safari's available zoom and window-sizing controls. Zoom exercised the compact navigation breakpoint, but did **not** provide a reliable phone-size viewport for a full mobile visual review. Returned the site to Actual Size and System theme.

### Visual fixes made

1. Applied the central base size to the root so rem-based body text matches the intended readable scale.
2. Corrected collaboration-section hash links and added cross-page anchor checks.
3. Put default heading/paragraph margins in Tailwind's base layer so spacing utilities work as intended.
4. Added section h2 headings where list rows otherwise skipped from h1 to h3.
5. Added zero-minimum hero grid tracks to avoid intrinsic-width overflow at intermediate sizes.
6. Tuned compact header controls and retained content-specific section compositions.

## Remaining verification limit

**A true mobile-width Safari visual review and mobile-menu interaction test remain pending.** Safari's developer menu is disabled. A request to temporarily enable “Show features for web developers” for the responsive preview was sent; it has not yet been approved. The preference has not been changed. Responsive CSS is implemented for desktop, tablet and phone widths, but implementation alone is not recorded as a passed visual check.

No Playwright/Lighthouse/axe audit, real-device test, broad cross-browser test or production hosting test was run. No deployment or remote push occurred.

## Remaining replaceable content/configuration

- The initial fictional event was replaced with user-confirmed real event information on 5 November 2026; see the update below.
- Four core members and five external collaborators use designed initials profiles; add authorized real photographs if available.
- Some official member pages have no research-interest detail; those profiles remain concise and do not invent tags.
- Set the real `SITE_URL` (and `BASE_PATH` for project Pages) at deployment to generate production canonicals and sitemap. Without an origin, development intentionally has relative metadata and an empty sitemap.
- Static calendar selection advances when rebuilt; no runtime event API or scheduled deployment was added.

## Reference expansion — 4 November 2026

- `npm run verify` passed after the publication and template changes: **0 errors, 0 warnings, 0 hints** across 23 files; **72 static HTML pages**, **70 translated routes**, **2,313 internal links/assets**, and all **5 calendar cases** passed.
- An additional assertion pass over generated HTML confirmed all four new publications link bidirectionally with every mapped author profile and research area in **both languages**, the new testing review is featured on both homepages, and the chapter page range is present in both languages.
- Safari desktop visual review: inspected the Slovenian reference list and selected **Objave**; the accessible live message reported **6** publications. Inspected the new Springer chapter detail, including the wrapping title, summary, linked author, book/series information, page range, DOI, distinct Crossref/Springer source labels and related research link. Followed that research link and confirmed the AI4SE page lists its four related publications.
- During the development review, the running server initially retained an outdated content schema and omitted the newly added relationship/page fields. Restarting alone did not refresh it; changing the content configuration triggered a full content resync. The chapter then returned HTTP 200 and rendered the new fields and links correctly. Debug logging was removed. Static verification passed independently.
- No mobile-width review or additional theme audit was performed for this change; the earlier mobile verification limitation remains. No deployment or push occurred.

## Past-event archive — 4 November 2026

- Final `npm run verify` passed: **0 errors, 0 warnings, 0 hints** across 24 files; **78 static HTML pages**, **76 translated routes**, **2,571 internal links/assets**; all **5 calendar cases** passed.
- Additional generated-HTML assertions passed for all three events in both languages: explicit past/non-demo status; archive placement in reverse chronological order; absence from the upcoming homepage feature; bidirectional links with every mapped core speaker profile, research area and publication. Nadica Uzunova remains credited without inventing a profile or membership.
- Safari desktop: visually inspected the past-event archive, including the September 2026 cards and their historical labels; the accessibility tree confirmed all three archived entries and verified dates. Opened the Evolucija.AI talk and visually inspected the full supplied Slovenian abstract, status/date/venue/Programi metadata and research links. Followed the linked speaker to Luka Pavlič’s profile and confirmed the reciprocal event entry in its “Predavanja in delavnice” section.
- The new conference-talk label is bilingual. Existing demo event cards now explicitly say “Fictional demo event” / “Izmišljen demo dogodek”, matching the detail-page warning.
- `git diff --check` passed. No mobile-width or additional theme audit was performed for this update. No deployment or push occurred.

## Homepage affiliation strip — 4 November 2026

- Removed the affiliation strip and its unused desktop/mobile CSS from the shared bilingual homepage template.
- `npm run verify` passed: 0 errors/warnings/hints; 78 static pages, 76 translated routes, 2,569 internal links/assets, and all 5 calendar cases.
- Safari desktop visual review confirmed the Slovenian hero now leads directly into the six research perspectives, with normal section spacing and no affiliation strip.

## Real upcoming event — 5 November 2026

- `npm run verify` passed: 0 errors/warnings/hints across 24 files; 78 static pages, 76 translated routes, 2,569 internal links/assets; all 5 calendar cases passed.
- Both translations now use the user-confirmed title, description, topics and 3 December 2026, 09:00–13:00 Ljubljana timestamps, with `demo: false`. Existing URLs, location and admission are preserved. Featured cards, related rows and detail metadata share the localized date/time-range formatter; date-only archive entries keep date-only labels.
- Safari desktop: visually inspected the Slovenian detail heading, description and date/time panel; switched to the equivalent English page and inspected the description/program layout. Accessibility state confirmed both updated titles, date/time range, all 11 topics per language, upcoming status and absence of a fictional-event notice.
- No mobile-width or additional theme audit was performed. No deployment or push occurred. Browser work uses Safari, as requested.

## People tags — 5 November 2026

- `npm run verify` passed: 0 errors/warnings/hints; 78 static pages, 76 translated routes, 2,569 internal links/assets and all 5 calendar cases.
- Generated-HTML assertions confirmed all tags render on the three updated profiles in both languages, without duplicate tags. No old “Agilne metode” / “Agile Methods” label remains in people content.
- Safari desktop visual review of Luka Pavlič’s English profile confirmed the seven tags wrap cleanly, including Software Engineering and Agile Development Methods. Other profiles were checked in generated HTML; no additional mobile or theme review was performed.

## Event registration — 6 November 2026

- `npm run verify` passed: 0 errors/warnings/hints across 24 files; 78 static pages, 76 translated routes, 2,569 internal links/assets; all 5 calendar cases passed. `git diff --check` passed.
- Generated-HTML assertions confirmed the registration CTA and exact DIGI-SI destination on both homepages, both event lists and both event details.
- Safari desktop visual review: inspected the Slovenian event detail and its registration button beneath the metadata; inspected the English event list with the registration button beside the event-details link. Buttons, venue and pricing text render cleanly. Safari accessibility state confirmed the exact registration destination.
- The development server initially omitted the new schema field; changing the content-config comment triggered a full resync and the CTA then appeared. Static generation already contained the field.
- No mobile-width or additional theme audit was performed. No registration was submitted, and no deployment or push occurred.

## Footer institutional links — 6 November 2026

- `npm run verify` passed: 0 errors/warnings/hints; 78 static pages, 76 translated routes, 2,569 internal links/assets; all 5 calendar cases passed. `git diff --check` passed.
- Safari desktop: visually inspected the English footer; laboratory, institute and faculty names retain their line spacing, and the university is a separate correctly labelled link. Accessibility state confirmed all four destinations. Shared bilingual template applies the same URLs to Slovenian labels.
- The institute URL was omitted in the request (its name was repeated); the supplied `https://ii.feri.um.si/sl/` is used for both laboratory and institute, including the existing bottom-row institute link. No mobile-width or additional theme review was performed.

## People roles — 6 November 2026

- `npm run verify` passed: 0 errors/warnings/hints; 78 static pages, 76 translated routes, 2,569 internal links/assets; all 5 calendar cases passed. `git diff --check` passed.
- Generated HTML confirms corrected roles in all four translated profiles and both people lists. Lidija’s short description and body also use the new role.
- Safari desktop: visually inspected Lidija’s Slovenian profile, including the role and updated description; accessibility state confirmed Viktor’s Slovenian profile says Docent. No mobile-width or additional theme review was performed.

## Reference-derived logo — 6 November 2026

- Final `npm run verify` passed: 0 errors/warnings/hints across 24 files; 78 static pages, 76 translated routes, 2,646 internal links/assets; all 5 calendar cases passed. `git diff --check` passed.
- Safari desktop: visually reviewed the generated header symbol alongside the existing wordmark, navigation and language/theme controls in light/system and dark appearances. The mask follows the central brand token; restored System afterward. An initial cached missing-image response was resolved with the versioned asset URL.
- Confirmed the generated master has alpha transparency and created matching 256px header and 32px/192px icon assets. Shared layout uses base-aware PNG favicon links. Safari continued displaying its cached old tab icon during this session; updated browser-tab rendering is not claimed as visually verified. No phone-width review was performed.
- Source, prompt and output paths are documented in `BRANDING.md`. No deployment or push occurred.

## Logo colour-only revision - 6 November 2026

- `npm run verify` passed: 0 errors/warnings/hints; 78 static pages, 76 translated routes, 2,723 internal links/assets; all 5 calendar cases passed. `git diff --check` passed.
- Visually compared the generated edit with the original: the eight-node arrangement, upright rounded square, robot and connector paths are retained, with darker olive robot/lines and lighter sage nodes and shading. Pixel-identical geometry is not claimed for the generative edit.
- Safari desktop light/system: confirmed the complete shaded logo renders beside the wordmark without disturbing navigation. Dark brightness is configured centrally, but the selector interaction did not switch themes; a new dark visual review is not claimed. No mobile-width review was performed.
- Matching 32px and 192px PNG favicon assets use the base helper and new filenames. Safari still showed its cached tab icon; refreshed browser-tab rendering is not claimed. Source and exact built-in generation prompt are in `BRANDING.md`.

## Branding cleanup - 6 November 2026

- Removed the four superseded simplified-logo PNGs and old `public/favicon.svg`; updated the root redirect page to the current favicon. Original reference, recoloured master and three active image assets remain.
- `npm run verify` passed: 0 errors/warnings/hints; 78 static pages, 76 translated routes, 2,723 internal links/assets; all 5 calendar cases passed. `git diff --check` passed. No references to deleted assets remain in source or current branding documentation.
- No layout change or new browser review; no deployment or push occurred.

## Favicon compatibility - 6 November 2026

- Existing 32px PNG and new versioned ICO URLs returned HTTP 200 with correct image/png and image/x-icon types. The ICO contains 16px, 32px and 48px entries; the Apple touch icon is 180px. Both were resized from the current recoloured master without redesign.
- Added shared `Favicon.astro` declarations, including versioned URLs, to the root redirect and main layout. Conventional root `favicon.ico` and `apple-touch-icon.png` are available too. Apple icon guidance: https://developer.apple.com/library/archive/documentation/AppleApplications/Reference/SafariWebContent/ConfiguringWebApplications/ConfiguringWebApplications.html
- Safari desktop: opened a fresh tab at http://localhost:4321/sl/ and visually confirmed the current eight-node olive logo beside the tab title. The existing 127.0.0.1 tab still showed the old icon, consistent with retained browser favicon state. Browser caches/settings were not cleared or changed.
- `npm run verify` passed: 0 errors/warnings/hints across 25 files; 78 static pages, 76 translated routes, 2,880 internal links/assets; all 5 calendar cases passed. `git diff --check` passed. No deployment or push occurred.

## Cloudflare Web Analytics — 19 November 2026

- `npm run verify` passed with 0 errors, warnings or hints. The build generated 79 HTML pages, and all 5 calendar cases passed.
- Checked the generated HTML for exactly one beacon with the supplied token immediately before the closing body tag on all 78 pages that use the shared layout. The root redirect delegates tracking to its destination.
- Verification covered generated HTML. Live event delivery to Cloudflare remains unverified.

## Footer wordmark - 6 November 2026

- Footer lab suffix now uses font-weight 450, matching the header. The dot retains its brand colour and agentic retains the existing bold weight. Shared footer applies to both languages.
- `npm run verify` passed: 0 errors/warnings/hints; 78 static pages, 76 translated routes, 2,880 internal links/assets; all 5 calendar cases passed. `git diff --check` passed.
- Safari desktop: visually confirmed the Slovenian homepage footer displays bold agentic with a lighter lab suffix, with normal footer spacing. No additional mobile/theme review, deployment or push.

## 3 December 2026 event archive

- `npm run verify` passed with 0 errors, warnings or hints, 79 HTML pages, 76 translated routes, 2,752 internal links/assets, and all five calendar cases.
- Generated HTML confirms the event is absent from both homepages and appears first in both event archives. Both detail pages show the past status, link to the DIGI-SI event page, and contain three linked photos with localized alternative text and no registration prompt. An archived event without photos has no gallery.
- All three build assets decode as 1600 × 1200 WebP and total 353,698 bytes. They are served from `public/images/events/` independently of the TIFF originals in `temp/`.
- Safari desktop confirmed the Slovenian archive placement and showed all three gallery images in a row. The dev server initially retained the old content schema. Rebuilding its local content store restored the gallery, and the refreshed development page was checked in Safari.
- After hiding the upcoming section when it is empty, `npm run verify` and generated HTML checks passed for both languages. Safari desktop confirmed that the Slovenian archive follows the introduction directly, with the 3 December event first.
- After the recap update, `npm run verify` passed. Generated HTML includes all seven paragraphs in each language, the corrected venue and seminar format, the lab link, all three gallery images and the updated archive summaries. Desktop Safari showed both detail pages, and the language switcher opened the corresponding page.

## Homepage engineering note

- `npm run verify` passed with 0 errors, warnings or hints. Generated HTML confirms that the three cards and the closing line contain no arrows in either language.
- Safari desktop confirmed the updated Slovenian card layout and closing line alongside the two homepage links.

## Homepage Agentic Fun Facts

- `npm run verify` passed with 0 errors, warnings or hints, 79 HTML pages, 76 translated routes, 2,752 internal links/assets, and all five calendar cases.
- Both static homepages contain a readable fact and its source without JavaScript. Their browser data includes the same 50 IDs and source URLs. Two full cycles of the built script in each language covered all 50 facts per cycle without repeats and kept the source URL and accessible label in sync with the fact.
- In desktop Safari, the Slovenian card appeared below the homepage actions beside the engineering note. The Slovenian and English buttons both changed the fact and source on the page.
- After adding emoji and emphasis, `npm run verify` passed and the built script rendered a topical emoji, semantic emphasis and the matching source for all 50 facts in each language. Desktop Safari showed the updated Slovenian card after a button click, with the full sentence and source exposed in the accessibility tree.
- After adding the card transition, `npm run verify` passed. Tests of both built scripts confirmed the leftward exit, right-side entry, height adjustment, repeated-click guard and instant swap with reduced motion. Desktop Safari confirmed that clicking the Slovenian button displays the next fact and its source in the frame.
