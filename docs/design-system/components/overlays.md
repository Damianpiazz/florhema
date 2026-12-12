# Overlays

Components that **layer above the page**: dialogs, sheets, drawers, popovers, tooltips and
menus. Overlays are expensive attention-wise, so each one must earn its interruption and
must have an obvious way out.

> Files: `desktop/src/components/ui/{dialog,alert-dialog,sheet,drawer,popover,tooltip,hover-card,dropdown-menu,context-menu,command}.tsx`
> Patterns: [Button + Dialog](../patterns.md#3-composition-recipes) · [Destructive flow](../patterns.md#37-dialog-and-destructive-flow)

---

## 1. Choosing an overlay

| Need | Component | Dismissible | Focus |
| --- | --- | --- | --- |
| Short task or form | `Dialog` | Backdrop, `Escape`, close button | Trapped |
| Irreversible decision | `AlertDialog` | Explicit choice only | Trapped |
| Side panel / inspector | `Sheet` | Backdrop, `Escape`, close button | Trapped |
| Mobile-style bottom panel | `Drawer` | Swipe, backdrop, `Escape` | Trapped |
| Small contextual panel | `Popover` | Outside click, `Escape` | Moves into panel |
| One-line hint | `Tooltip` | Pointer/focus leave, `Escape` | Never traps |
| Rich preview | `HoverCard` | Pointer/focus leave, `Escape` | Never traps |
| Commands | `DropdownMenu` / `ContextMenu` | Outside click, `Escape`, selection | Returns to trigger |
| Global search | `CommandDialog` | Backdrop, `Escape` | Trapped |

**Rule:** if the user must decide, use a dialog. If the user is looking something up, use a
popover or tooltip. Never put a blocking decision in a tooltip or a toast.

---

## 2. Component index

| Component | One-line purpose |
| --- | --- |
| [Dialog](#21-dialog) | Modal task, form or detail |
| [Alert Dialog](#22-alert-dialog) | Blocking confirmation |
| [Sheet](#23-sheet) | Edge-anchored panel |
| [Drawer](#24-drawer) | Swipeable bottom/side panel |
| [Popover](#25-popover) | Anchored contextual panel |
| [Tooltip](#26-tooltip) | One-line hint for an element |
| [Hover Card](#27-hover-card) | Rich preview on hover |
| [Dropdown Menu](#28-dropdown-menu) | Command menu (summary) |
| [Context Menu](#29-context-menu) | Pointer-invoked command menu (summary) |
| [Command Dialog](#210-command-dialog) | Command palette modal (summary) |

---

## 2.1 Dialog

**Purpose.** A modal surface for a focused task: create, edit, connect, configure.

**Use when**
- The task benefits from isolation and a clear primary action.
- Leaving the page would lose context or unsaved work.
- The content is too large for a popover but too small for a page.

**Don't use when**
- The content is a full workflow with its own navigation → use a page or a `Sheet`.
- The message only needs acknowledgement → `Alert` or `Toast`.
- The decision is destructive → `AlertDialog`.

### Geometry

| Property | Value |
| --- | --- |
| Width | `max-w-sm` (384 px) on `sm`+, full width minus 32 px below |
| Radius | 12 px |
| Padding | 16 px |
| Surface | `popover` + `ring-1 ring-foreground/10` |
| Overlay | `black/10` + optional backdrop blur |
| Footer | Top border, `muted/50`, negative margins to meet the edges |
| Close button | Ghost `icon-sm` at top right (on by default) |

Dialog has **no size prop**. For wider content, override with a layout class
(`className="sm:max-w-lg"`) and keep the rest of the geometry intact. Do not build a second
dialog component for one screen.

### Anatomy

`Dialog` · `DialogTrigger` · `DialogPortal` · `DialogOverlay` · `DialogContent` ·
`DialogHeader` · `DialogTitle` · `DialogDescription` · `DialogFooter` ·
`DialogClose`.

### States

| State | Behavior |
| --- | --- |
| Closed | Nothing in the DOM (portal removed) |
| Opening | Fade + 95% scale, 100 ms |
| Open | Focus trapped, background inert |
| Closing | Fade + scale out, 100 ms |
| Submitting | Primary disabled, spinner, dialog stays open until resolved |
| Error | Inline `Alert` at the top of the body; dialog stays open |

### Focus and dismissal rules

- **A title is mandatory.** If the design has no visible title, use `DialogTitle` with
  `sr-only`. An unnamed dialog is a bug.
- A description is strongly recommended; it becomes `aria-describedby`. If it is omitted,
  set `aria-describedby={undefined}` deliberately rather than leaving a dangling reference.
- On open, focus moves to the first meaningful control — not the close button. For forms,
  the first field; for confirmations, the least destructive action.
- On close, focus returns to the trigger.
- `Escape` and backdrop click close a normal dialog **unless** unsaved changes exist. When
  they do, intercept the close and show a confirmation.
- The close button is always present for non-blocking dialogs. Do not hide it to force a
  choice; use `AlertDialog` for that.
- Background scroll is locked while open.

### Accessibility

- `role="dialog"` + `aria-modal="true"`, named by the title, described by the description.
- Focus is trapped; `Tab` cycles inside; `Shift+Tab` goes backwards.
- Do not nest dialogs. If a dialog needs another dialog, the flow is wrong — use a sheet or
  a stepped flow.
- Error text inside the dialog is announced (`role="alert"` via `Alert` or `FieldError`).
- The primary action is the last focusable element in DOM order, matching its visual position.

### Composition

```tsx
<Dialog>
  <DialogTrigger render={<Button />}>New project</DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>New project</DialogTitle>
      <DialogDescription>Create a workspace for this initiative.</DialogDescription>
    </DialogHeader>

    <FieldGroup>
      <Field>
        <FieldLabel htmlFor="new-name">Name</FieldLabel>
        <Input id="new-name" placeholder="Q4 launch" />
      </Field>
    </FieldGroup>

    <DialogFooter>
      <DialogClose render={<Button variant="outline" />}>Cancel</DialogClose>
      <Button>Create project</Button>
    </DialogFooter>
  </DialogContent>
</Dialog>
```

---

## 2.2 Alert Dialog

**Purpose.** A blocking confirmation for an irreversible or high-impact action.

**Use when**
- The action deletes, revokes, resets or overwrites data.
- The action has side effects outside the current view.
- The user is about to lose work.

**Don't use when**
- The action is reversible → do it and offer Undo in a toast.
- The message is informational → `Alert`.
- You need to collect input → `Dialog`.

### Sizes

| Size | Width | Use |
| --- | --- | --- |
| `default` | `max-w-xs` → `sm:max-w-sm` | Most confirmations; header left-aligns on `sm`+ |
| `sm` | `max-w-xs` | Short confirmations; header stays centered, footer becomes a two-column grid |

### Anatomy

`AlertDialog` · `AlertDialogTrigger` · `AlertDialogContent` · `AlertDialogHeader` ·
`AlertDialogMedia` · `AlertDialogTitle` · `AlertDialogDescription` ·
`AlertDialogFooter` · `AlertDialogAction` · `AlertDialogCancel`.

`AlertDialogMedia` is a 40 px muted tile for a destructive icon. It is optional; use it when
the action's risk is not obvious from the title.

`AlertDialogAction` is a `Button`; pass `variant="destructive"` for destructive outcomes.
`AlertDialogCancel` is a close control rendered as a button (`outline`, default size).

### Rules

- **Never dismiss on backdrop click.** The user must choose. AlertDialog does not expose
  pointer dismissal by design.
- If `Escape` closes it, it must behave exactly like Cancel. Do not let `Escape` confirm.
- Focus starts on the **cancel** action, so an accidental `Enter` is safe.
- The title names the object and the action: "Delete Atlas migration?" — not "Are you sure?".
- The description states the consequence and whether it can be undone:
  "This removes 12 runs permanently. This cannot be undone."
- The confirm button repeats the verb: "Delete project", never "OK".
- Cancel comes first in DOM order on desktop (`flex-row` + `justify-end`), but is rendered
  second visually on narrow screens (`flex-col-reverse`). The safest action must be easy to
  reach in both.
- Do not stack a second confirmation after this one. One decision, one dialog.

### Accessibility

- Named by the title, described by the description; both are mandatory.
- Focus trap; no background interaction; focus returns to the trigger.
- The destructive action is not the default focus and not the default form submit.
- Announce the result after closing with a toast ("Project deleted") and an Undo when the
  backend supports restore.

### Composition

```tsx
<AlertDialog>
  <AlertDialogTrigger render={<Button variant="destructive" />}>
    Delete project
  </AlertDialogTrigger>
  <AlertDialogContent>
    <AlertDialogHeader>
      <AlertDialogMedia><Trash2Icon /></AlertDialogMedia>
      <AlertDialogTitle>Delete Atlas migration?</AlertDialogTitle>
      <AlertDialogDescription>
        This permanently removes the project and its 12 runs. This cannot be undone.
      </AlertDialogDescription>
    </AlertDialogHeader>
    <AlertDialogFooter>
      <AlertDialogCancel>Cancel</AlertDialogCancel>
      <AlertDialogAction variant="destructive">Delete project</AlertDialogAction>
    </AlertDialogFooter>
  </AlertDialogContent>
</AlertDialog>
```

---

## 2.3 Sheet

**Purpose.** A panel anchored to an edge, used for inspectors, filters, details and
secondary navigation.

**Use when**
- The user needs to see the page behind the panel.
- The panel is a side task ("Edit details") rather than a full workflow.
- On compact widths, primary navigation needs an off-canvas home.

**Don't use when** the task is the whole focus → `Dialog`; the content is a short message →
`Popover`.

### Sides

| `side` | Width/height | Use |
| --- | --- | --- |
| `right` (default) | 75% / `sm:max-w-sm` | Inspector, details, filters |
| `left` | 75% / `sm:max-w-sm` | Navigation on compact widths |
| `top` | Auto height, full width | Banners, quick capture |
| `bottom` | Auto height, full width | Compact actions, mobile-style menus |

### Anatomy and states

`Sheet` · `SheetTrigger` · `SheetContent` · `SheetHeader` · `SheetTitle` ·
`SheetDescription` · `SheetFooter` · `SheetClose`.

Slides in with a 200 ms ease and fades the backdrop. Focus is trapped, background is inert,
`Escape` and backdrop click close. The close button is a ghost `icon-sm` at the top right
(16 px offset in the content, 12 px in the markup) and can be hidden for forced flows — but
then provide a visible Cancel in the footer.

### Rules

- A title is mandatory (`sr-only` allowed); a description is recommended.
- Headers and footers use 16 px padding; the body scrolls independently.
- Footers stack vertically by default; make them a row on `sm`+ when there are two actions.
- Sheets never nest. A sheet that opens another sheet is a navigation problem.
- Width is capped at 384 px on desktop. If the content needs more, it is a page.

---

## 2.4 Drawer

**Purpose.** A swipeable panel, typically from the bottom, with snap points and a drag handle.

**Use when**
- The app runs on touch devices or a compact window.
- You want a lightweight "peek" surface that can expand.
- The content is secondary but should remain reachable while the page stays visible.

**Don't use when** the platform is mouse-and-keyboard only and a `Sheet` communicates the
same intent with less machinery.

### API

| Prop | Values | Notes |
| --- | --- | --- |
| `swipeDirection` | `down` (default), `up`, `left`, `right` | Direction of dismissal |
| `modal` | boolean, default `true` | Non-modal drawers keep the page interactive |
| `snapPoints` | number[] | Partial heights the drawer can rest at |
| `showSwipeHandle` | boolean, default `false` | Renders the grab handle |
| `DrawerSwipeHandle` | component | Custom handle if the built-in is not enough |

Parts: `Drawer` · `DrawerTrigger` · `DrawerContent` · `DrawerHeader` · `DrawerTitle` ·
`DrawerDescription` · `DrawerFooter` · `DrawerClose` · `DrawerOverlay`.

### States

Closed, opening, open (at a snap point), dragging (overlay follows progress), closing. The
overlay fades in proportion to the drag, and nested drawers scale the one behind. Content
becomes non-selectable while dragging.

### Accessibility

- Same dialog semantics when `modal`: focus trap, named by title, `Escape` closes.
- Swipe is an addition, never the only way to dismiss — always provide a close control.
- The handle is `aria-hidden`; do not rely on it for the accessible name.
- Snap points must be reachable by keyboard (the drawer opens at its first snap point).
- Do not use a drawer for a destructive confirmation.

---

## 2.5 Popover

**Purpose.** A small panel anchored to a trigger: filters, color/option pickers, inline
details, short forms.

**Use when**
- The content is contextual to a control and should not block the page.
- The panel is small (roughly 288 px wide by default) and short-lived.
- The user may want to see the page while the panel is open.

**Don't use when**
- The content needs a decision with consequences → `Dialog`.
- The content is a menu of commands → `DropdownMenu`.
- The content is a one-line hint → `Tooltip`.

### Geometry and parts

Default width 288 px (`w-72`), padding 10 px, radius 8 px, `shadow-md` + hairline ring,
`side="bottom"`, `align="center"`, 4 px offset. Parts: `Popover` · `PopoverTrigger` ·
`PopoverContent` · `PopoverHeader` · `PopoverTitle` · `PopoverDescription`.

### States and dismissal

Closed, open (fade + 95% zoom), focus moves into the panel on open. Outside click and
`Escape` close it; focus returns to the trigger. It is **not** modal: the page stays
interactive, so do not put critical unsaved state in it without a guard.

### Accessibility

- The trigger exposes `aria-expanded` and `aria-haspopup="dialog"`.
- The panel needs a name: use `PopoverTitle` (visible or `sr-only`) and
  `aria-labelledby`.
- Keyboard users must be able to open with `Enter`/`Space`, move inside with `Tab`, and
  close with `Escape`.
- Do not nest a popover inside a popover. Use one panel with sections.

### Composition

```tsx
<Popover>
  <PopoverTrigger render={<Button variant="outline" size="sm" />}>
    <SlidersHorizontalIcon /> Filters
  </PopoverTrigger>
  <PopoverContent align="end">
    <PopoverHeader>
      <PopoverTitle>Filters</PopoverTitle>
      <PopoverDescription>Applied to this list only.</PopoverDescription>
    </PopoverHeader>
    <FieldGroup>{/* … */}</FieldGroup>
  </PopoverContent>
</Popover>
```

---

## 2.6 Tooltip

**Purpose.** A one-line hint that names an unfamiliar control or shows its shortcut.

**Use when**
- An icon-only button needs a visible name.
- A control has a keyboard shortcut worth surfacing.
- A truncated value needs its full text on hover.

**Don't use when**
- The information is essential to complete the task — put it in the interface.
- The target is disabled (disabled elements do not receive pointer events). Wrap it in a
  span, or keep the control enabled and explain the failure on click.
- The content is interactive (links, buttons) → `Popover` or `HoverCard`.

### Behavior and geometry

`TooltipProvider` (delay 0 by default) wraps the app once. `Tooltip` ·
`TooltipTrigger` · `TooltipContent`. Default side `top`, 4 px offset, max width 320 px,
12 px text, `foreground` background with `background` text, 8 px arrow. `Kbd` inside a
tooltip inverts automatically.

- Show after a short hover intent; hide immediately on leave.
- Hide on `Escape` and on scroll.
- Do not put a tooltip on every element. It is a last resort for unlabeled affordances.

### Accessibility

- Tooltips are not a substitute for `aria-label`. An icon button needs both: `aria-label`
  for screen readers and a tooltip for sighted pointer users.
- The tooltip must not be the only place a keyboard shortcut is documented.
- Content is text only. No headings, no actions.
- Touch users never see it; the control must still make sense without it.

---

## 2.7 Hover Card

**Purpose.** A richer preview of an entity when hovering a link or avatar: profile, project
summary, definition.

**Use when**
- A short preview reduces navigation ("Who is this person?").
- The preview is supplementary and the same information is available on the destination page.

**Don't use when** the content is required (use visible UI) or interactive (use `Popover`).

### Behavior

Default width 256 px, padding 10 px, radius 8 px, popover surface. Opens after a hover
intent delay, closes after a short grace period so the pointer can travel into the card. It
is not modal and does not trap focus. Keyboard focus on the trigger opens it; `Escape`
closes it.

### Accessibility

- The trigger is a link or a focusable element; the card is supplementary.
- Content must be reachable by keyboard and must not be the only source of the information.
- No interactive elements inside a hover card.
- Avoid for critical identity or destructive context.

---

## 2.8 Dropdown Menu

A command menu anchored to a trigger. Full specification in
[Actions §2.5](./actions.md#25-dropdown-menu).

Overlay-specific rules:

- It is a **menu**, not a dialog: focus moves by arrow keys, not `Tab`.
- `Escape` closes and returns focus to the trigger.
- Selecting an item closes the menu; a checkbox item may keep it open only if the user is
  expected to change several options in a row.
- Menus may be nested one level (`Sub`). Deeper nesting is a sign the IA needs a dialog.

---

## 2.9 Context Menu

The same command model opened at the pointer. Full specification in
[Actions §2.6](./actions.md#26-context-menu).

Overlay-specific rules:

- Right-click is never the only path to an action.
- The menu opens at the pointer, flips at viewport edges, and closes on outside click,
  `Escape` or selection.
- The underlying object must show which item the menu belongs to.
- Keyboard: `Shift+F10` or the Menu key opens it at the focused object.

---

## 2.10 Command Dialog

The command palette. Full specification in
[Navigation §2.8](./navigation.md#28-command-dialog).

Overlay-specific rules:

- Focus goes straight to the search input on open.
- The dialog is named by a visually hidden title and described by a hidden description.
- One `Escape` clears the query if there is one; a second closes the dialog.
- Results update live; the highlighted result is never executed automatically.
- `⌘K` / `Ctrl+K` opens it, but a visible search control must exist too.

---

## 3. Overlay rules

1. **Every overlay has a name.** Title is mandatory; `sr-only` is acceptable.
2. **Every overlay has an exit.** Close button, Cancel, `Escape` or swipe — at least two
   paths for modal surfaces.
3. **Focus enters deliberately and returns exactly where it left.**
4. **Background is inert for modals;** popovers and tooltips do not block the page.
5. **No nested modals.** One layer of decision at a time.
6. **No destructive decision hidden behind a backdrop click.** `AlertDialog` waits.
7. **Motion is short and functional** (100–200 ms). No bounce, no spring overshoot.
8. **Overlay surfaces use `popover`, not `card`.** They float; cards sit.

---

## 4. Related documents

- [Actions](./actions.md) — triggers, menus, destructive buttons
- [Forms](./forms.md) — forms inside dialogs and sheets
- [Feedback](./feedback.md) — toasts after an overlay resolves
- [Navigation](./navigation.md) — command palette and mobile sheet nav
- [Patterns](../patterns.md) — composition recipes and focus rules
