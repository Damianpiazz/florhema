# Navigation

Components that answer **where am I, where can I go, and what is here**. Florhema is a
desktop app, so navigation is persistent and keyboard-first: a sidebar for the primary
IA, tabs for sibling views, breadcrumbs for depth, pagination for long lists, and a
command palette for everything else.

> Files: `desktop/src/components/ui/{sidebar,navigation-menu,tabs,breadcrumb,pagination,menubar,command}.tsx`
> Patterns: [App shell](../patterns.md#31-app-shell) · [List layout](../patterns.md#33-list-layout)

---

## 1. Navigation model

| Level | Component | Answers |
| --- | --- | --- |
| App | `Sidebar` | Which area am I in? |
| Section | `Tabs` | Which view of this area? |
| Depth | `Breadcrumb` | Where inside the hierarchy? |
| Sequence | `Pagination` | Which page of results? |
| Command | `Command` / `CommandDialog` | How do I get anywhere fast? |
| Desktop menu | `Menubar` | What can the whole app do? |
| Marketing-style top nav | `NavigationMenu` | Rare in-app; only for panel navigation |

**Rule:** navigation never looks like an action. Links are links; buttons are actions. Use
`render={<a />}` on a button only when the target is a genuine URL and the browser should
handle it.

---

## 2. Component index

| Component | One-line purpose |
| --- | --- |
| [Sidebar](#21-sidebar) | Persistent primary navigation |
| [Navigation Menu](#22-navigation-menu) | Top-level nav with popup panels |
| [Tabs](#23-tabs) | Sibling views inside one area |
| [Breadcrumb](#24-breadcrumb) | Hierarchical location |
| [Pagination](#25-pagination) | Page through a result set |
| [Menubar](#26-menubar) | Desktop application menu |
| [Command](#27-command) | Searchable command list |
| [Command Dialog](#28-command-dialog) | Command palette overlay |

---

## 2.1 Sidebar

**Purpose.** The app's primary navigation. It holds areas, projects, filters or the
settings tree, and it stays visible while content changes.

**Use when**
- The app has more than ~4 top-level areas.
- Users switch between areas frequently.
- The hierarchy is deeper than one level (projects → views).

**Don't use when**
- There are 2–3 destinations — use `Tabs` or a simple header.
- The panel is contextual to one selection — use a `Sheet` or a secondary panel.

### Structure

```text
SidebarProvider
└─ Sidebar
   ├─ SidebarHeader        brand, workspace switcher
   ├─ SidebarContent
   │  ├─ SidebarGroup
   │  │  ├─ SidebarGroupLabel
   │  │  ├─ SidebarGroupAction
   │  │  └─ SidebarGroupContent
   │  │     └─ SidebarMenu
   │  │        ├─ SidebarMenuItem
   │  │        │  ├─ SidebarMenuButton   (isActive)
   │  │        │  ├─ SidebarMenuAction
   │  │        │  └─ SidebarMenuBadge
   │  │        └─ SidebarMenuSub …
   │  └─ SidebarMenuSkeleton
   ├─ SidebarFooter        account, settings
   ├─ SidebarRail          drag/click edge to collapse
   └─ SidebarSeparator
└─ SidebarInset            main content area
```

### Geometry

| Token | Value | Meaning |
| --- | --- | --- |
| `--sidebar-width` | 16 rem (256 px) | Expanded desktop width |
| `--sidebar-width-icon` | 3 rem (48 px) | Collapsed icon rail |
| Mobile width | 18 rem (288 px) | Off-canvas sheet |

`SidebarProvider` owns open state, writes a `sidebar_state` cookie, and binds
`⌘B` / `Ctrl+B` to toggle. `SidebarTrigger` in the header is the visible control.

### Variants

| `variant` | Appearance | Use |
| --- | --- | --- |
| `sidebar` | Flat panel, border on the inner edge | Default app shell |
| `floating` | Inset card with padding and radius | Media/canvas tools with a soft shell |
| `inset` | Content sits in a rounded inset frame | Dense editors |

### Collapsible modes

| `collapsible` | Behavior | Use |
| --- | --- | --- |
| `offcanvas` | Slides fully off-screen | Default; maximum content width |
| `icon` | Collapses to a 48 px icon rail | Frequent area switching |
| `none` | Never collapses | Short sessions, kiosk-like flows |

In `icon` mode, every `SidebarMenuButton` must have a tooltip — the label disappears.

### Menu button

| Prop | Values | Notes |
| --- | --- | --- |
| `variant` | `default`, `outline` | `outline` adds a ring for card-like items |
| `size` | `sm` (28 px), `default` (32 px), `lg` (48 px) | `lg` is for workspace/account rows |
| `isActive` | boolean | Sets `data-active` |
| `render` | element | Use `render={<a href="…" />}` for real links |

### States

| State | Visual |
| --- | --- |
| Default | `sidebar-foreground` on `sidebar` |
| Hover | `bg-sidebar-accent`, `text-sidebar-accent-foreground` |
| Active | Same accent surface plus `font-medium` — the only weight change in the app |
| Focus-visible | `ring-2` in `sidebar-ring` |
| Disabled | 50% opacity, no pointer events |
| Collapsed (icon) | Label hidden, icon centered, tooltip required |
| Mobile | Rendered in a sheet; focus trapped until dismissed |

Active state is **persistent**. It is not a hover effect and must survive navigation,
reload and deep links.

### Accessibility

- `<nav>` landmark with an accessible name ("Primary").
- The trigger exposes `aria-expanded` and `aria-controls`; `⌘B` is a shortcut, not the only
  way to toggle.
- Group labels are headings in the accessibility tree, not just styled text.
- Collapsed icon buttons need `aria-label` **and** a tooltip.
- Nested menus are disclosure-style: `aria-expanded` on the parent, focus stays in the
  sidebar, `Escape` does not close the whole app nav.
- Keyboard order: header → groups → items → sub-items → footer. No tab traps.
- On mobile, opening the sidebar moves focus into it; closing returns focus to the trigger.

### Composition

```tsx
<SidebarProvider>
  <Sidebar collapsible="icon">
    <SidebarHeader>
      <SidebarMenu>
        <SidebarMenuItem>
          <SidebarMenuButton size="lg">
            <AppLogo />
            <span>Florhema</span>
          </SidebarMenuButton>
        </SidebarMenuItem>
      </SidebarMenu>
    </SidebarHeader>

    <SidebarContent>
      <SidebarGroup>
        <SidebarGroupLabel>Workspace</SidebarGroupLabel>
        <SidebarGroupContent>
          <SidebarMenu>
            <SidebarMenuItem>
              <SidebarMenuButton isActive render={<a href="/projects" />}>
                <FolderIcon />
                <span>Projects</span>
              </SidebarMenuButton>
              <SidebarMenuBadge>12</SidebarMenuBadge>
            </SidebarMenuItem>
          </SidebarMenu>
        </SidebarGroupContent>
      </SidebarGroup>
    </SidebarContent>

    <SidebarFooter>
      <SidebarMenu>
        <SidebarMenuItem>
          <SidebarMenuButton size="lg">
            <Avatar size="sm"><AvatarFallback>DA</AvatarFallback></Avatar>
            <span>Damian</span>
          </SidebarMenuButton>
        </SidebarMenuItem>
      </SidebarMenu>
    </SidebarFooter>
  </Sidebar>

  <SidebarInset>
    <header className="flex h-12 items-center gap-2 border-b px-3">
      <SidebarTrigger />
      <Separator orientation="vertical" className="h-4" />
      <Breadcrumb>…</Breadcrumb>
    </header>
    <div className="p-6">{children}</div>
  </SidebarInset>
</SidebarProvider>
```

---

## 2.2 Navigation Menu

**Purpose.** A horizontal top-level navigation where items can open rich panels.

**Use when**
- You are building a web-like top navigation with flyout panels.
- A desktop app needs a compact "sections + preview" bar.

**Don't use when**
- A `Sidebar` fits — it almost always does in a desktop app.
- The items are plain links with no panel — use a simple `<nav>` with links.

### Parts

`NavigationMenu` · `NavigationMenuList` · `NavigationMenuItem` ·
`NavigationMenuTrigger` · `NavigationMenuContent` · `NavigationMenuLink` ·
`NavigationMenuIndicator` · `NavigationMenuPositioner`.

### States

Trigger: default, hover (`accent`), open (`accent` + `aria-expanded`), focus-visible.
Content: popover surface, positioned by the shared positioner, animated in/out. Links use
the standard hover/focus treatment.

### Accessibility

- Real `<nav>` + list semantics.
- Triggers are buttons with `aria-expanded`; content is a labelled region.
- `Escape` closes the panel and returns focus to the trigger.
- Arrow keys move between top-level triggers; `Tab` enters the open panel.
- A panel must not contain a second level of hover-only menus — use links inside it.

---

## 2.3 Tabs

**Purpose.** Switch between sibling views of the same object without leaving the page.

**Use when**
- The views share context (Overview / Activity / Settings).
- Switching is frequent and state should be preserved.
- There are 2–6 tabs with short labels.

**Don't use when**
- The destinations are unrelated areas → `Sidebar`.
- The content is a sequence of steps → use a stepper pattern with buttons.
- There is only one view — obviously.

### Variants

| `variant` | Appearance | Use |
| --- | --- | --- |
| `default` | Muted pill track, active tab on `background` with `shadow-sm` | Default, compact panels |
| `line` | Transparent track, active tab underlined | Page-level sections, wider layouts |

`orientation` is `horizontal` (default) or `vertical`. Heights: 32 px list; triggers fill
the list height.

### States

| State | Visual |
| --- | --- |
| Inactive | `text-foreground/60` (dark: `muted-foreground`) |
| Hover | `text-foreground` |
| Active | `bg-background` + `text-foreground` (default) or underline (line) |
| Focus-visible | Ring + border-ring |
| Disabled | 50% opacity, not operable |

With `variant="line"`, the active underline is a 2 px `foreground` bar at the bottom
(horizontal) or the right edge (vertical). Do not combine the underline with a background.

### Accessibility

- Base UI tabs implement `role="tablist"`, `role="tab"`, `role="tabpanel"`.
- Arrow keys move between tabs; `Home`/`End` jump to first/last.
- `Tab` moves from the active tab into its panel.
- Panels are labelled by their tab; keep `TabsContent` mounted only when its state matters.
- Never use tabs for content that must all be visible at once (comparison).

### Composition

```tsx
<Tabs defaultValue="overview">
  <TabsList variant="line">
    <TabsTrigger value="overview">Overview</TabsTrigger>
    <TabsTrigger value="activity">Activity</TabsTrigger>
    <TabsTrigger value="settings">Settings</TabsTrigger>
  </TabsList>
  <TabsContent value="overview" className="pt-4">{/* … */}</TabsContent>
  <TabsContent value="activity" className="pt-4">{/* … */}</TabsContent>
  <TabsContent value="settings" className="pt-4">{/* … */}</TabsContent>
</Tabs>
```

---

## 2.4 Breadcrumb

**Purpose.** Show the path from the root to the current object, and provide one-click
access to ancestors.

**Use when**
- The hierarchy is three or more levels deep (Workspace → Project → Run).
- A detail view needs a way back to its list.
- The page title alone cannot explain the context.

**Don't use when**
- The app is flat — a page title is enough.
- The breadcrumb would repeat the sidebar exactly and add no depth.

### Parts

`Breadcrumb` (`<nav aria-label="breadcrumb">`) · `BreadcrumbList` · `BreadcrumbItem` ·
`BreadcrumbLink` · `BreadcrumbPage` · `BreadcrumbSeparator` · `BreadcrumbEllipsis`.

`BreadcrumbPage` is the current item: a span with `aria-current="page"`, not a link.
`BreadcrumbSeparator` is decorative and `aria-hidden`.

### Rules

- Separator is `ChevronRight` at 14 px. Do not mix separators.
- Collapse the middle with `BreadcrumbEllipsis` when there are more than ~4 levels; the
  ellipsis opens a menu of hidden ancestors.
- The last item is never a link.
- Truncate long middle items (`max-w-40 truncate`) but never truncate the current page.
- Breadcrumbs are navigation, not a history trail — they reflect hierarchy, not clicks.

### Accessibility

- `nav` + ordered list; screen readers announce "breadcrumb navigation".
- The current item is `aria-current="page"`.
- Ellipsis needs a label ("Show hidden path") and a menu, not a dead icon.

### Composition

```tsx
<Breadcrumb>
  <BreadcrumbList>
    <BreadcrumbItem>
      <BreadcrumbLink href="/projects">Projects</BreadcrumbLink>
    </BreadcrumbItem>
    <BreadcrumbSeparator />
    <BreadcrumbItem>
      <BreadcrumbLink href="/projects/atlas">Atlas</BreadcrumbLink>
    </BreadcrumbItem>
    <BreadcrumbSeparator />
    <BreadcrumbItem>
      <BreadcrumbPage>Run 128</BreadcrumbPage>
    </BreadcrumbItem>
  </BreadcrumbList>
</Breadcrumb>
```

---

## 2.5 Pagination

**Purpose.** Move through a result set that is too large to render at once.

**Use when**
- The list has a known count and stable ordering.
- Users need to jump to a specific page.
- Export/selection semantics depend on "page N".

**Don't use when**
- The list is a feed → infinite scroll or "Load more".
- There are fewer than ~20 items.
- The data is a tree or hierarchy — use expand/collapse.

### Parts and geometry

`Pagination` (`<nav aria-label="pagination">`) · `PaginationContent` · `PaginationItem` ·
`PaginationLink` · `PaginationPrevious` · `PaginationNext` · `PaginationEllipsis`.

Links are buttons: 32 px square (`size="icon"`) by default; the active page uses
`variant="outline"` and `aria-current="page"`; inactive pages use `ghost`. Previous/Next
use the default button size and hide their text below `sm`.

### Rules

- Show first page, last page, current page ±1, and ellipses. Never render 40 numbers.
- Disable Previous on page 1 and Next on the last page; do not hide them (layout shift).
- Put the range summary next to pagination: "1–25 of 340".
- Changing page size resets to page 1.
- Pagination sits below the table, aligned end on desktop, centered on narrow widths.

### Accessibility

- `<nav>` + list; the current page is `aria-current="page"`.
- Labels: "Go to previous page", "Go to next page", "Page 4".
- Do not rely on chevrons alone; keep the accessible name.
- Announce the new range after navigation (`aria-live="polite"` on the summary).

### Composition

```tsx
<div className="flex items-center justify-between gap-4">
  <p className="text-caption text-muted-foreground tabular-nums" aria-live="polite">
    1–25 of 340
  </p>
  <Pagination className="mx-0 w-auto">
    <PaginationContent>
      <PaginationItem><PaginationPrevious href="?page=0" /></PaginationItem>
      <PaginationItem><PaginationLink href="?page=1" isActive>1</PaginationLink></PaginationItem>
      <PaginationItem><PaginationLink href="?page=2">2</PaginationLink></PaginationItem>
      <PaginationItem><PaginationEllipsis /></PaginationItem>
      <PaginationItem><PaginationNext href="?page=2" /></PaginationItem>
    </PaginationContent>
  </Pagination>
</div>
```

---

## 2.6 Menubar

**Purpose.** A desktop application menu bar (File / Edit / View) with full menu behavior.

**Use when**
- You are shipping a native-feeling desktop app with a menu bar.
- Commands are global and need discoverable grouping.

**Don't use when**
- The app is command-palette-first and a menu bar would duplicate it without adding value.
- There are fewer than two menus — use a single `DropdownMenu`.

### Parts

`Menubar` · `MenubarMenu` · `MenubarTrigger` · `MenubarContent` · `MenubarItem` ·
`MenubarCheckboxItem` · `MenubarRadioGroup` · `MenubarRadioItem` · `MenubarLabel` ·
`MenubarSeparator` · `MenubarShortcut` · `MenubarGroup` · `MenubarSub` ·
`MenubarSubTrigger` · `MenubarSubContent` · `MenubarPortal`.

Menus reuse the Dropdown Menu surfaces and item variants (including `destructive`).

### States and keyboard

| State | Behavior |
| --- | --- |
| Closed | One menubar row, 32 px tall |
| Open | One menu at a time; hovering another top-level item switches menus |
| Item highlight | `bg-accent`, single highlight |
| Disabled | 50% opacity, skipped by keyboard |

Keyboard: `Alt`/`F10` focuses the bar where the platform supports it, arrows move between
menus, `Enter` opens, `Escape` closes and restores focus, `ArrowRight` opens a submenu.

### Accessibility

- `role="menubar"` with `role="menu"` popups; each trigger exposes `aria-expanded`.
- Shortcuts are displayed with `MenubarShortcut`; the same commands must exist in the
  command palette.
- Never place a destructive item next to a common one without a separator.
- Menu labels are verbs or nouns, title case, no trailing punctuation.

---

## 2.7 Command

**Purpose.** A searchable, keyboard-driven list of commands or records. It is the fastest
path to any action for power users.

**Use when**
- The app has many commands and deep navigation.
- Users repeat actions and benefit from fuzzy search.
- You need a single "jump to anything" surface.

**Don't use when**
- The list is short and static — a menu is clearer.
- The content is a form — build a dialog.

### Parts

`Command` · `CommandInput` · `CommandList` · `CommandEmpty` · `CommandGroup` ·
`CommandItem` · `CommandShortcut` · `CommandSeparator`.

### Behavior

- List max height is 288 px, scrollable, no visible scrollbar.
- Filtering is client-side and fuzzy (cmdk).
- The highlighted item is `bg-muted`; selected state shows a check.
- `CommandEmpty` appears when nothing matches — always give it a next step.
- Group headings are 12 px medium muted text.

### Accessibility

- The input is a combobox; results are options with `aria-selected`.
- `ArrowUp`/`ArrowDown` move, `Enter` runs, `Escape` clears or closes.
- The list must remain operable with a screen reader: each item's label must include its
  group context when ambiguous.
- Do not auto-execute on highlight. Execution is always explicit.

### Composition

```tsx
<Command>
  <CommandInput placeholder="Type a command or search…" />
  <CommandList>
    <CommandEmpty>No results found.</CommandEmpty>
    <CommandGroup heading="Actions">
      <CommandItem>
        New project <CommandShortcut>⌘N</CommandShortcut>
      </CommandItem>
      <CommandItem>
        Import data <CommandShortcut>⌘I</CommandShortcut>
      </CommandItem>
    </CommandGroup>
  </CommandList>
</Command>
```

---

## 2.8 Command Dialog

**Purpose.** The command list as a modal palette, opened with `⌘K`.

**Use when**
- The palette is global and should overlay the current view.
- You want one consistent entry point for search and commands.

**Don't use when** the command list is embedded in a page (use `Command` directly).

### Behavior

`CommandDialog` wraps `Dialog` + `Command` with a visually hidden title and description
("Command Palette" / "Search for a command to run…"), so the dialog is always named. The
content anchors at one third from the top, uses the dialog radius, and removes padding so
the command list owns the surface. The close button is hidden by default; `Escape` closes.

### States and accessibility

Open/closed with focus trap and restore; the input receives focus on open. The dialog is
`aria-modal`, named by its hidden title. Background scroll is locked. Results update while
typing and are announced as a list. `⌘K` must be mirrored in a visible control (the search
field in the header) for users who do not know the shortcut.

### Composition

```tsx
const [open, setOpen] = React.useState(false)

React.useEffect(() => {
  const onKeyDown = (event: KeyboardEvent) => {
    if (event.key === "k" && (event.metaKey || event.ctrlKey)) {
      event.preventDefault()
      setOpen((value) => !value)
    }
  }
  window.addEventListener("keydown", onKeyDown)
  return () => window.removeEventListener("keydown", onKeyDown)
}, [])

<CommandDialog open={open} onOpenChange={setOpen}>
  <Command>
    <CommandInput placeholder="Search projects, commands, people…" />
    <CommandList>
      <CommandEmpty>No matches.</CommandEmpty>
      <CommandGroup heading="Navigation">
        <CommandItem onSelect={() => navigate("/projects")}>Go to Projects</CommandItem>
        <CommandItem onSelect={() => navigate("/settings")}>Go to Settings</CommandItem>
      </CommandGroup>
    </CommandList>
  </Command>
</CommandDialog>
```

---

## 3. Rules for this category

1. **Navigation never competes with actions.** Links look like links; primary buttons are
   reserved for actions.
2. **One active destination.** Sidebar and tabs each have exactly one active item.
3. **Persistent location.** The active area survives reload and deep links.
4. **Breadcrumbs show hierarchy, not history.**
5. **Pagination is not infinite scroll.** Pick one per surface.
6. **Command palette mirrors, never replaces.** Every palette command has a visible path.
7. **Shortcuts are hints.** Display them with `Kbd`; never require them.
8. **Mobile/compact widths get a sheet sidebar, not a squeezed rail.**

---

## 4. Related documents

- [Actions](./actions.md) — buttons, menus, toolbar actions
- [Data display](./data-display.md) — tables and lists that pagination serves
- [Overlays](./overlays.md) — sheets, dialogs and the command palette layer
- [Patterns](../patterns.md) — app shell, page header, list and detail layouts
- [Foundations](../foundations.md) — sidebar tokens, focus ring, spacing
