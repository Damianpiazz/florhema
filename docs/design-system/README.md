# Florhema Design System

**Version 1.0** · Desktop product UI · React + TypeScript + Tauri 2

Florhema is a desktop productivity application. Its design language is deliberately
quiet: a neutral grayscale foundation, one restrained type hierarchy, hairline
borders, and a compact control scale built for mouse and keyboard work. The system
follows shadcn/ui conventions and is implemented with Base UI primitives, Tailwind
CSS v4 tokens, and Lucide icons.

This folder is the **single source of truth** for how Florhema looks and behaves.
Application code should consume these rules, not invent new ones.

---

## 1. Scope

| In scope | Out of scope |
| --- | --- |
| Semantic color, type, spacing, radius, border, elevation and icon tokens | Marketing pages, landing pages and brand campaigns |
| Component usage rules for the installed shadcn/ui library | One-off illustrations, photography and icon design |
| Desktop layout patterns (shell, list, detail, form, dashboard) | Product copywriting and content strategy |
| Interaction states, keyboard behavior and accessibility rules | Backend, data and business logic |
| Token-to-Tailwind mapping and implementation examples | Third-party design tools |

The system describes **product UI**, not a website. Restraint is a feature.

---

## 2. Stack and source of truth

| Layer | Choice | Location |
| --- | --- | --- |
| Runtime | React 19 + TypeScript | `desktop/src` |
| Shell | Tauri 2 | `desktop/src-tauri` |
| Styling | Tailwind CSS v4 (`@theme`) | `desktop/src/index.css` |
| Components | shadcn/ui, style `base-nova`, base `base` | `desktop/src/components/ui` |
| Primitives | Base UI (`@base-ui/react`) | dependency |
| Icons | Lucide (`lucide-react`) | dependency |
| Sans typeface | Inter Variable | `@fontsource-variable/inter` |
| Mono typeface | JetBrains Mono Variable | `@fontsource-variable/jetbrains-mono` |
| Aliases | `@/components`, `@/components/ui`, `@/lib/utils`, `@/hooks` | `desktop/tsconfig.json`, `desktop/components.json` |

**Token definitions live in one file: `desktop/src/index.css`.**
Never create a second theme file, and never hardcode a color, radius or shadow in a
component. All examples in this documentation use the `@/` alias.

### Why these choices

- **Base UI** provides accessible popup, menu, select and dialog behavior without
  styling opinions. shadcn/ui supplies the visual contract on top.
- **Nova** is shadcn/ui's compact preset. Its 24–36 px control heights suit desktop
  density; Florhema keeps that geometry and pins the radius scale to its own spec.
- **Semantic tokens** make light and dark mode a value swap, not a component rewrite.
- **Inter** is legible at 12–14 px, which is where most desktop UI text lives.
- **JetBrains Mono** separates machine data (IDs, paths, shortcuts) from prose.

---

## 3. Design principles

| # | Principle | What it means in practice |
| --- | --- | --- |
| 1 | **Neutral by default** | Grayscale carries the interface. The only chromatic color is `destructive`, used exclusively to signal risk. |
| 2 | **Hierarchy through type and space** | Size, weight, and whitespace establish order. Avoid boxes inside boxes to create emphasis. |
| 3 | **Borders before shadows** | Use a 1 px `border` or `ring-foreground/10` for separation. Shadows are reserved for floating layers. |
| 4 | **One primary action** | A view or dialog has at most one `default` (primary) button. Everything else is `outline`, `secondary`, `ghost` or `link`. |
| 5 | **Semantic tokens only** | `bg-background`, `text-muted-foreground`, `border-border`. No `bg-gray-100`, no hex, no `dark:` color overrides. |
| 6 | **Compact but breathable** | Controls are 24–36 px tall; content blocks are separated by 16–24 px. Density never means cramped labels. |
| 7 | **Keyboard is a first-class input** | Every action is reachable by keyboard, focus is always visible, and shortcuts are displayed with `Kbd`. |
| 8 | **States are designed, not inherited** | Default, hover, focus, active, disabled, loading, invalid and empty states are specified for every interactive component. |

### The three-token rule

Every visual decision must resolve to one of:

1. a **semantic token** (`--background`, `--muted-foreground`, `--radius-lg`), or
2. a **semantic utility** (`bg-card`, `text-caption`, `shadow-elevation-2`), or
3. a **documented scale step** (`gap-3`, `size-4`, `h-8`).

If a value is not on a scale, the design is missing a token — fix the system, not
the component.

---

## 4. Architecture

```text
Primitive values            Semantic tokens              Components
───────────────             ───────────────              ──────────
oklch neutral steps   ──►   --background          ──►    <Button variant="outline">
4px spacing grid      ──►   --muted-foreground           <Field><Input /></Field>
4px radius steps      ──►   --radius-lg                  <Table /> + <Pagination />
3 elevation recipes   ──►   --elevation-2
```

Three layers, each with a job:

1. **Primitives** — raw neutral steps, spacing integers, radius lengths. Never used
   directly in components.
2. **Semantic roles** — what a surface or text color *means*: background, card,
   muted, primary, destructive, border, ring.
3. **Component patterns** — shadcn/ui components compose semantic roles. A component
   that needs a new color is a signal that a semantic role is missing.

Light and dark themes define the same roles with the same meaning. A component can
never depend on a mode-specific value.

---

## 5. Getting started

The global stylesheet is already imported by `desktop/src/main.tsx`:

```tsx
import "./index.css"
```

### Using tokens

```tsx
// Surfaces and text
<div className="bg-background text-foreground">
  <div className="bg-card text-card-foreground ring-1 ring-foreground/10">
    <p className="text-body-md text-muted-foreground">Supporting copy</p>
  </div>
</div>

// Type scale
<h1 className="text-heading-xl text-foreground">Projects</h1>
<p className="text-body-md">Body copy uses the 14 px default.</p>
<code className="font-mono text-code">job_01HZX4</code>

// Spacing, radius, elevation
<div className="flex flex-col gap-4 rounded-xl p-4 shadow-elevation-1" />
```

### Theme switching

Dark mode is class-based. Toggle `.dark` on the root element:

```tsx
document.documentElement.classList.toggle("dark")
```

Persist the preference (Tauri store or `localStorage`) and apply it before first
paint to avoid a flash. The semantic tokens swap automatically; never branch on
theme inside a component.

### Fonts

```css
@import "@fontsource-variable/inter";
@import "@fontsource-variable/jetbrains-mono";
```

`font-sans` is applied globally to `html`. Use `font-mono` only for code, IDs,
paths, technical values and keyboard shortcuts. Do not introduce another typeface.

### Conditional classes

Use `cn()` for conditional classes. It is re-exported from `@/lib/utils`.

```tsx
import { cn } from "@/lib/utils"

<div className={cn("rounded-lg border p-3", isActive && "bg-muted")} />
```

---

## 6. Documentation map

| Document | Contents |
| --- | --- |
| [Foundations](./foundations.md) | Color roles, palette, typography, spacing, radius, borders, elevation, icons, motion |
| [Actions](./components/actions.md) | Button, Button Group, Toggle, Toggle Group, Dropdown Menu, Context Menu |
| [Forms](./components/forms.md) | Input, Textarea, Input Group, Input OTP, Select, Native Select, Checkbox, Radio Group, Switch, Slider, Combobox, Label, Field, Fieldset |
| [Navigation](./components/navigation.md) | Sidebar, Navigation Menu, Tabs, Breadcrumb, Pagination, Menubar, Command, Command Dialog |
| [Data display](./components/data-display.md) | Card, Table, Data Table, Badge, Avatar, Avatar Group, Separator, Skeleton, Progress, Spinner, Kbd, Empty, Item, Scroll Area, Aspect Ratio |
| [Feedback](./components/feedback.md) | Alert, Toast, Progress, Skeleton, Spinner |
| [Overlays](./components/overlays.md) | Dialog, Alert Dialog, Sheet, Drawer, Popover, Tooltip, Hover Card, Dropdown Menu, Context Menu |
| [Layout and advanced](./components/layout-advanced.md) | Accordion, Collapsible, Resizable, Calendar, Date Picker, Carousel, Chart, Command Palette |
| [Conversational](./components/conversational.md) | Message, Bubble, Message Scroller, Attachment, Code Block, Marker, Trace, Questionnaire |
| [Patterns](./patterns.md) | Usage decision matrix, compositions, application layouts, interaction states, accessibility, do's and don'ts |

Reference sheets: [Light palette](./assets/palette-light.svg) ·
[Dark palette](./assets/palette-dark.svg) · [Light component showcase](./assets/showcase-light.svg) ·
[Dark component showcase](./assets/showcase-dark.svg).

---

## 7. Rules of contribution

1. **Add a token before adding a value.** New visual needs go through
   `index.css`, not a component-level hex or arbitrary class.
2. **Do not restyle shadcn components with `className` colors.** Use variants.
   Layout classes (`gap-*`, `w-*`, `grid`) are fine.
3. **Do not fork a component for one screen.** Compose it. If the pattern repeats
   three times, add a local pattern component that still uses the primitives.
4. **Do not mix icon libraries.** Lucide only, with the sizes in
   [Foundations §7](./foundations.md#7-icon-system).
5. **Do not create new radii, shadows, or type sizes.** Use the scales.
6. **Every interactive element needs:** hover, focus-visible, active, disabled, and
   (where relevant) loading and invalid states.
7. **Every overlay needs a title.** Use `sr-only` when the title is not visual.
8. **Test both themes and 200% zoom** before shipping a screen.

### What to do when the system is missing something

| Need | Action |
| --- | --- |
| A new semantic meaning (e.g. warning surface) | Propose a token with light/dark values, contrast checks, and usage rules. Do not improvise a color in a component. |
| A new component variant used once | Compose existing variants first. If genuinely needed, extend the `cva` definition in the component file. |
| A one-off marketing treatment | Out of scope for this system. |

---

## 8. Quality bar

A Florhema screen is ready when:

- [ ] It uses only semantic color tokens and scale values.
- [ ] It renders correctly in light and dark mode.
- [ ] All text passes WCAG AA contrast against its actual surface.
- [ ] Keyboard navigation reaches every action, and focus is visible.
- [ ] Labels, errors and helper text are associated with their controls.
- [ ] Empty, loading and error states exist.
- [ ] Exactly one primary action is visible per view or modal.
- [ ] Long content truncates or wraps instead of breaking the layout.
- [ ] No component ships with a hardcoded radius, shadow or color.

---

**Maintainer:** Florhema product design · **Last reviewed:** December 2026
