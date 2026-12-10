# Design tokens

Put these on `:root` in the project's global stylesheet. Values are defaults for a neutral slate-based SaaS look. **Map the app's existing colors onto them first**: if the app already uses `#0f172a` for text and `#3b82f6` for links, those become `--color-text` and `--color-accent`, not something new.

## Mapping existing colors

1. Grep the styles for hex/rgb values and count occurrences: `grep -ohE '#[0-9a-fA-F]{3,8}\b' -r src | sort | uniq -c | sort -rn`.
2. Assign the most-used dark value to text, mid grays to muted text/borders, the most-used saturated color to accent, and red/green/amber to the status colors.
3. Replace raw values in the styles with `var(--token)` as you touch each file.

## Token sheet

```css
:root {
  /* Spacing: 4px base. Use only these. */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;

  /* Typography */
  --font-sans: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-mono: ui-monospace, SFMono-Regular, Menlo, monospace;
  --text-xs: 12px;
  --text-sm: 13px;
  --text-base: 14px;
  --text-md: 16px;
  --text-lg: 18px;
  --text-xl: 22px;
  --text-2xl: 28px;
  --weight-regular: 400;
  --weight-medium: 500;
  --weight-semibold: 600;
  --leading-tight: 1.25;
  --leading-normal: 1.5;

  /* Neutrals (slate) */
  --color-bg: #f8fafc;          /* app background */
  --color-surface: #ffffff;     /* cards, top bar */
  --color-surface-muted: #f1f5f9; /* hover rows, sidebar hover */
  --color-sidebar: #ffffff;     /* or #0f172a for a dark sidebar */
  --color-border: #e2e8f0;
  --color-border-strong: #cbd5e1;
  --color-text: #0f172a;
  --color-text-muted: #64748b;
  --color-text-subtle: #94a3b8;

  /* Accent */
  --color-accent: #2563eb;
  --color-accent-hover: #1d4ed8;
  --color-accent-soft: #eff6ff;  /* active nav background */
  --color-accent-text: #1d4ed8;  /* active nav text */
  --color-focus: rgba(37, 99, 235, 0.35);

  /* Status */
  --color-success: #16a34a;  --color-success-soft: #dcfce7;
  --color-warning: #ca8a04;  --color-warning-soft: #fef9c3;
  --color-danger:  #dc2626;  --color-danger-soft:  #fee2e2;
  --color-info:    #2563eb;  --color-info-soft:    #dbeafe;

  /* Shape and depth */
  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-full: 999px;
  --shadow-xs: 0 1px 2px rgba(15, 23, 42, 0.04);
  --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.06), 0 1px 2px rgba(15, 23, 42, 0.04);
  --shadow-lg: 0 10px 30px rgba(15, 23, 42, 0.12);

  /* Layout */
  --sidebar-width: 248px;
  --sidebar-width-collapsed: 68px;
  --topbar-height: 56px;
  --content-max-width: 1440px;
  --content-padding: var(--space-8);

  /* Layers: shell elements only. If existing modals/dropdowns use
     z-index 1000+, leave them alone; these just need to stay below. */
  --z-sticky: 10;
  --z-topbar: 11;    /* above a sticky filter bar */
  --z-sidebar: 40;
  --z-backdrop: 45;
  --z-drawer: 50;

  /* Motion */
  --ease: cubic-bezier(0.2, 0, 0, 1);
  --duration: 160ms;
}

@media (max-width: 768px) {
  :root { --content-padding: var(--space-4); }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { transition-duration: 0ms !important; animation-duration: 0ms !important; }
}
```

## Variants for the brief's taste decisions

Each one is a token override, so changing your mind later is a one-block edit.

**Dark sidebar.** Scope the tokens to the sidebar so the content area stays light:

```css
.sidebar {
  --color-sidebar: #0f172a;
  --sidebar-text: #94a3b8;
  --sidebar-text-hover: #f1f5f9;
  --sidebar-hover-bg: #1e293b;
  --sidebar-active-bg: rgba(99, 102, 241, 0.18);  /* accent at ~18% */
  --sidebar-active-text: #e0e7ff;
  --sidebar-border: #1e293b;
  --sidebar-muted: #64748b;                      /* group labels, subtitle */
  border-right: 0;
}
```

Then point the sidebar component's colors at these (`.nav-item { color: var(--sidebar-text) }`, etc.). Make the brand mark the accent color with white text, and keep the focus ring visible against the dark background (a lighter accent tint, such as `#a5b4fc`).

**Accent alternatives:**

| Accent | `--color-accent` | `-hover` | `-soft` | `-text` | `--color-focus` |
|---|---|---|---|---|---|
| Blue | `#2563eb` | `#1d4ed8` | `#eff6ff` | `#1d4ed8` | `rgba(37,99,235,.35)` |
| Indigo | `#4f46e5` | `#4338ca` | `#eef2ff` | `#4338ca` | `rgba(79,70,229,.35)` |
| Monochrome | `#0f172a` | `#1e293b` | `#f1f5f9` | `#0f172a` | `rgba(15,23,42,.3)` |

When you swap the accent, also hunt down hard-coded copies of the old accent in the views (primary buttons, links, active tabs, progress bars, focus states). Leave blue alone where it means "info" status, and leave chart series colors that encode data categories.

**Soft elevated cards** (instead of bordered near-flat):

```css
.card, .stat-card { border: 0; border-radius: 16px; box-shadow: 0 1px 2px rgba(15,23,42,.04), 0 8px 24px rgba(15,23,42,.06); }
```

## Base styles worth setting once

```css
html, body { margin: 0; }
body {
  font-family: var(--font-sans);
  font-size: var(--text-base);
  line-height: var(--leading-normal);
  color: var(--color-text);
  background: var(--color-bg);
  -webkit-font-smoothing: antialiased;
}
h1, h2, h3 { letter-spacing: -0.015em; line-height: var(--leading-tight); }
:focus-visible { outline: 2px solid var(--color-accent); outline-offset: 2px; }
.num, td.numeric { font-variant-numeric: tabular-nums; }
```

## Shared component patterns

```css
/* Block flow by default: title and description stack. Add flex only on a
   wrapper that also holds actions, e.g. <div class="page-header-row"><div>h2+p</div><div>actions</div></div> */
.page-header { margin-bottom: var(--space-6); }
.page-header-row { display: flex; align-items: flex-end; justify-content: space-between; gap: var(--space-4); flex-wrap: wrap; }
.page-header h2 { font-size: var(--text-xl); font-weight: var(--weight-semibold); margin: 0; }
.page-header p  { color: var(--color-text-muted); margin: var(--space-1) 0 0; }

.card { background: var(--color-surface); border: 1px solid var(--color-border); border-radius: var(--radius-lg); box-shadow: var(--shadow-xs); padding: var(--space-6); }
.card-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: var(--space-4); }
.card-title { font-size: var(--text-md); font-weight: var(--weight-semibold); margin: 0; }

.stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: var(--space-4); margin-bottom: var(--space-6); }
.stat-label { font-size: var(--text-sm); color: var(--color-text-muted); font-weight: var(--weight-medium); }
.stat-value { font-size: var(--text-2xl); font-weight: var(--weight-semibold); font-variant-numeric: tabular-nums; margin-top: var(--space-1); }

.badge { display: inline-flex; align-items: center; gap: var(--space-1); padding: 2px var(--space-2); border-radius: var(--radius-full); font-size: var(--text-xs); font-weight: var(--weight-medium); }
.badge.success { background: var(--color-success-soft); color: var(--color-success); }
.badge.warning { background: var(--color-warning-soft); color: var(--color-warning); }
.badge.danger  { background: var(--color-danger-soft);  color: var(--color-danger); }
.badge.info    { background: var(--color-info-soft);    color: var(--color-info); }

table { width: 100%; border-collapse: collapse; }
th { text-align: left; font-size: var(--text-xs); font-weight: var(--weight-medium); text-transform: uppercase; letter-spacing: 0.04em; color: var(--color-text-muted); padding: var(--space-3) var(--space-4); border-bottom: 1px solid var(--color-border); background: var(--color-surface); }
td { padding: var(--space-3) var(--space-4); border-bottom: 1px solid var(--color-border); }
tbody tr:hover { background: var(--color-surface-muted); }
```

Keep existing class names where views already use them (`.card`, `.stat-card`, `.badge.*`): restyling the shared class upgrades every view at once with no template churn.
