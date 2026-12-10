# QA checklist

Run this before reporting the redesign as done. Report any item you could not check.

## Build and runtime
- [ ] Production build succeeds (`npm run build` or equivalent) with no new warnings.
- [ ] Dev server starts. No new errors in the browser console on any route.
- [ ] No new dependencies were added (or the user approved them).

## Navigation
- [ ] Every routed page appears in the sidebar, in a sensible order, and nothing appears that isn't routed.
- [ ] The active state is correct on every route, and `/` is active only on `/`.
- [ ] Labels use the same i18n keys as before. Switching language updates the sidebar and top-bar title.
- [ ] Collapse toggle works, persists across reload, and the collapsed rail shows tooltips (title) for each icon.
- [ ] At 390px wide, the hamburger opens the drawer, and the backdrop click, Escape and route change each close it.
- [ ] Keyboard: Tab reaches every nav item with a visible focus ring, and Enter navigates.

## Preserved behavior
- [ ] Every control from the old header still exists and works (language switcher, profile menu and its items, notifications, etc.).
- [ ] Global filters still change the data on each page that uses them.
- [ ] Modals and dropdowns open above the top bar, the sidebar and the mobile drawer.
- [ ] No `v-if`, `v-for`, `@event` or data-loading logic was removed or altered unintentionally (review the diff of the template sections).

## Visual consistency
- [ ] Spacing, radius, shadow and color values in changed styles come from tokens. Spot-check with `grep -nE '[0-9]+px' ` on the changed files and justify the stragglers (1px borders and icon sizes are fine).
- [ ] Every view uses the same page-header pattern and card style.
- [ ] Tables: aligned headers, right-aligned tabular numbers, consistent row height.
- [ ] Charts fit the content column at 1024px with no horizontal page scroll (the scripted overflow check below is clean on every route and width).
- [ ] No orphaned card alone on a row in KPI or stat grids, at any width.
- [ ] Chart value labels are fully readable, including on the shortest bars.
- [ ] The top bar shows a breadcrumb, and no page shows its name twice as a heading.
- [ ] Every screenshot listed in the report was actually viewed.
- [ ] Old nav CSS (`.top-nav`, `.nav-tabs`, etc.) has been deleted, not just left unused.
- [ ] No emojis were introduced (or whatever the project's rules forbid).

## Scripted overflow check

Run this in the page (for example with Playwright's evaluate) on every route at each width. Anything listed is pushing the page sideways. Elements inside a container that scrolls on purpose, like a wide table in an `overflow-x: auto` wrapper, are skipped.

```js
(() => {
  const vw = document.documentElement.clientWidth
  const pageOverflow = document.documentElement.scrollWidth - vw
  const scrollsX = (el) => { for (let p = el.parentElement; p; p = p.parentElement) { const o = getComputedStyle(p).overflowX; if (o === 'auto' || o === 'scroll' || o === 'hidden') return true } return false }
  const offenders = [...document.querySelectorAll('body *')]
    .filter(el => el.getBoundingClientRect().right > vw + 1 && !scrollsX(el))
    .slice(0, 15)
    .map(el => `${el.tagName.toLowerCase()}${el.className && typeof el.className === 'string' ? '.' + el.className.trim().split(/\s+/).join('.') : ''} right=${Math.round(el.getBoundingClientRect().right)}`)
  return { vw, pageOverflow, offenders }
})()
```

A pass is `pageOverflow: 0` with no offenders. The drawer sitting off-canvas at `translateX(-100%)` is to the left of the viewport, so it doesn't count.

## Widths to screenshot
- 1440px (desktop, expanded)
- 1440px (desktop, collapsed)
- 1024px (small laptop)
- 390px (phone, drawer closed and open)
