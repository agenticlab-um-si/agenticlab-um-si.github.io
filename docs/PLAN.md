# Implementation plan

## Cloudflare Web Analytics — 19 November 2026

- [x] Add the supplied snippet at the end of the shared Astro layout and verify its placement in the generated HTML.

## People ordering and homepage portraits — 11 November 2026 

- [x] Sort core members and collaborators by surname, then given name, using Slovenian collation in both languages.
- [x] Feature Luka Pavlič, Marjan Heričko, Tina Beranič, Luka Četina and Alen Rajšp in that order on both homepages, with smaller centered portraits and a responsive five-column desktop grid.
- [x] Run verification, assert generated ordering and review Safari rendering.

## Luka Četina biography — 11 November 2026

- [x] Update the Slovenian and English descriptions from the user’s supplied text and add his ORCID to both entries.
- [x] Run verification and inspect the profile in Safari.

## Portrait optimization — 11 November 2026

- [x] Resize both supplied portraits to 500 × 500 pixels, matching existing portraits, and compress to approximately 40 KB without changing the crop.
- [x] Run verification and review optimized portraits in Safari.

## User-supplied portraits — 11 November 2026

- [x] Copy Luka Četina’s and Alen Rajšp’s supplied photos to permanent public assets and use them in both languages.
- [x] Preserve the temporary import directory with `temp/.gitkeep`; keep original uploads available for the user to remove.
- [x] Run verification, inspect the portraits in Safari and leave the development server running.

## Default Light theme — 11 November 2026

- [x] Default first paint and the selector to Light; preserve explicit Light/Dark/System choices across visits, with Light as the missing/invalid/storage-failure fallback.
- [x] Verify theme behavior against both OS appearances, run full verification and review Safari rendering.

## Standalone Coming soon correction — 11 November 2026

- [x] Serve the English launch page at `/coming-soon/` only; keep `/en/` and `/sl/` as directly accessible full homepages.
- [x] Remove all full-site links from the launch page, including the header logo, language selector and translated metadata; correct the root selection, sitemap and README.
- [x] Run verification with a regression assertion for launch-page links and confirm all three routes and the root redirect in Safari.

## Configurable landing page — 11 November 2026

- [x] Add bilingual Coming soon pages using the existing logo, theme controls and translated content files.
- [x] Select the root destination through `settings.json` or the GitHub Actions repository variable `DEFAULT_PAGE`: `sl`, `en`, `coming-soon`. Default to `coming-soon` and reject invalid values.
- [x] Verify all choices, a subpath deployment and invalid configuration; inspect Safari and document rebuild instructions.

## GitHub Pages deployment — 11 November 2026

- [x] Set the user-confirmed production origin to `https://agenticlab-um-si.github.io` with root base `/`, preserving environment overrides.
- [x] Run the Pages workflow on every push to `main`, verify before artifact upload and deploy only the successful build, using the standard `github-pages` environment.
- [x] Document one-time Pages setup and validate workflow YAML, production URLs and full static verification locally. Remote execution remains to be confirmed after pushing.

## GitHub Pages actions update — 14 December 2026

- [x] Update the Pages configuration and artifact upload actions to versions that use Node.js 24.
- [ ] Confirm the updated workflow and verify that the custom domain serves the homepage after the next push to `main`.

## Default language — 11 November 2026

- [x] Make the root redirect default to English, including English metadata and the primary fallback link; update README and verify the redirect in Safari.

## Maintenance check — 11 November 2026

- [x] Check current npm versions and security advisories; update Astro to 7.4.11 and Tailwind/Vite integration to 4.3.5 within existing major versions.
- [x] Repeat `npm run verify`, inspect Safari rendering and exercise language switching and the publication filter.
- [x] Restart the development server with updated dependencies and leave it running at http://127.0.0.1:4321/.

1. [x] Inspect repository and verify official profiles/publications; preserve authoritative leadership. (AC01.3, AC06.3, AC08.1–3)
2. [x] Set up static Astro, Tailwind, TypeScript, self-hosted typography and current minimal dependencies. (AC01.1–2, AC03.1–2)
3. [x] Define typed content collections and populate both languages for research, references, events, people, services and page narratives. (AC04.1, AC05.1–3, AC06.1–3, AC07.1–2, AC08.1–4, AC09.1–2)
4. [x] Build shared layout, sticky navigation, equivalent language switching and persistent system/light/dark themes. (AC02.1–3, AC03.3)
5. [x] Implement editorial homepage, six section pages and research/reference/event/person detail pages. (AC03.4, AC04.2–3, AC05–9)
6. [x] Add profile images/fallbacks, metadata, social image, sitemap and deployment/base configuration. (AC08.4, AC10.1–2)
7. [x] Document content editing, design, provenance and deployment. (AC01.3, AC04.1)
8. [x] Run final type/build/link/content checks, inspect desktop/themes in Safari, fix findings and record actual verification. (AC10.3)
9. [ ] Complete phone-width Safari visual review and mobile-menu interaction after approval for the temporary responsive-preview setting. See `VERIFICATION.md`; this check is not claimed as passed. (AC10.3)

## Reference expansion — 4 November 2026

- [x] Verify the four requested publications against publisher-deposited metadata and the accessible Springer abstract; retain raw Crossref records.
- [x] Add matching Slovenian and English entries, with original titles, verified authors, DOI, publication dates and summaries.
- [x] Connect publications bidirectionally with relevant research areas and existing author profiles; feature the latest testing review on the homepage.
- [x] Support chapter page ranges and bibliography without empty issue fields.
- [x] Run `npm run verify` and inspect the updated pages in Safari (details in `VERIFICATION.md`).

## Past-event archive — 4 November 2026

- [x] Verify dates, locations, presenters and workshop descriptions using official event sources and the user's talk abstract.
- [x] Add three past events in Slovenian and English, preserving date-only values and the complete supplied Slovenian abstract.
- [x] Connect event details with existing speaker profiles, research areas and related publications in both directions.
- [x] Distinguish archive cards from upcoming events, retain the fictional demo label, and support reusable compact event rows on related pages.
- [x] Run static verification, assert event relationships and archive placement, and review actual Safari rendering; record results in `VERIFICATION.md`.

## Homepage affiliation strip — 4 November 2026

- [x] Remove the UM FERI / Information Systems Laboratory affiliation strip between the hero and six research perspectives in both languages, including unused CSS.

## Real upcoming event — 5 November 2026

- [x] Replace the fictional demo with user-confirmed bilingual titles, descriptions and topics for 3 December 2026, 09:00–13:00; preserve URLs and other metadata.
- [x] Display the event time range on featured cards, related rows and event details using the Ljubljana timezone.
- [x] Run `npm run verify` and visually review the updated event in Safari.

## People tags — 5 November 2026

- [x] Update the user-specified tags for Luka Pavlič, Marjan Heričko and Luka Četina in both languages, including the agile development methods label.
- [x] Run verification, confirm all six generated profiles and visually inspect tag wrapping on Luka Pavlič’s English profile in Safari.

## Event registration — 6 November 2026

- [x] Add the user-supplied DIGI-SI registration URL to both translations and expose it on featured event cards and event details.
- [x] Update the venue and replace unconditional free-admission wording with pricing/conditions on DIGI-SI, based on the published registration page.
- [x] Run verification and inspect the updated pages in Safari.

## Footer institutional links — 6 November 2026

- [x] Link the laboratory, institute, faculty and university names in both languages to the requested institutional destinations; use the supplied institute domain for the repeated-name URL omission.
- [x] Run verification and inspect the footer in Safari.

## People roles — 6 November 2026

- [x] Correct Viktor Taneski’s and Lidija Vincekovič’s roles in both languages, including descriptions referring to the old role.
- [x] Run verification and inspect the updated profiles in Safari.

## Reference-derived logo — 6 November 2026

- [x] Generate a simplified transparent mark from the user’s supplied robot/diamond image; preserve reference and generated master.
- [x] Replace the header symbol with a theme-aware brand-colour mask and add matching 32px/192px PNG favicon links through the base helper.
- [x] Run `npm run verify` and review the header in Safari light/system and dark appearances.

## Logo colour-only revision - 6 November 2026

- [x] Replace the simplified mark with a recoloured version retaining all eight nodes, the robot, connectors and shading.
- [x] Display the shaded image in the header and regenerate matching favicon assets with distinct URLs.
- [x] Run verification and inspect the revised header in Safari.

## Branding cleanup - 6 November 2026

- [x] Remove the four superseded simplified-logo PNG files and old SVG favicon.
- [x] Point the root redirect page to the current recoloured favicon; preserve the original reference and current master.
- [x] Run verification.

## Favicon compatibility - 6 November 2026

- [x] Verify the existing PNG response and inspect Safari favicon rendering.
- [x] Add a multi-resolution root ICO fallback and Apple touch icon from the existing recoloured master; share versioned favicon declarations between the redirect and layout.
- [x] Run verification and confirm the current logo appears in a fresh Safari tab.

## Footer wordmark - 6 November 2026

- [x] Match the header's 450 weight for the footer lab suffix, preserving the bold agentic prefix and brand-coloured dot.
- [x] Run verification and review the footer in Safari.

## 3 December 2026 event archive

- [x] Archive the event in both languages and update the announcement to reflect that it has taken place.
- [x] Add the three supplied photographs to both event detail pages as optimized WebP files.
- [x] Omit the upcoming events section when the calendar has no upcoming events.
- [x] Replace the event description with the supplied bilingual recap and update the venue and format.

## Homepage engineering note

- [x] Remove arrows from the three workflow cards and the closing line in both languages.

## Homepage Agentic Fun Facts

- [x] Import the 50 supplied facts into paired Markdown files with their identifiers, categories and sources.
- [x] Add a bilingual homepage card with a static fallback and a button that cycles through facts in random order.
- [x] Add a topical emoji and emphasize the main takeaway of each fact in both languages.
- [x] Slide the current card out to the left and the next card in from the right, with an instant swap when reduced motion is enabled.
