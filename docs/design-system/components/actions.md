# Actions

Components that **initiate** something: a command, a mode change, a selection, or a
menu of related commands. Actions are the primary way users move through Florhema, so
their emphasis, ordering and feedback rules are strict.

> Files: `desktop/src/components/ui/{button,button-group,toggle,toggle-group,dropdown-menu,context-menu}.tsx`
> Tokens: [Foundations](../foundations.md) · Patterns: [Composition recipes](../patterns.md#3-composition-recipes)

---

## 1. Action hierarchy

| Emphasis | Component | Use for |
| --- | --- | --- |
| Primary | `<Button>` (default) | The single most likely next step: Save, Create, Run, Apply |
| Secondary | `<Button variant="secondary">` | A valid alternative that is not the default |
| Tertiary | `<Button variant="outline">` | Neutral actions beside a primary: Cancel, Export, Filter |
| Quiet | `<Button variant="ghost">` | Toolbar and row actions, icon buttons, low-emphasis navigation |
| Text | `<Button variant="link">` | Inline navigation between related views |
| Risk | `<Button variant="destructive">` | Delete, revoke, reset — always inside a confirmation flow |
| Toggle | `<Toggle>` / `<ToggleGroup>` | A mode that stays on: Bold, Grid/List, Filter chip |
| Menu | `<DropdownMenu>` / `<ContextMenu>` | More than two related commands, or commands that do not fit |

**Rule:** a view, dialog, sheet or card footer has **at most one** primary button.
Everything competing with it is `outline`, `secondary`, `ghost` or `link`.

---

## 2. Component index

| Component | One-line purpose |
| --- | --- |
| [Button](#21-button) | Trigger an action |
| [Button Group](#22-button-group) | Visually join related buttons or an input with actions |
| [Toggle](#23-toggle) | A single on/off control for a mode |
| [Toggle Group](#24-toggle-group) | A set of mutually related toggles (single or multi-select) |
| [Dropdown Menu](#25-dropdown-menu) | A list of commands opened from a trigger |
| [Context Menu](#26-context-menu) | The same commands, opened at the pointer |

---

## 2.1 Button

**Purpose.** The canonical action trigger. One component, six visual variants, eight
sizes, full keyboard and disabled support.

**Use when**
- The user is committing a change, opening a flow, or navigating to a sibling view.
- An icon-only control needs an accessible name (`aria-label` or `sr-only` text).

**Don't use when**
- The action is really navigation inside a page — use `Tabs`, `Breadcrumb` or a link.
- You need a persistent mode — use `Toggle`.
- There are more than three related actions — use a `DropdownMenu`.
- You need a destructive confirmation — the confirm button lives in `AlertDialogAction`.

### Variants

| Variant | Appearance | Semantic role | Typical use |
| --- | --- | --- | --- |
| `default` | Solid `primary` on `primary-foreground` | Primary | Save, Create, Run |
| `secondary` | Solid `secondary` | Alternative | "Save as draft", secondary choice |
| `outline` | Transparent, `border-border` | Neutral | Cancel, Export, Filter |
| `ghost` | Transparent; `muted` on hover | Quiet | Toolbars, row actions, close |
| `destructive` | Tinted `destructive/10` with destructive text | Risk | Delete, revoke, reset |
| `link` | Primary-colored text, underline on hover | Inline | "View all", "Learn more" |

`destructive` is intentionally a **tinted** treatment, not a solid red block. It signals
risk without becoming the loudest thing on a quiet grayscale screen. In a confirmation
dialog, the destructive action still uses `AlertDialogAction` with the destructive
variant and the cancel action keeps `outline`.

### Sizes

| Size | Height | Padding | Text | Use |
| --- | --- | --- | --- | --- |
| `xs` | 24 px (`h-6`) | `px-2` | 12 px | Dense toolbars, table row actions |
| `sm` | 28 px (`h-7`) | `px-2.5` | 13 px | Compact forms, popovers |
| `default` | 32 px (`h-8`) | `px-2.5` | 14 px | Default everywhere |
| `lg` | 36 px (`h-9`) | `px-2.5` | 14 px | Page-level primary action |
| `icon-xs` | 24 × 24 | — | — | Inline clear, stepper |
| `icon-sm` | 28 × 28 | — | — | Dialog close, row overflow |
| `icon` | 32 × 32 | — | — | Toolbar icon button |
| `icon-lg` | 36 × 36 | — | — | Prominent icon action |

Rules:
- Do not mix sizes in one action row. A footer uses one size.
- Icon-only buttons **require** `aria-label`; decorative icons inside a labeled button are
  `aria-hidden`.
- An icon inside a button is 16 px by default, 12 px at `xs`, 14 px at `sm`. Do not set
  icon sizes manually unless the icon is decorative.

### States

| State | Visual | Notes |
| --- | --- | --- |
| Default | Per variant | — |
| Hover | Variant-specific tint (`primary/80`, `muted`, `destructive/20`) | Never remove the hover state |
| Focus-visible | `ring-3` in `ring-ring/50` + `border-ring` | Keyboard focus only |
| Active/pressed | 1 px downward translate | Except triggers with popups |
| Expanded | `aria-expanded` → `muted` background for `outline`/`ghost` | Menu triggers |
| Disabled | 50% opacity, pointer events off | Pair with a tooltip explaining why |
| Invalid | `aria-invalid` → destructive border + ring | Only for submit-like buttons in validated forms |
| Loading | `<Spinner />` + `disabled`, label unchanged | No `isLoading` prop exists |

```tsx
// Loading: keep the label, replace the leading icon
<Button disabled>
  <Spinner data-icon="inline-start" />
  Saving…
</Button>
```

**Do not** create a spinner-only button without a label — the label is the accessible
name, and a spinning icon cannot explain what is happening.

### Accessibility

- Renders a real `<button>`; use `render={<a />}` only for genuine links.
- Minimum target: 24 × 24 px (`icon-xs`); 28 px+ preferred for pointer-heavy toolbars.
- Focus ring is never removed; `focus-visible` only.
- Disabled buttons are not focusable and are skipped by screen readers. If the user needs
  to know *why*, keep the button enabled, validate on click, and show a `FieldError` or
  `Alert`.
- Destructive actions need an explicit verb ("Delete project"), never "OK".

### Related

`Toggle` (persistent mode) · `DropdownMenu` (many actions) · `AlertDialog` (confirmation) ·
`Spinner` (loading) · `Kbd` (shortcut hint).

### Composition

```tsx
// Page header: one primary + quiet neighbors
<div className="flex items-center gap-2">
  <Button variant="outline" size="sm">Export</Button>
  <Button size="sm">New project</Button>
</div>

// Dialog footer
<DialogFooter>
  <DialogClose render={<Button variant="outline" />}>Cancel</DialogClose>
  <Button>Save changes</Button>
</DialogFooter>

// Icon button with tooltip and shortcut
<Tooltip>
  <TooltipTrigger render={<Button variant="ghost" size="icon-sm" aria-label="Search" />}>
    <SearchIcon />
  </TooltipTrigger>
  <TooltipContent>
    Search <Kbd>⌘K</Kbd>
  </TooltipContent>
</Tooltip>
```

---

## 2.2 Button Group

**Purpose.** Join two or more controls into one visual unit — a split action, a
segmented set of buttons, or an input with attached actions.

**Use when**
- Buttons operate on the same object and should read as one control.
- You need a primary action plus an adjacent menu ("Save" + "More save options").
- An input needs an attached unit or action (search field + submit).

**Don't use when**
- The actions are unrelated — separate buttons with `gap-2`.
- You need a mode selector — use `ToggleGroup` (it carries pressed semantics).

### API

| Part | Purpose |
| --- | --- |
| `ButtonGroup` | `role="group"`, joins children, removes inner radii and shared borders |
| `ButtonGroupText` | Static label or value inside the group (uses `render` for custom tags) |
| `ButtonGroupSeparator` | Vertical/horizontal divider between segments |

`orientation` is `horizontal` (default) or `vertical`. Child buttons keep their own
variant and size; the group only manages geometry.

### Sizes and states

The group has no size of its own — it inherits from the buttons. Use one size for all
children. Focus is lifted above neighbors (`z-10`) so the ring is never clipped. A
disabled child is disabled individually; there is no group-level disabled state.

### Accessibility

- The group is announced as a group; give it an accessible name when the purpose is not
  obvious (`aria-label="Text formatting"`).
- Button Group is for **actions**, not selection state. If the buttons toggle something,
  use `ToggleGroup` so `aria-pressed` is exposed.
- Keyboard order follows DOM order; arrow-key navigation is not implied.

### Composition

```tsx
<ButtonGroup>
  <Button variant="outline">Accept</Button>
  <ButtonGroupSeparator />
  <Button variant="outline">Decline</Button>
</ButtonGroup>

<ButtonGroup>
  <Button>Save</Button>
  <DropdownMenu>
    <DropdownMenuTrigger render={<Button size="icon" aria-label="More save options" />}>
      <ChevronDownIcon />
    </DropdownMenuTrigger>
    <DropdownMenuContent align="end">
      <DropdownMenuItem>Save as draft</DropdownMenuItem>
      <DropdownMenuItem>Save and close</DropdownMenuItem>
    </DropdownMenuContent>
  </DropdownMenu>
</ButtonGroup>
```

---

## 2.3 Toggle

**Purpose.** A two-state control for a **mode** that persists while the user keeps it on:
bold text, grid view, a filter that stays applied.

**Use when**
- The state is a mode, not a one-off command.
- The control can show its state with `aria-pressed`.

**Don't use when**
- The action happens once and is done — use `Button`.
- The state is a setting with a label and description — use `Switch`.
- Only one option in a set may be active — use `ToggleGroup` (single) or `RadioGroup`.

### Variants and sizes

| Variant | Appearance | Use |
| --- | --- | --- |
| `default` | Transparent, `muted` when pressed | Toolbars, icon toggles |
| `outline` | `border-input`, `muted` when pressed | Standalone toggles next to other controls |

| Size | Height | Min width |
| --- | --- | --- |
| `sm` | 28 px | 28 px |
| `default` | 32 px | 32 px |
| `lg` | 36 px | 36 px |

### States

| State | Visual |
| --- | --- |
| Off | Transparent (or outlined) |
| On | `data-state=on` / `aria-pressed` → `bg-muted`, text `foreground` |
| Hover | `bg-muted` |
| Focus-visible | `ring-3` + `border-ring` |
| Disabled | 50% opacity, no pointer events |
| Invalid | Destructive ring (rare; only in validated toolbars) |

Use the uncontrolled form (`defaultPressed`) for local UI state and the controlled form
(`pressed` + `onPressedChange`) when the state lives in app state.

### Accessibility

- `aria-pressed` is the state contract — never encode state with color alone.
- Icon-only toggles need `aria-label`; visible text plus icon is preferred.
- Minimum 28 × 28 px target.
- Announce the effect, not the appearance: "Show archived items", not "Archive icon".

### Composition

```tsx
<Toggle variant="outline" aria-label="Toggle bold" defaultPressed>
  <BoldIcon />
</Toggle>
```

---

## 2.4 Toggle Group

**Purpose.** A set of related toggles that behave as one control: text alignment,
view mode, or a multi-select filter row.

**Use when**
- Options are peers and the user picks one (single) or several (multiple).
- The set is small — 2 to 5 options — and each option is a short label or icon.
- A segmented control is the right affordance (`spacing={0}`).

**Don't use when**
- The options are navigation between pages — use `Tabs`.
- The list is long or needs scrolling — use `Select` or `Combobox`.
- Choosing one option changes the meaning of the whole form — use `RadioGroup`.

### API and variants

| Prop | Values | Effect |
| --- | --- | --- |
| `variant` | `default`, `outline` | Inherited by every item |
| `size` | `sm`, `default`, `lg` | Inherited by every item |
| `spacing` | number, default `2` | Gap in 4 px units; `0` produces a segmented control |
| `orientation` | `horizontal`, `vertical` | Layout and arrow-key axis |
| `multiple` | boolean | Allows more than one pressed item |
| `value` / `defaultValue` | `string[]` | Always an array, even in single mode |
| `onValueChange` | `(value: string[]) => void` | Controlled change handler |

`ToggleGroupItem` reads variant and size from context; you rarely set them per item.

### States

Same state model as `Toggle`, plus group-level focus management: arrow keys move
between items, and the focus ring is raised (`z-10`) so adjacent borders do not clip it.
With `spacing={0}`, only the first and last items keep outer radii.

### Accessibility

- The group is a single tab stop; arrow keys move within it.
- In single mode, exactly one item must be pressed. Do not allow an empty selection unless
  "none" is a meaningful state — and then say so in the label.
- Icon-only items need `aria-label` per item.
- Keep labels parallel: "Left / Center / Right", not "Left / Centered / Right align".

### Composition

```tsx
// Segmented view switch
<ToggleGroup defaultValue={["list"]} spacing={0} variant="outline" aria-label="View mode">
  <ToggleGroupItem value="list" aria-label="List view"><ListIcon /></ToggleGroupItem>
  <ToggleGroupItem value="grid" aria-label="Grid view"><GridIcon /></ToggleGroupItem>
</ToggleGroup>

// Multi-select filter row
<ToggleGroup multiple defaultValue={["open"]} aria-label="Filter by status">
  <ToggleGroupItem value="open">Open</ToggleGroupItem>
  <ToggleGroupItem value="closed">Closed</ToggleGroupItem>
</ToggleGroup>
```

---

## 2.5 Dropdown Menu

**Purpose.** A list of commands or options opened from a trigger. It keeps secondary
actions out of the main surface without hiding them.

**Use when**
- There are three or more related actions for one object.
- A toolbar is too dense to show every command.
- The trigger is a button, an overflow icon, or a row action.

**Don't use when**
- There is one action — show a `Button`.
- The content is navigation, not commands — use `NavigationMenu` or a `Sidebar`.
- The content is a form or a rich panel — use `Popover` or `Dialog`.
- The menu would contain more than ~12 items without grouping — restructure the IA.

### Parts

`DropdownMenu` · `DropdownMenuTrigger` · `DropdownMenuContent` · `DropdownMenuItem` ·
`DropdownMenuCheckboxItem` · `DropdownMenuRadioGroup` · `DropdownMenuRadioItem` ·
`DropdownMenuLabel` · `DropdownMenuSeparator` · `DropdownMenuShortcut` ·
`DropdownMenuGroup` · `DropdownMenuSub` · `DropdownMenuSubTrigger` ·
`DropdownMenuSubContent` · `DropdownMenuPortal`.

### Variants and sizes

- Items: `default` and `destructive`.
- Content: one size (min width 128 px, padding 4 px, radius `lg`). Width follows the
  trigger via `--anchor-width`; use `className="w-56"` when the trigger is an icon.
- `align` defaults to `start`; use `align="end"` for row overflow menus.
- No size scale — menus are density-fixed by design.

### States

| State | Visual |
| --- | --- |
| Closed | Hidden |
| Open | Popover surface, `shadow-md`, `ring-foreground/10` |
| Item hover/focus | `bg-accent`, `text-accent-foreground` |
| Item disabled | 50% opacity, not focusable |
| Checked item | Check indicator at the right edge |
| Destructive item | Destructive text; destructive tint on focus |
| Submenu open | Sub-trigger keeps the accent background |

Highlight follows both pointer and keyboard; there is exactly **one** highlighted item.

### Accessibility

- Trigger must be a button with `aria-haspopup="menu"` and `aria-expanded` (provided).
- Keyboard: `Enter`/`Space` opens, `ArrowDown`/`ArrowUp` move, `Enter` activates,
  `Escape` closes and returns focus to the trigger, `ArrowRight` opens a submenu.
- Typeahead jumps to matching items.
- Every item needs a text label. Icons are decorative and `aria-hidden`.
- Shortcuts are hints; the same command must remain reachable without them.
- Destructive items go last, after a separator, and should still confirm.

### Composition

```tsx
<DropdownMenu>
  <DropdownMenuTrigger render={<Button variant="ghost" size="icon-sm" aria-label="Project actions" />}>
    <MoreHorizontalIcon />
  </DropdownMenuTrigger>
  <DropdownMenuContent align="end" className="w-48">
    <DropdownMenuLabel>Project</DropdownMenuLabel>
    <DropdownMenuItem>
      Rename <DropdownMenuShortcut>F2</DropdownMenuShortcut>
    </DropdownMenuItem>
    <DropdownMenuItem>
      Duplicate <DropdownMenuShortcut>⌘D</DropdownMenuShortcut>
    </DropdownMenuItem>
    <DropdownMenuSeparator />
    <DropdownMenuItem variant="destructive">
      Delete… <DropdownMenuShortcut>⌫</DropdownMenuShortcut>
    </DropdownMenuItem>
  </DropdownMenuContent>
</DropdownMenu>
```

---

## 2.6 Context Menu

**Purpose.** The same command model as Dropdown Menu, opened by right-clicking an object.
It shortens the path to actions on a specific row, card or canvas item.

**Use when**
- A row or canvas object has object-specific actions.
- Power users expect right-click (lists, tables, trees, canvas).
- The same actions are also available in a visible menu or toolbar.

**Don't use when**
- The action is not object-specific.
- The context menu would be the **only** way to reach a critical action — keyboard and
  touch users must have another path.
- The target is a text field where right-click means "paste".

### Parts and variants

`ContextMenu` · `ContextMenuTrigger` · `ContextMenuContent` · `ContextMenuItem` ·
`ContextMenuCheckboxItem` · `ContextMenuRadioGroup` · `ContextMenuRadioItem` ·
`ContextMenuLabel` · `ContextMenuSeparator` · `ContextMenuShortcut` ·
`ContextMenuGroup` · `ContextMenuSub` · `ContextMenuSubTrigger` ·
`ContextMenuSubContent` · `ContextMenuPortal`.

Items support `default` and `destructive`; content min width is 144 px.

### States

Identical to Dropdown Menu. The trigger itself has no hover state — it is the underlying
object. On open, the object should show a selection or focus treatment so the user knows
which item the menu belongs to.

### Accessibility

- Keyboard equivalent: `Shift+F10` or the Menu key opens the menu at the focused object.
- The trigger must be focusable; a `<tr>` or `<div>` needs `tabIndex={0}` and a role.
- `Escape` closes and returns focus to the object.
- Do not rely on right-click alone; mirror critical commands in a toolbar or overflow menu.

### Composition

```tsx
<ContextMenu>
  <ContextMenuTrigger render={<TableRow tabIndex={0} />}>
    {/* row cells */}
  </ContextMenuTrigger>
  <ContextMenuContent>
    <ContextMenuItem>Open</ContextMenuItem>
    <ContextMenuItem>Rename</ContextMenuItem>
    <ContextMenuSeparator />
    <ContextMenuItem variant="destructive">Delete…</ContextMenuItem>
  </ContextMenuContent>
</ContextMenu>
```

> Base UI uses `render={<TableRow />}`; there is no `asChild` prop.

---

## 3. Rules for this category

1. **One primary per view.** If two actions both feel primary, the screen has an IA problem.
2. **Verb-first labels.** "Create project", "Delete 3 items", never "Yes" or "Submit".
3. **Order by risk.** Neutral → primary on the right; destructive separated and last.
4. **Never color-only state.** Toggles use `aria-pressed`; menus use a check indicator.
5. **Icon buttons always have a name.** `aria-label` or an `sr-only` span.
6. **No custom button styles.** If a variant is missing, extend `buttonVariants` in the
   component file — do not pass colors through `className`.
7. **Loading is a state, not a variant.** Spinner + disabled + stable label.
8. **Menus are not navigation.** Use `Tabs`, `Breadcrumb`, `Sidebar` or links.

---

## 4. Related documents

- [Forms](./forms.md) — inputs, fields, validation states
- [Navigation](./navigation.md) — tabs, sidebar, breadcrumbs
- [Overlays](./overlays.md) — dialogs, menus as layers, focus rules
- [Patterns](../patterns.md) — Button + Dialog, Tooltip + icon button, destructive flow
- [Foundations](../foundations.md) — color roles, focus ring, motion
