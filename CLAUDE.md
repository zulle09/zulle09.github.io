# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Riccardo Zuliani's personal portfolio: a one-page static Astro 7 site (no UI framework, zero framework JS) served by GitHub Pages on the custom domain `https://riccardozuliani.com` (`zulle09.github.io` redirects there). Node >= 22.12.

## Commands

```bash
npm run dev      # dev server on :4321
npm run build    # static build into dist/
npm run preview  # serve the built dist/
```

- There is no lint, typecheck or test script. `npm run build` is the only automated check; it does not typecheck `.astro` frontmatter.
- Dependencies are deliberately minimal: `astro` plus two `@fontsource-variable/*` font packages. No Tailwind, GSAP or icon packages; icons are inline SVG and motion is CSS plus one IntersectionObserver and the hero terminal's small typing script. Flag before adding anything.
- `.claude/launch.json` (config `portfolio-dev`, port 4321) is only the desktop app's preview launcher. It is untracked.

## Content: one source, mirrored from the CV

- All copy lives in `src/data/profile.ts` (profile, nav, socials, CV link, experience, projects, education, skills). Components only render it, so content changes go there.
- The CV's source of truth is outside this repo: `~/Github Project/New_CV_Zuliani_Riccardo/riccardo_zuliani_resume.tex`. Keep `profile.ts` in sync with it (wording is near-verbatim; project descriptions are trimmed to noun phrases).
- `public/Riccardo_Zuliani_CV.pdf` is published exactly as Riccardo supplies it, phone number included. That is his decision (2026-12-04); earlier versions were built from the `.tex` with the Mobile line stripped, so don't strip it again. The 2026-12-04 file was a separate export, not built from the `.tex`: it has no THIE job and lists older projects, so it does not match `profile.ts`. To publish a new build of the `.tex` instead:

  ```bash
  cd ~/"Github Project/New_CV_Zuliani_Riccardo" && tmp=$(mktemp -d) && cp riccardo_zuliani_resume.tex "$tmp/resume.tex" && (cd "$tmp" && pdflatex -interaction=nonstopmode resume.tex >/dev/null) && cp "$tmp/resume.pdf" ~/"Github Project/zulle09.github.io/public/Riccardo_Zuliani_CV.pdf" && rm -r "$tmp"
  ```
- Only link to public repos. `github.com/zulle09/{TrainingHub,AI-Bakery-Assistant,StrudelAssistant}` were private (404) on 2026-10-11, so those entries intentionally have no link; check with `curl -IL` first. The GitHub username is `zulle09` (renamed from `zuliani99`, whose profile URL now 404s).

## Edits that span several files

- `projects[].glyph` (union type in `profile.ts`) maps to an inline SVG branch in `Projects.astro`; a new glyph needs both.
- `projects[].size` (`wide` | `narrow`) becomes 7/5 columns of a 12-column grid from 64rem. Keep rows balanced (narrow+wide, then wide+narrow) or one card stretches and leaves a gap.
- New section: add a `navItems` entry in `profile.ts` and a section `id` equal to its `href`. The `01`–`06` eyebrow numbers are hard-coded in each section component.
- New icon: add it to the name union and the shape map in `Icon.astro` (UI icons are Lucide paths, GitHub/LinkedIn are Simple Icons paths).
- `experience[].end` is optional; omitting it renders "Present".

## Theming and progressive enhancement

- Design tokens are in `src/styles/global.css`: dark on `:root`, light under `:root[data-theme='light']`. Components use `var(--token)` only, no raw colours. Text pairs were verified at >= 4.5:1 in both themes; recheck if you change tokens.
- `--accent` is the RZ logo's green: `#3ddc97` dark (the logo's own value), `#0b7a5e` light. The logo's light green `#0F8B6E` is only ~4.1:1 on `--bg`, so the light theme uses this darker shade of the same hue (>= 4.8:1 on every light background, 5.3:1 for white `--on-accent` text). `--accent-soft` (0.12 alpha dark, 0.09 light) and `--accent-line` (0.45) use the same RGB. The logo ("Logo 09 Linea") lives outside the repo in `~/Desktop/Logo 09 Linea/`: `public/favicon.svg`, `public/favicon.ico` (16/32, linked with `sizes="32x32"` so browsers that support SVG still choose the SVG) and `public/apple-touch-icon.png` are copied unchanged from its `Favicon/` folder, and the header mark in `Header.astro` is its `SVG/rz-linea-marchio-*` shape inlined with a `currentColor` stroke plus a `--accent` cursor. If the accent changes, also redo `og-image.png` (below); the favicon and touch icon keep the logo's `#3DDC97`.
- `Base.astro` runs an inline head script before paint: it swaps `html.no-js` for `html.js` and sets `data-theme` from `localStorage` (guarded). `ThemeToggle.astro` flips and persists it. The `theme-color` hex values (`#0b0d10` dark, `#fafaf9` light) are duplicated in both files and must match `--bg`.
- `.no-js` / `.js` gate JS-only UI (theme toggle, menu button) and the header's no-JS layout in `Header.astro`.
- Scroll reveal: elements with `data-reveal` (optional `--reveal-delay`) are hidden only while `html.reveal-on` is set, which an end-of-body inline script in `Base.astro` adds (skipped for reduced motion or no IntersectionObserver); it then adds `.is-visible` on intersect. Put `data-reveal` on wrapper elements, not on elements with their own hover `transform`.
- `Header.astro` also holds the scrollspy (`aria-current="location"`) and mobile menu scripts; they rely on `[data-nav-link]` hashes matching section ids.
- `SignalLine.astro` builds its hero SVG path at build time from a seeded PRNG (deterministic); the draw animation is CSS-only and renders its final state under reduced motion.
- `TerminalBackdrop.astro` is the fake `riccardo_zuliani@portfolio:~$` session in the hero. Its outputs are built from `profile.ts` (role, project titles slugified up to any `:`, the first skill group), and the jokes are hard-coded there. From 64rem it is an absolutely positioned, faded backdrop behind the hero text (`z-index: -1` inside the hero's `isolation`), and its DOM position in `Hero.astro` doesn't matter. Below 64rem it can't sit under the text without hurting readability, so it sits in flow under the hero content as a fixed-height (13rem) window that bottom-anchors lines so new ones push old ones up. Its own module script types the commands, then types `clear` and loops. Under `html.js` with motion allowed, lines not yet shown are `visibility: hidden` on desktop (keeps the box size, so the masks stay put) and `display: none` on mobile (gives the scroll effect). With reduced motion or no JS the whole session renders statically. Keep output lines short enough not to wrap on a 375px phone.

## Assets and deploy

- Fonts are self-hosted via `@fontsource-variable/*` imports in `Base.astro` (families `'Space Grotesk Variable'`, `'JetBrains Mono Variable'`).
- The portrait `src/assets/riccardo.jpg` is pre-cropped to 4:5 (1200x1500) and rendered with `<Picture>` from `astro:assets` in `About.astro`.
- Deploy: `.github/workflows/deploy.yml` (`withastro/action`) on push to `main`. The repo's Pages source must be set to "GitHub Actions". `astro.config.mjs` sets `site` to the custom domain and no `base` because this is a user-site repo.
- Custom domain: DNS is managed at Hostinger (apex A records to GitHub Pages' 185.199.108–111.153, `www` CNAME). The domain is set in the repo's Settings → Pages; with an Actions deploy a `public/CNAME` file is not used. The contact address `info@riccardozuliani.com` depends on the domain's MX records at Hostinger.
- The `gh` CLI on this machine is logged in as a different account (`theitalianelixirdev`) than the repo owner (`zulle09`); confirm before any `gh` write.
- `public/og-image.png` (1200x630) is a static link-preview image referenced by the `og:image`/`twitter:image` tags in `Base.astro`. There is no generator script: it was last drawn on a 1200x630 canvas in the dev-server page (so the self-hosted variable fonts are loaded), saved via a throwaway local receiver, and palette-compressed with the `sharp` that Astro bundles. Its top-right logo was later swapped for the Logo 09 Linea mark by patching the PNG with that `sharp`: the old mark's box was filled from the background one 48px grid period above and below (keeps the grid and glow aligned), and the new mark was rendered 38px tall (`#e7eaee` stroke, `#3ddc97` cursor) with its right edge at x=1140; nothing outside that box changed. Converting text to paths with Astro's `fontkitten` does not work, as it cannot instance the variable woff2 fonts at other weights. Redo it by hand if the name, role or accent colour changes; social platforms cache previews, so a changed image may take a while to show.
- `public/email/banner.png` (720x180) is not used by the site: it is the email-signature banner linked externally at `https://riccardozuliani.com/email/banner.png`, copied unchanged from `~/Desktop/Logo 09 Linea/Banner e firma/firma-email-720x180.png`. Keep the path stable.
- Not implemented: sitemap, contact form.

## Gotchas

- In the desktop app's browser pane the tab reports `document.visibilityState === 'hidden'`, so reveal transitions lag and screenshots can catch content mid-fade. Wait and re-screenshot before assuming a bug.
- Astro 7 is recent; check docs.astro.build for config and API details instead of relying on memory.
