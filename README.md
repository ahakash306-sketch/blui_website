# Blui · Design system website review

Static website with local media, fonts, documentation, source viewer and React downloads. No website build step or API key is required.

## Deploy on GitHub Pages

1. Extract this archive. Keep its folder structure and upload the contents (not the ZIP itself) to the website repository root. Include `index.html`, `assets/`, `downloads/`, and `.nojekyll`.
2. Preserve any existing `CNAME` file and domain configuration. Do not replace the website's configured custom domain with a placeholder.
3. Commit the changes. In Settings → Pages, select the existing deployment branch and / (root) if needed.
4. Open your deployed Pages URL after the build finishes. All asset and download paths are relative. Each supplied file is under GitHub's 25 MiB browser upload limit.

## Local preview

Run `python3 -m http.server 8000` from this folder, then open http://localhost:8000. No React build is needed to serve the documentation site.

## React source distribution

Develop includes a complete starter project and 26 individual bundles from a reviewed source snapshot. Each ZIP contains a React example, the implementation files, related CSS and package lock. Visitors can read and copy the source inside the website without a link to the working GitHub repository. The native HTML previews in the documentation are separate from the React implementation. The ZIPs are downloads, not an npm-published Blui package.

To run a React download: install Node 22.12+ or a newer supported LTS version, extract the ZIP, open a terminal in its folder, run `npm ci` then `npm run dev`. Use `npm run typecheck` and `npm run build` before deploying. The sign-up example does not authenticate or send data.

To update later: replace the individual bundle and its corresponding entry in `assets/component-source.js`, and update the documentation registry in `assets/blui.js`. Re-test the new bundle and the website. Keep source code, shared styles and token versions synchronized.

## Earlier snapshot validation

- Clean dependency install, TypeScript and Vite production build: complete starter.
- TypeScript and Vite build: each of the 16 individual bundles, using the same installed lockfile dependency tree.
- npm audit: zero known vulnerabilities reported at validation time (including development dependencies).
- Chromium: component routes, source modal file switching, ZIP download, new preview controls, dark mode, 390/768/1440px width checks.
- No links to the working GitHub repository in published HTML, JS or component ZIPs.
- The Content Security Policy restricts the static documentation to local resources; no network fetches, embedded third-party scripts, or server-side credentials. Keep any secrets out of the downloadable code.
- Figma visual parity could not be independently verified; the documentation is based on the retrieved React source snapshot. Full WCAG conformance and security guarantees require application-specific testing.

Blui's own redistribution/license terms need owner confirmation. Existing third-party font notices are included. User-provided brand artwork and video retain existing ownership.

## v52
Fixed Develop hero and command surfaces to inherit the active semantic theme, with explicit foreground bindings.

## v53
Aligned Develop layout, action controls, installation steps and FAQ with the documentation system.

Calendar preview: fixed seven-column cell sizing and single-line day labels, with theme-aware selected/disabled states.

## v54
Calendar, Container and Stack illustrations now use semantic theme colors; related layout preview surfaces follow the active theme.

## v55
- Agents page adopts Develop layout and responsive styles; searchable component references and copyable onboarding/CLI examples. Agent downloads remain gated pending integration.
- Shared component catalogue sorted alphabetically across Design, Develop and Agents.

### v55 revised local preview
Roadmap now shares Developer/Agents styling and updated milestone statuses. A shared progressive enhancement adds themed custom menus to single native selects, preserving native values and change events. Existing external labels are retained; floating-label parity and browser/accessibility verification remain pending. No deployment or public agent downloads are enabled by this update.

## v55 maintenance
- Shared command layout uses container-based wrapping; Compose prompt gets full row. Copy feedback preserves original label and handles repeated clicks and clipboard failure.
- Mobile navigation uses full-width touch rows, active state, compact search, Escape/outside dismissal and breakpoint reset.
- Node syntax checked; Chromium navigation blocked by environment policy, so visual and clipboard verification pending.

## Layout review

Box, Flex, Grid, Grid Item, Divider, Spacer, Scroll Area, Panel Group, Resizable Panel and Resize Handle are available under Design system, Develop and Agents. Search for layout or grid. The bundled discovery catalogue is v0.5.0 with 26 entries. All 26 individual React projects and the starter passed TypeScript and Vite builds with the shared locked dependencies. The React layout checks ran in GitHub Actions. Website navigation, counts and preview controls were checked with a simulated DOM. Visual browser verification of this website copy is pending.

## UX guidance

The Design principles page covers 16 topics. All 26 component references include purpose, UX principles and specific review checks. Cards and Carousel remain design examples. The website keeps component controls and icon samples while removing directional arrows from site navigation and calls to action.
