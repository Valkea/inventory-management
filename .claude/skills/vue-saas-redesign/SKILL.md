---
name: vue-saas-redesign
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface - replace a top navigation bar with a collapsible vertical sidebar on the left, introduce a design-token system for consistent spacing/typography/color, and polish every view to a professional standard without changing app behavior. Use this skill whenever the user wants to modernize, restyle, refresh, or "make professional" a Vue app's look, move navigation to a side menu / left nav / sidebar, build an app shell or admin-dashboard layout, fix inconsistent spacing across pages, or make a Vue frontend look like Linear, Vercel, Stripe or similar SaaS products - even if they don't say "SaaS" or "sidebar" explicitly.
---

# Vue 3 SaaS Redesign

Turn an existing Vue 3 app into a clean SaaS-style product UI: a left sidebar for navigation, a slim top bar for context and actions, a token-driven spacing and type system, and consistent page structure across every view.

The goal is a *visual and structural* redesign. Data fetching, state, routing, API calls and business logic stay exactly as they are. A redesign that breaks a filter or a modal is a failed redesign, however good it looks, so treat behavior preservation as the first requirement and polish as the second.

## Workflow

Work through these phases in order. Each one builds on the previous, and skipping discovery is the most common way to end up with a sidebar that duplicates routes, loses translated labels, or hides a control that used to live in the header.

### 1. Discover the current app

Read before writing. Find and note:

- **Project rules**: `CLAUDE.md` files (root and `client/`), lint config, and conventions such as "no emojis", required subagents for `.vue` edits, or a stated design palette. Follow them - they override this skill's defaults.
- **Routes**: the router definition (`main.js`, `router/index.js`, or similar). List every route, and also note view files that exist but are not routed (don't add them to the nav unless asked).
- **The shell**: usually `App.vue`. Identify the current nav, everything else in the header (logo, language switcher, profile menu, notifications, search), and anything rendered between header and `<router-view>` (filter bars, banners).
- **Global styles**: where they live (`App.vue` unscoped `<style>`, `main.css`, `style.css`), existing CSS variables, colors in use, font stack, and breakpoints.
- **Component style**: `<script setup>` vs `export default { setup() }`, Options API, TypeScript or not. New code must match what's already there. If the project mixes styles, follow the one its docs (`CLAUDE.md`, README) prescribe, or else the one the views use.
- **UI libraries**: Vuetify, PrimeVue, Element Plus, Naive UI, Tailwind, Quasar. If one is present, build the shell with its layout primitives (e.g. `v-navigation-drawer`, Tailwind utilities) instead of hand-written CSS, and skip the parts of this skill that the library already covers.
- **Labels**: whether nav text goes through i18n (`t('nav.x')`, `$t`). Keep the exact same keys; hard-code nothing that was translated before. If an old nav label was hard-coded while its siblings were translated, add a key for it in *every* locale file so the new nav is uniformly translated.
- **Sticky/fixed elements and z-index**: headers, filter bars, modals and dropdowns that assume a top nav of a given height. Write down the z-index values modals and dropdowns already use (often 1000+). The new sidebar, drawer and backdrop must sit *below* them, so build the z-index tokens around the existing scale rather than imposing a new one.
- **Scoped overrides of shared classes**: grep each view's and component's scoped `<style>` for class names that are also defined globally (`.page-header`, `.card`, `.card-header`, `.stat-card`, `.badge`, `.loading`, `.error`). These local copies silently defeat a global restyle, so list them now. You'll delete the redundant ones in phase 5.

### 2. Write a short redesign brief and confirm it

Before editing, give the user a compact plan (10-15 lines): the nav items in order, what moves into the top bar, where the filter bar (or similar) goes, the palette (derived from the existing one), and anything you noticed that's out of scope.

Then ask the user the few taste decisions that genuinely change the result. Use a structured question tool such as AskUserQuestion if one is available, with your recommended default listed first. These are the four that matter most:

- **Sidebar tone**: light (white, thin border, tinted active item) or dark (slate-900, light text). See the dark variant in `references/design-tokens.md`.
- **Accent color**: the app's existing accent, or a proposed alternative such as indigo, or monochrome slate.
- **Card style**: bordered near-flat (1px border, minimal shadow) or soft elevated (no border, wider shadow).
- **Nav organization**: flat list, or grouped with section labels. Grouping only pays off with about 7 or more items.

Use defaults for everything else. If the user has already said "just do it" or the run is non-interactive, state the brief and the defaults you chose, then proceed.

### 3. Establish design tokens

Add CSS custom properties on `:root` in the global stylesheet, derived from the colors the app already uses, so the redesign feels like an evolution rather than a different product. See `references/design-tokens.md` for the full token sheet and how to map existing colors onto it.

Every spacing, radius, shadow, font-size and color you write from here on should reference a token. This is what produces "consistent spacing": not careful eyeballing, but a closed set of values (4/8/12/16/24/32/48) that everything snaps to.

### 4. Build the sidebar and app shell

Create a dedicated `AppSidebar.vue` (and `AppTopbar.vue` if the header holds more than a title) in the components folder. `references/sidebar-component.md` has a complete reference implementation with the layout CSS - adapt it to the project's component style and labels rather than pasting it blindly.

Requirements that matter for a professional result:

- **Nav driven by data**: one array of `{ to, label, icon, group? }`, rendered with `v-for` keyed by `to`. Adding a page later means adding one line.
- **Correct active state**: use `router-link`'s `active-class`/`exact-active-class`. The root route `/` needs exact matching or it will look active on every page. Remove old manual `$route.path === ...` checks.
- **Icons**: inline SVG at 20px with `stroke="currentColor"`, so they inherit the active color. No emojis and no new icon dependency unless the project already has one.
- **Collapsible**: on desktop, a toggle shrinks the sidebar to a 64-72px icon rail. Labels are hidden but stay available as `title`/`aria-label`. Save the preference in `localStorage` inside try/catch.
- **Responsive**: below ~1024px the sidebar becomes an off-canvas drawer opened from a hamburger in the top bar, with a backdrop. It closes on route change, on backdrop click and on Escape.
- **Accessible**: `<nav aria-label="Main">`, `aria-current="page"` on the active link (router-link does this), visible `:focus-visible` rings, and `aria-expanded` on toggles.
- **Shell layout**: CSS Grid with `grid-template-columns: var(--sidebar-width) minmax(0, 1fr)`. The `minmax(0, 1fr)` / `min-width: 0` on the main column matters: without it, wide tables and SVG charts push the page sideways.

Relocate header contents deliberately. Brand/logo goes to the top of the sidebar. The user/profile menu goes to the sidebar footer or the top-bar right side. The language switcher, global search and notifications go to the top-bar right side. A global filter bar sits at the top of the content area, under the top bar: sticky on desktop, but static below 768px, where wrapped filters would otherwise eat a third of the screen. Nothing that existed before may disappear.

The left of the top bar is a **breadcrumb** (muted workspace or app name, a slash, then the current page in medium weight), not a title. Views already have their own `<h2>`, and a second large "Overview" right above it reads as a bug. The breadcrumb gives context without competing.

### 5. Polish the views

Start by deleting the redundant scoped copies of shared classes you listed in phase 1, or the global restyle won't reach those views. Keep a local rule only if it does something the global one doesn't, and then make it reference tokens.

Then go view by view and bring each one onto the system:

- One consistent **page header** pattern: title, optional one-line description, and actions on the right. Check the real markup first. If the title and description are bare siblings with no wrapper, a flex `.page-header` lays them side by side, so use plain block flow and add flex only where there's an actions slot.
- **Cards**: same padding (`--space-6`), radius, border and shadow everywhere. Prefer a 1px border plus a very subtle shadow over heavy drop shadows.
- **Stat/KPI tiles**: label (small, muted, medium weight), value (large, tabular-nums), optional delta.
- **KPI grids with no orphans**: a lone tile on its own row looks broken. If the number of tiles is known (say 5), pick explicit column counts per breakpoint (5, then 3+2, then 2 with the last tile spanning both, then 1) instead of a blind `auto-fit`. Also check that the longest value (e.g. `$31,166,853`) fits its tile at every width, and that a label wrapping to two lines doesn't push its value lower than its neighbors' (reserve two lines for labels, or lay the tile out as a flex column with the value pinned).
- **Tables**: sticky header where useful, row height of about 44-48px, muted uppercase small header text, numeric columns right-aligned with `font-variant-numeric: tabular-nums`, and subtle row hover. Bigger cell padding can make fixed-width columns (`table-layout: fixed`, `width: 130px`) wrap their content, so recheck those columns.
- **Chart labels**: value labels drawn inside bars get clipped when a bar is short. Move the label outside the bar, in dark text, when the bar is narrower than the label.
- **Badges/status pills**: one shared style, with color reserved for meaning (success/warning/danger/info).
- **Gaps**: grids and stacks use `gap` with spacing tokens. Remove stray margins that fight the system.
- **Empty, loading and error states**: give them the same visual weight across views.

Change markup and class names only where needed for structure. Keep `v-if`/`v-for`/bindings and every `@event` handler intact. When in doubt, change CSS, not template logic. Follow the project's comment conventions for any non-obvious change.

If the project requires a specialist subagent for `.vue` changes (for example a `vue-expert` agent named in `CLAUDE.md`), delegate the component work to it and pass along the brief, the user's design choices and the paths to this skill's reference files. If you already are that specialist, do the work directly.

### 6. Verify

Run through `references/qa-checklist.md`. At minimum:

1. `npm run build` (or the project's build) succeeds with no new warnings.
2. Start the dev server and visit **every** route at 1440px, 1024px and 390px widths. Use Playwright or browser tools if available and take screenshots. **Look at every screenshot you take.** A screenshot nobody viewed verifies nothing, and duplicated titles, orphaned cards and clipped labels only show up visually.
3. Run the scripted overflow check from `references/qa-checklist.md` on every route and width. It catches horizontal overflow that's easy to miss by eye.
4. Check the browser console for new errors. Separate pre-existing errors from new ones (compare against the original branch if unsure).
5. Exercise preserved behavior: each filter, each modal/dropdown, the language switcher, profile menu, sidebar collapse, and mobile drawer open/close.
6. Confirm the active nav state is correct on each route, including `/`.

Fix what you find before reporting. If something can't be verified (no browser tooling, for instance), say so explicitly.

Playwright MCP may refuse to write screenshots outside the project root. If so, save them under its allowed output directory (often `<project>/.cache/playwright-mcp/`), move them somewhere outside the repo, and delete the leftover `.cache/` unless it's gitignored, so no artifacts end up in a commit.

### 7. Report

Summarize for the user: files created and changed, the token system in brief, where each former header element went, the screenshots or routes verified, and any follow-ups you noticed but deliberately didn't do, such as pre-existing bugs. Don't commit unless asked.

## Design direction

Aim for calm, dense-but-breathable, content-first: think Linear, Vercel dashboard or Stripe dashboard. In practice:

- Neutral surfaces (white or near-white content, a very light gray app background or sidebar), with one accent color used sparingly for the active nav, primary buttons and focus rings.
- Hierarchy through size, weight and muted color rather than boxes and borders everywhere.
- A 14px base font size for app UI, a system font stack or Inter, and `-0.01em` to `-0.02em` letter-spacing on headings.
- Subtle motion only: 150-200ms ease on hover/background/width transitions, all disabled under `prefers-reduced-motion`.
- Dark mode only if the app already has it or the user asks. Tokens make it easy to add later.

## Things that commonly go wrong

- Root route `/` highlighted on every page (missing exact match).
- Sticky filter bar or table header still offset by the old top-nav height (`top: 64px`).
- Modals rendering *under* the mobile drawer or backdrop. Keep modal z-index above the drawer layer.
- The content column is now narrower (viewport minus sidebar), which exposes layouts that only fit before:
  - charts with fixed pixel widths: use `viewBox` and `width: 100%`
  - `repeat(2, 1fr)` grids: use `repeat(2, minmax(0, 1fr))`
  - `minmax(450px, 1fr)`: use `minmax(min(450px, 100%), 1fr)`
  - flex children with long content: add `min-width: 0`
  - legends that don't wrap
  - inputs with a fixed `min-width` or `width: 300px`: use `min(300px, 100%)`
- Old global `.nav-tabs`/`.top-nav` styles left behind as dead CSS. Delete them.
- Hard-coded English labels replacing i18n keys.
- `localStorage` access throwing in private mode. Wrap it in try/catch.
