# Foundations

Foundations define the raw vocabulary of the Florhema interface. Components are
assembled from these tokens; screens are assembled from components. Nothing below
the component layer may introduce a new color, size, radius or shadow.

---

## 1. Color system

### 1.1 Principles

1. **Neutral grayscale foundation.** The interface is built from pure neutral steps
   (chroma `0`). The only hue in the system is destructive red, reserved for risk.
2. **Semantic naming.** Tokens describe a role (`background`, `muted-foreground`,
   `border-focus`), never an appearance (`gray-100`, `dark-blue`).
3. **Paired foregrounds.** Every surface token has a foreground partner with a
   measured contrast ratio. Text is never placed on a surface by guesswork.
4. **Mode parity.** Light and dark define the same roles with the same meaning.
   A component cannot tell which mode it is in.
5. **Color is never the only signal.** Status also uses an icon, a label, or both.

### 1.2 Palette

Visual reference: [light palette](./assets/palette-light.svg) ·
[dark palette](./assets/palette-dark.svg).

Hex values are the sRGB equivalents of the OKLCH values in
`desktop/src/index.css`. Alpha-based borders are shown composited over
`--background`.

| Token | Light | Dark | Semantic purpose |
| --- | --- | --- | --- |
| `background` | `#ffffff` | `#0a0a0a` | Application canvas, page background |
| `foreground` | `#0a0a0a` | `#fafafa` | Default text, icons on canvas |
| `card` | `#ffffff` | `#171717` | Panels, cards, raised content surfaces |
| `card-foreground` | `#0a0a0a` | `#fafafa` | Text and icons on cards |
| `popover` | `#ffffff` | `#171717` | Menus, popovers, sheets, dialogs |
| `popover-foreground` | `#0a0a0a` | `#fafafa` | Text and icons on popovers |
| `primary` | `#171717` | `#e5e5e5` | Primary action fill, selected emphasis |
| `primary-foreground` | `#fafafa` | `#171717` | Text on primary surfaces |
| `secondary` | `#f5f5f5` | `#262626` | Secondary action fill, alternate surface |
| `secondary-foreground` | `#171717` | `#fafafa` | Text on secondary surfaces |
| `muted` | `#f5f5f5` | `#262626` | Subdued surfaces, toolbars, input tracks |
| `muted-foreground` | `#707070` | `#a1a1a1` | Secondary text, captions, placeholders |
| `accent` | `#f5f5f5` | `#262626` | Hover/selected menu rows, quiet emphasis |
| `accent-foreground` | `#171717` | `#fafafa` | Text on accent surfaces |
| `destructive` | `#e7000b` | `#ff6467` | Destructive actions, errors, risk |
| `destructive-foreground` | `#fafafa` | `#171717` | Text on solid destructive surfaces |
| `border` | `#e5e5e5` | `#232323` | Default hairline separation |
| `input` | `#e5e5e5` | `#2f2f2f` | Control borders (inputs, selects, toggles) |
| `ring` | `#737373` | `#737373` | Focus rings and focus borders |
| `border-subtle` | `#f5f5f5` | `#191919` | Group separation inside a surface |
| `border-strong` | `#d4d4d4` | `#3b3b3b` | Emphasized dividers, disabled outlines |
| `border-focus` | `#737373` | `#737373` | Semantic alias of `ring` for focus boundaries |
| `chart-1` | `#262626` | `#d4d4d4` | Primary data series |
| `chart-2` | `#404040` | `#a1a1a1` | Secondary series |
| `chart-3` | `#525252` | `#737373` | Tertiary series |
| `chart-4` | `#737373` | `#525252` | Quaternary series, fill only |
| `chart-5` | `#d4d4d4` | `#404040` | Lowest emphasis, fill only |
| `sidebar` | `#fafafa` | `#171717` | Sidebar surface |
| `sidebar-foreground` | `#0a0a0a` | `#fafafa` | Sidebar text and icons |
| `sidebar-primary` | `#171717` | `#e5e5e5` | Active sidebar emphasis |
| `sidebar-primary-foreground` | `#fafafa` | `#171717` | Text on sidebar primary |
| `sidebar-accent` | `#f5f5f5` | `#262626` | Sidebar hover and active row fill |
| `sidebar-accent-foreground` | `#171717` | `#fafafa` | Text on sidebar accent |
| `sidebar-border` | `#e5e5e5` | `#232323` | Sidebar edge and dividers |
| `sidebar-ring` | `#737373` | `#737373` | Focus ring inside the sidebar |

### 1.3 When to use which surface

| Surface | Token | Use for |
| --- | --- | --- |
| Canvas | `background` | The page itself, empty areas, scroll containers |
| Raised content | `card` + `ring-foreground/10` | Info panels, metric cards, list containers |
| Floating content | `popover` | Menus, popovers, dialogs, sheets, toasts |
| Quiet band | `muted` | Toolbars, table headers, footers, inline code blocks |
| Interactive row | `accent` | Hovered or selected menu/list rows |
| Sidebar chrome | `sidebar*` | Navigation rail only — never for main content |

**Rules**

- Never place `card` on `card` without a border or a tonal step; nested surfaces
  must differ by at least `border` or `muted/50`.
- Never use `primary` as a large page background. It is an action color.
- Never use `destructive` for decoration, marketing, or non-risk emphasis.
- Hover states use `muted` or `accent`; selected states use `accent` plus a weight
  or icon change, not color alone.

### 1.4 Accessible combinations

Measured with the WCAG 2.x contrast formula. Body text requires **4.5:1**;
large text (≥ 24 px, or ≥ 18.66 px bold) requires **3:1**; UI boundaries require
**3:1**. Ratios below are rounded to two decimals.

| Foreground on background | Light | Dark | AA normal text |
| --- | ---: | ---: | --- |
| `foreground` on `background` | 19.80 | 18.97 | Pass |
| `card-foreground` on `card` | 19.80 | 17.18 | Pass |
| `popover-foreground` on `popover` | 19.80 | 17.18 | Pass |
| `primary-foreground` on `primary` | 17.18 | 14.23 | Pass |
| `secondary-foreground` on `secondary` | 16.44 | 14.50 | Pass |
| `muted-foreground` on `background` | 4.95 | 7.66 | Pass |
| `muted-foreground` on `card` | 4.95 | 6.94 | Pass |
| `muted-foreground` on `muted` | 4.54 | 5.86 | Pass |
| `accent-foreground` on `accent` | 16.44 | 14.50 | Pass |
| `destructive` on `background` | 4.77 | 6.85 | Pass |
| `destructive` on `card` | 4.77 | 6.21 | Pass |
| `destructive-foreground` on `destructive` | 4.57 | 6.21 | Pass |
| `sidebar-foreground` on `sidebar` | 18.97 | 17.18 | Pass |
| `sidebar-primary-foreground` on `sidebar-primary` | 17.18 | 14.23 | Pass |
| `sidebar-accent-foreground` on `sidebar-accent` | 16.44 | 14.50 | Pass |
| `ring` on `background` (focus indicator) | 4.74 | 4.18 | Pass (≥ 3:1) |

**Approved pairings**

- Primary button: `bg-primary text-primary-foreground`
- Secondary button: `bg-secondary text-secondary-foreground`
- Destructive tint: `bg-destructive/10 text-destructive` (never `text-destructive`
  on `muted`; use a card or background surface).
- Muted copy: `text-muted-foreground` on `background`, `card` or `popover` only.
- Focus: `border-ring` + `ring-3 ring-ring/50` (the solid border is the measured
  indicator; the translucent halo is decorative).

**Never**

- `text-muted-foreground` on `primary` or `destructive`.
- `text-foreground/60` for body copy (fails AA; use `muted-foreground`).
- White text on `destructive` in dark mode — use `destructive-foreground`, which is
  dark in that mode by design.

### 1.5 Charts

`chart-1` is always the **primary series**, in both modes. The neutral ramp is
ordered by prominence, and inverted in dark mode so the strongest series stays
visible:

| Role | Light | Dark | Contrast vs canvas (light / dark) |
| --- | --- | --- | --- |
| `chart-1` primary series | `#262626` | `#d4d4d4` | 15.13 / 13.36 |
| `chart-2` secondary | `#404040` | `#a1a1a1` | 10.37 / 7.66 |
| `chart-3` tertiary | `#525252` | `#737373` | 7.81 / 4.18 |
| `chart-4` fill / low emphasis | `#737373` | `#525252` | 4.74 / 2.53 |
| `chart-5` background band | `#d4d4d4` | `#404040` | 1.48 / 1.91 |

Chart rules:

- Use `chart-1`…`chart-3` for lines, points and small marks. `chart-4`/`chart-5`
  are for fills, bands and stacked areas.
- Distinguish series by **marker shape or direct labels** as well as shade; do not
  rely on subtle gray differences alone.
- Grid lines use `border/50`; axes and labels use `muted-foreground` at `text-xs`.
- Tooltips use `popover` + `elevation-2`, never a new color.
- Never import a rainbow palette for a Florhema chart.

### 1.6 Non-text contrast findings

| Element | Ratio | Status | Mitigation |
| --- | ---: | --- | --- |
| `border` vs `background` (light) | 1.26 | Decorative only | Do not rely on it to identify controls; pair with a label and container |
| `input` border vs `background` (light) | 1.26 | Below 3:1 | Inputs are identified by label + placeholder + focus ring. Use `border-strong` when a control must stand alone |
| `border-strong` vs `background` (light) | 1.48 | Below 3:1 | Use for emphasis, not as the sole affordance |
| `ring` vs `background` | 4.74 / 4.18 | Pass | Focus is always visible in both modes |
| `chart-4/5` in dark | 2.53 / 1.91 | Fill only | Never use as a standalone line or icon in dark mode |

These are deliberate trade-offs inherited from the neutral shadcn geometry. The
system compensates with typography, spacing and focus treatment rather than heavy
borders.

### 1.7 Token adjustments vs. stock shadcn neutral

The palette is the shadcn/ui neutral family, with a small number of documented
corrections. Each correction stays inside the neutral ramp and has a single reason.

| Token | Stock | Florhema | Reason |
| --- | --- | --- | --- |
| `--font-sans` | Geist | Inter | Required product typeface |
| `--muted-foreground` (light) | `#737373` | `#707070` | 4.54:1 on `muted` so secondary copy passes AA there too |
| `--ring` (light) | `#a1a1a1` | `#737373` | Focus indicator reaches 4.74:1 instead of 2.58:1 |
| `--destructive-foreground` (dark) | `#fafafa` | `#171717` | White on red-400 measures 2.77:1; dark text measures 6.21:1 |
| `--sidebar-primary` (dark) | blue (`264°` hue) | neutral `#e5e5e5` | Removes the only off-palette hue |
| Chart ramp | light → dark | prominence-ordered, inverted in dark | Keeps `chart-1` the strongest series in both modes |
| Radius scale | computed from `--radius` | pinned 4/6/8/12/16 px | Matches the documented radius spec exactly |

If upstream shadcn changes these values, keep the Florhema correction unless the
contrast or neutrality reason no longer applies.

---

## 2. Typography

### 2.1 Families

| Role | Family | Fallbacks | Use |
| --- | --- | --- | --- |
| Sans (default) | Inter Variable | `ui-sans-serif, system-ui, sans-serif` | All UI text, headings, labels, data |
| Mono | JetBrains Mono Variable | `ui-monospace, SFMono-Regular, monospace` | Code, IDs, paths, shortcuts, technical values |

`text-rendering: optimizeLegibility` and `antialiased` are applied globally.
Never use a third typeface. Never fake weights or italicize UI labels.

### 2.2 Scale

Each token is a Tailwind `text-*` utility. Size, line height, weight and tracking
are applied together; do not override them individually.

| Token | Size | Line height | Weight | Tracking | Typical usage |
| --- | ---: | ---: | ---: | ---: | --- |
| `display-xl` | 56 px / 3.5 rem | 60 px (1.07) | 600 | −0.02 em | Onboarding hero, single empty-state headline |
| `display-lg` | 48 px / 3 rem | 52 px (1.08) | 600 | −0.02 em | Welcome screen, major moment |
| `display-md` | 40 px / 2.5 rem | 44 px (1.10) | 600 | −0.015 em | Large metric, first-run heading |
| `heading-xl` | 30 px / 1.875 rem | 36 px (1.20) | 600 | −0.01 em | Page title (`h1`) |
| `heading-lg` | 24 px / 1.5 rem | 32 px (1.33) | 600 | −0.01 em | Section title (`h2`) |
| `heading-md` | 20 px / 1.25 rem | 28 px (1.40) | 600 | −0.005 em | Subsection, dialog title at large size |
| `heading-sm` | 16 px / 1 rem | 24 px (1.50) | 600 | 0 | Card group title, panel header (`h3`) |
| `body-lg` | 16 px / 1 rem | 26 px (1.63) | 400 | 0 | Long-form reading, onboarding copy |
| `body-md` | 14 px / 0.875 rem | 22 px (1.57) | 400 | 0 | Default body and control text |
| `body-sm` | 13 px / 0.8125 rem | 20 px (1.54) | 400 | 0 | Dense tables, secondary descriptions |
| `label-lg` | 14 px / 0.875 rem | 20 px (1.43) | 500 | 0 | Buttons, tabs, form labels |
| `label-md` | 13 px / 0.8125 rem | 18 px (1.38) | 500 | 0 | Compact labels, toolbar text |
| `label-sm` | 12 px / 0.75 rem | 16 px (1.33) | 500 | 0 | Badges, metadata labels, table headers |
| `caption` | 12 px / 0.75 rem | 16 px (1.33) | 400 | 0 | Timestamps, footnotes, helper copy |
| `overline` | 11 px / 0.6875 rem | 16 px (1.45) | 600 | +0.08 em | Section eyebrow, used sparingly (uppercase) |
| `helper-text` | 12 px / 0.75 rem | 16 px (1.33) | 400 | 0 | Field descriptions and hints (with `FieldDescription`) |
| `code` | 13 px / 0.8125 rem | 20 px (1.54) | 400 | 0 | Inline code, IDs, keyboard values (`font-mono text-code`) |

### 2.3 Rules

- **One page title.** Use `heading-xl` once per screen. Sections use `heading-lg`,
  cards use `heading-sm`, and groups inside cards use `label-lg` or `label-md`.
- **Display sizes are rare.** They belong to onboarding and large empty states, not
  to list, detail or settings screens. Never use display type inside a card.
- **Sentence case everywhere**, including buttons, labels, menu items and dialog
  titles. `overline` is the only intentional uppercase style; use at most one per
  section.
- **Two weights only for text:** 400 (body) and 500 (labels) plus 600 for headings
  and overlines. Do not use 700+ in product UI.
- **Measure.** Prose containers cap at 65–75 characters (`max-w-prose`). Tables and
  forms may be wider.
- **Numbers.** Add `tabular-nums` to metric values, currency, durations and table
  columns so digits align. Use `font-mono` for identifiers, not for prose numbers.
- **Truncation.** Single-line UI text uses `truncate`; descriptions use
  `line-clamp-2`. Never truncate a page title without a tooltip.
- **Links** inherit the surrounding size and use `text-primary underline-offset-4`.
- **Code** uses `font-mono text-code`; inline code also gets
  `rounded-sm bg-muted px-1 py-0.5`.

### 2.4 Type specimen

```tsx
<h1 className="text-heading-xl">Projects</h1>
<p className="text-body-md text-muted-foreground">
  Manage every project in the workspace. Changes are saved automatically.
</p>
<dl className="grid grid-cols-[8rem_1fr] gap-x-4 gap-y-2 text-body-md">
  <dt className="text-muted-foreground">Project ID</dt>
  <dd className="font-mono text-code">prj_01HZX4M9</dd>
</dl>
```

---

## 3. Spacing

### 3.1 Scale

Base unit: **4 px**. Tailwind's `--spacing` is `0.25rem`, so the numeric utilities
match the scale exactly. Use `gap-*` for layout, never `space-x-*` / `space-y-*`.

| Token | Value | Rem | Tailwind | Use |
| --- | ---: | ---: | --- | --- |
| `space-0` | 0 px | 0 | `0` | Reset, flush edges |
| `space-1` | 4 px | 0.25 | `1` | Icon ↔ label, badge internals |
| `space-2` | 8 px | 0.5 | `2` | Field label ↔ control, compact stacks, menu padding |
| `space-3` | 12 px | 0.75 | `3` | Dense card padding, inline groups |
| `space-4` | 16 px | 1 | `4` | Default card padding, dialog padding, form rhythm |
| `space-5` | 20 px | 1.25 | `5` | Field groups, comfortable form spacing |
| `space-6` | 24 px | 1.5 | `6` | Section gap, page content padding |
| `space-8` | 32 px | 2 | `8` | Between page sections, page margins on wide screens |
| `space-10` | 40 px | 2.5 | `10` | Large section separation, empty-state breathing room |
| `space-12` | 48 px | 3 | `12` | Settings page section blocks |
| `space-16` | 64 px | 4 | `16` | Onboarding blocks, large empty states |
| `space-20` | 80 px | 5 | `20` | Rare; full-page vertical rhythm |
| `space-24` | 96 px | 6 | `24` | Hero/empty-state top offset only |

**Do not use** 6, 10, 14, 18 px or any value not on the scale. When a design feels
"almost right", move one full step.

### 3.2 Semantic spacing

| Context | Rule | Example |
| --- | --- | --- |
| Component internal padding | 4–8 px for compact controls, 12–16 px for containers | `px-2.5 py-2` (button), `p-4` (card) |
| Form field spacing | 8 px between label, control, description and error | `Field` uses `gap-2` |
| Between fields | 16 px; 20 px between groups | `FieldGroup` uses `gap-5`, nested fields `gap-4` |
| Button groups | 8 px between separate buttons; 0 with a shared border in `ButtonGroup` | `flex gap-2` |
| Card content | 16 px default, 12 px compact (`size="sm"`) | `Card` uses `--card-spacing` |
| Section spacing | 24 px inside a page, 32 px between major sections | `flex flex-col gap-6` / `gap-8` |
| Page margins | 24 px desktop, 32 px on wide windows, 16 px minimum | Content wrapper `px-6 py-6` |
| Sidebar navigation | 8 px inner padding, 4 px between items, 8 px between groups | Sidebar menu `gap-1`, group `p-2` |
| Dialog content | 16 px padding, 16 px between body blocks | `DialogContent p-4 gap-4` |
| Tables and lists | 8 px horizontal cell padding, 40 px header row | `TableHead h-10 px-2`, `TableCell p-2` |

### 3.3 Visual rhythm

- Stack related elements at `gap-2` or `gap-3`; separate groups at `gap-6`.
- Prefer a single vertical rhythm per panel: 8 → 16 → 24 → 32.
- Use dividers (`Separator`) instead of adding vertical space when items belong to
  one list.
- Optical adjustments are allowed only for icons (±1 px), never for text blocks.

---

## 4. Border radius

| Token | Value | Tailwind | Recommended usage |
| --- | ---: | --- | --- |
| `radius-none` | 0 px | `rounded-none` | Table cells, edge-to-edge bands, dividers |
| `radius-sm` | 4 px | `rounded-sm` | Badges inside dense UI, inline code, small media |
| `radius-md` | 6 px | `rounded-md` | Menu items, tabs, compact controls, sidebar rows |
| `radius-lg` | 8 px | `rounded-lg` | Buttons, inputs, selects, alerts, toggles |
| `radius-xl` | 12 px | `rounded-xl` | Cards, dialogs, sheets, command palette |
| `radius-2xl` | 16 px | `rounded-2xl` | Large panels, onboarding surfaces |
| `radius-full` | 9999 px | `rounded-full` | Pills, avatars, status dots, segmented toggles |

Rules:

- **Nesting:** inner radius = outer radius − padding. A 4 px padding inside a 12 px
  card uses an 8 px inner radius. Never let an inner corner exceed the outer one.
- **One radius per surface.** A card is fully `rounded-xl`; do not mix `rounded-lg`
  on its header with `rounded-xl` on its body.
- **Pills are reserved** for status badges, avatars and compact filters. Buttons are
  `rounded-lg`, not fully rounded.
- **No arbitrary radii** (`rounded-[7px]`). If a component needs one, the scale is
  missing a step — propose it.

---

## 5. Borders

| Token | Light value | Dark value | Utility | Use |
| --- | --- | --- | --- | --- |
| `border-subtle` | `#f5f5f5` | `rgba(255,255,255,.06)` | `border-border-subtle` | Separation inside one surface |
| `border-default` (`border`) | `#e5e5e5` | `rgba(255,255,255,.10)` | `border-border` | Default component and container border |
| `border-strong` | `#d4d4d4` | `rgba(255,255,255,.20)` | `border-border-strong` | Emphasized divider, disabled outline |
| `border-focus` | `#737373` | `#737373` | `border-border-focus` | Focus boundaries (same as `ring`) |

Rules:

- **Default width is 1 px.** Use 2 px only for focus or a selected state, never for
  decoration.
- **Borders are the primary separator.** Prefer `border-b` on headers and
  `border-t` on footers over shadows.
- **Do not double-border.** A card with a border should not also have a border on
  its header and footer; use `Separator` only between distinct regions.
- **Table borders:** horizontal row borders only (`border-b`), no vertical grid.
- **Focus:** `focus-visible:border-ring` plus `ring-3 ring-ring/50`. Never outline
  with a custom color.
- **Inputs** use `border-input`, not `border-border`, so controls remain
  distinguishable from containers.
- **Dark mode borders use alpha**, so they read correctly over `card` and
  `popover` surfaces. Never replace them with a solid dark hex.

---

## 6. Shadows and elevation

| Level | Token | Recipe | Use |
| --- | --- | --- | --- |
| 0 | — | none + `border` or `ring-foreground/10` | Canvas, cards at rest, table containers |
| 1 | `shadow-elevation-1` | `0 1px 2px rgb(0 0 0 / .04)` | Floating cards, dragged items, floating sidebar |
| 2 | `shadow-elevation-2` | `0 4px 12px -2px rgb(0 0 0 / .08), 0 2px 4px -2px rgb(0 0 0 / .04)` | Dropdowns, popovers, selects, tooltips with surface |
| 3 | `shadow-elevation-3` | `0 16px 40px -12px rgb(0 0 0 / .18), 0 4px 12px -4px rgb(0 0 0 / .08)` | Dialogs, alert dialogs, command palette, sheets |

Dark mode raises the alpha of the same recipes; the tokens handle it automatically.

Rules:

- **Never combine a strong border and a strong shadow** on the same surface.
  Choose one separation method.
- **Cards at rest stay flat.** A card gets elevation only when it floats or is
  draggable. This is why `Card` uses `ring-1 ring-foreground/10`.
- **No colored shadows.** Ever.
- **Stacking contract:** base content `z-0`, sticky headers `z-10` (sidebar),
  overlays `z-50`, toasts `z-[1000]`. Never invent intermediate values.

---

## 7. Icon system

**Library:** Lucide (`lucide-react`) only. Do not mix icon sets or draw custom
icons for UI actions.

### 7.1 Sizes

| Size | Tailwind | Use |
| --- | --- | --- |
| 12 px | `size-3` | Dense metadata, badge icons, status dots |
| 14 px | `size-3.5` | Compact controls, `sm` buttons, table actions |
| 16 px | `size-4` | Standard buttons, inputs, menu items, tabs |
| 20 px | `size-5` | Navigation rail, page-level actions |
| 24 px | `size-6` | Empty states, onboarding, prominent indicators |

### 7.2 Rules

- **Default stroke width is 2.** Keep Lucide's default. At 20–24 px, `strokeWidth={1.75}`
  may be used for large decorative icons only — never mix widths within one group.
- **Icons in components do not need size classes.** shadcn components size their
  icons through CSS (`[&_svg]:size-4`). Add a size only outside a component.
- **Icons in buttons** use `data-icon`:

  ```tsx
  <Button>
    <PlusIcon data-icon="inline-start" />
    New project
  </Button>
  ```

- **Icon-only buttons** require an accessible name and, when the meaning is not
  obvious, a tooltip. Minimum target is the control size (24–36 px desktop; 40 px
  on touch).
- **Decorative icons** are `aria-hidden`. Meaningful icons need a label or text.
- **Status icons** pair with text: `CircleCheckIcon` + "Saved",
  `TriangleAlertIcon` + "Needs review", `OctagonXIcon` + "Failed".
- **Color:** icons inherit `currentColor`. The only colored icon is a destructive
  status icon (`text-destructive`).

---

## 8. Motion

Motion confirms a change; it does not decorate one.

| Token | Value | Use |
| --- | --- | --- |
| `duration-100` | 100 ms | Hover, focus, color changes |
| `duration-150` | 150 ms | Popover/menu open, overlay fade |
| `duration-200` | 200 ms | Sidebar collapse, sheet slide, theme transition |
| `duration-300` | 300 ms | Toasts, larger composition changes |
| `ease-standard` | `cubic-bezier(0.2, 0, 0, 1)` | Default for transforms and opacity |
| `ease-decelerate` | `cubic-bezier(0, 0, 0, 1)` | Elements entering |
| `ease-accelerate` | `cubic-bezier(0.3, 0, 1, 1)` | Elements leaving |

Rules:

- Animate `opacity`, `transform` and `width` only. Avoid animating layout properties
  that trigger reflow across large trees.
- No springy or bouncy motion. No parallax. No looping animation except `Spinner`
  and `Skeleton`.
- Respect `prefers-reduced-motion`: remove non-essential transitions and keep
  loading indicators as static text plus a spinner.
- Hover transitions are 100 ms. Focus appears instantly (no transition on the ring).

---

## 9. Density and sizing

Florhema is desktop-first: compact controls, generous content spacing.

| Size | Height | Use |
| --- | ---: | --- |
| `xs` | 24 px | Dense inline actions, table row actions |
| `sm` | 28 px | Toolbars, secondary actions, compact fields |
| `default` | 32 px | Standard buttons, inputs, selects |
| `lg` | 36 px | Primary page actions, standalone forms |

| Pattern | Metric |
| --- | --- |
| Table header row | 40 px (`h-10`), `text-sm font-medium` |
| Table body row | 40–44 px content-dependent, `border-b` |
| Sidebar item | 32 px, `rounded-md`, 16 px icon |
| Sidebar width | 16 rem expanded; icon rail `3rem` |
| Menu/popover item | 28–32 px, 8 px horizontal inset |
| Dialog | 16 px padding, 12 px radius, 24 rem max width (`max-w-sm`) on `sm`+, full width minus 32 px below |
| Alert Dialog | 16 px padding, 20 rem max width (`max-w-xs`), 24 rem from `sm` |
| Toast | max width 24 rem, 16 px padding, bottom-right |
| Focus ring | 3 px translucent ring + 1 px solid border |

**Responsive rule:** below 768 px, the sidebar becomes a sheet, content padding
drops to 16 px, tables scroll horizontally inside their container, and action
labels may collapse to icons only when a tooltip is present. Never hide a primary
action on mobile; move it into a visible toolbar.

---

## 10. Visual reference sheets

Two sets of SVGs render the system without running the app. Use them in reviews
and as a quick visual regression baseline.

| Sheet | Contents |
| --- | --- |
| [Light palette](./assets/palette-light.svg) | Every semantic color token: swatch, name, HEX |
| [Dark palette](./assets/palette-dark.svg) | Same token set, dark theme values |
| [Light component showcase](./assets/showcase-light.svg) | Buttons, form controls, navigation, data display, feedback, overlays |
| [Dark component showcase](./assets/showcase-dark.svg) | Same showcase, dark theme |

The showcase is illustrative, not a spec: when an SVG and this documentation
disagree, the documentation and `desktop/src/index.css` win.
