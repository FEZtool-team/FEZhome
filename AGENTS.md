# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this is

FEZhome is the landing site for **FEZtool** ("Free & Easy"), which makes open-source tools for Earth sciences. Built with **Nuxt 3** (Vue 3, TypeScript), **Tailwind CSS**, `unplugin-icons` and Google Fonts (Poppins). It is generated statically for GitHub Pages and served at https://feztool.com/ (custom domain, base `/`). It has no backend of its own: the request form posts to the FEZSaaS API and everything else is static. No test suite.

## Commands

```bash
npm install
npm run dev                                   # http://localhost:3035
npm run build                                 # github-pages preset → .output/public
npm run generate                              # what CI deploys (base /, site https://feztool.com)
```

Verify changes with `npm run build` and a check in the dev server, including a 375px mobile width with no horizontal scroll. Use Node 24 / npm 11 (same as CI) so `package-lock.json` stays valid for `npm ci`. `README.md` is the public face of the org's home page: keep it about FEZtool, not about building the site. Only one Nuxt process can run per checkout: stop `nuxt dev` before running `build`/`generate`, or the lock check fails. npm only (`package-lock.json`).

## Project skills

Read these before working in their areas:
- `.claude/skills/fez-brand`: tokens, components, tone, logo and favicon rules.
- `.claude/skills/fezrs-reference`: FEZrs facts and vocabulary. Never invent claims.
- `.claude/skills/fezhome-deploy`: build, sub-path baseURL caveats, Pages deploy.

## Layout

```
app.vue                  # NuxtLayout + NuxtPage
layouts/default.vue      # skip link, Navbar, <slot>, Footer
pages/index.vue          # stacks the Landing* sections in order
pages/request/index.vue  # status / confirm / invitation page (?ref=&t=&v=&invite=)
pages/team/[slug].vue    # member pages, prerendered (linked from the Team cards)
pages/fezrs.vue, fezfm.vue  # tool pages (/fezrs/, /fezfm/)
data/                    # team.ts (members, links, ORCIDs), logo.ts (generated logo paths),
                         #   land.ts (Natural Earth outlines), events.ts (hero globe events + sources)
composables/useTheme.ts  # system/light/dark preference
composables/usePageSeo.ts, useJsonLd.ts  # canonical, OG/Twitter tags, JSON-LD
data/schema.ts           # schema.org entities; @ids shared with FEZfm and FEZdocs
utils/highlight.ts       # tiny Python/bash highlighter for code blocks
components/
  base/                  # Navbar, Footer, Section (12-col grid), Heading, Button, Logo, ThemeToggle
  landing/               # Hero (+ HeroScene animation), About, Tools, Fezrs, Showcase, Research,
                         #   Documentation, RequestDemo, Team, Contact, Collaborations
  tools/                 # BeforeAfterSlider, Chip, ToolBadge, CodeBlock, InstallTabs, LinkIcon
assets/css/main.css      # design tokens (CSS vars) + .glass/.bg-grid/.bg-starfield/.field
assets/img/              # logo/ (Figma export + derived), fezrs/ (outputs), team/, collabs/
public/                  # favicons, site.webmanifest, .nojekyll, robots.txt
nuxt.config.ts           # baseURL, head/meta, Tailwind token mapping, github-pages preset
```

## Conventions

- Components are auto-imported by folder + file name: `components/landing/Hero.vue` → `<LandingHero />`, `components/tools/ToolBadge.vue` → `<ToolsToolBadge />`. Don't import them manually.
- Links to home-page sections use routes (`<NuxtLink to="/#team">`, `<BaseButton to="/#request-demo">`) so they also work from `/team/*`. Plain `href="#x"` is fine only inside the home page.
- Both themes come from the same tokens; see the fez-brand skill before adding colors.
- New sections go in `components/landing/` as `<section id="..." class="border-b border-glass py-section">` wrapping `<BaseSection>`, and get added to `pages/index.vue`. Add a navbar link if the section should be reachable from it.
- Colors: monochrome `fez-*` for brand and chrome. Tool colors (`rs-*` green, `cc-*` orange, `fm-*` blue) appear only where that tool is presented. No raw hex values in components.
- One form talks to a server: `landing/RequestDemo.vue` posts to `POST {fezsaasUrl}/v1/requests`. Every other form is UI only — validate locally, show a thank-you state with a `mailto:` fallback, and do not add a second API call.
- `<script setup lang="ts">`; Tailwind utilities first, `<style scoped>` only when Tailwind can't express it.
- Icons: `~icons/<collection>/<name>` (e.g. `material-symbols-light`, `mdi`). Check the name exists in `@iconify/json`.
- Images: put them in `assets/img/` and import them so Vite fingerprints them and applies the baseURL. Anything in `public/` must be referenced with the baseURL.

## SEO

- Every page calls `usePageSeo({ path, title, description, image? })` (canonical, OG and Twitter tags, all absolute from `runtimeConfig.public.siteUrl`) and `useJsonLd([...])` with entities from `data/schema.ts`. Keep the `@id`s stable: FEZfm and FEZdocs reference `https://feztool.com/#organization` and `/fezrs/#software`.
- URLs end in a slash (GitHub Pages redirects `/fezrs` to `/fezrs/`); `NuxtLink` appends it automatically.
- `sitemap.xml` is written after prerendering from the HTML pages produced (hook in `nuxt.config.ts`), so new pages are listed automatically. It exists only in `generate` output, not in `nuxt dev`.
- OG cards are 1200×630 PNGs in `public/og/`, rendered from `scripts/og/card.html` with headless Chrome (command in that file).

## Gotchas

- `BeforeAfterSlider.vue`: the "after" image is clipped with `clip-path`, and the handle and clip share one `--return-ms` transition that is applied only while returning (`RETURN_DELAY_MS` 900, `RETURN_MS` 450). Change both together. Both images must have the same framing (see the fezrs-reference skill on cropping).
- Classes that only appear in `.ts` strings (e.g. `.tok-*`) must be defined outside `@layer` in `main.css`, or Tailwind purges them.
- `vue` and `vue-router` are pinned to `latest`; be careful when regenerating the lockfile.
- `/request` is a static page that reads `?ref`, `?t`, `?v`, `?invite` from the query string, because GitHub Pages cannot serve a dynamic route for arbitrary refs. It is listed in `prerender.routes` and excluded from the sitemap; keep it `noindex`.
- `nuxt.config.ts` exposes `runtimeConfig.public.fezsaasUrl` from `NUXT_PUBLIC_FEZSAAS_URL` (default `http://localhost:8000`). The API must allowlist the site origin in `FEZSAAS_CORS_ORIGINS`.

## Commits

Short prefixed messages: `FEAT ...`, `FIX ...`.
