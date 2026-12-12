# Data display

Components that **present** information. In a productivity app, most screen real estate is
data display: lists, tables, cards, identity, counters and empty states. The rule for this
category is simple — the data is the interface, so chrome stays quiet.

> Files: `desktop/src/components/ui/{card,table,badge,avatar,separator,skeleton,progress,spinner,kbd,empty,item,scroll-area,aspect-ratio}.tsx`
> Patterns: [List layout](../patterns.md#33-list-layout) · [Dashboard](../patterns.md#35-dashboard-layout)

---

## 1. Choosing a container

| Need | Use | Why |
| --- | --- | --- |
| Comparable rows, many columns | `Table` (+ Data Table) | Alignment and scanning |
| A few fields per object, visual | `Card` | Grouping and hierarchy |
| Compact repeated rows | `Item` | Dense list with media, actions, description |
| A detail summary | `Card` with header/content/footer | Clear regions |
| Nothing to show | `Empty` | Explains the absence and the next step |
| Loading the above | `Skeleton` | Preserves layout |
| One record's status | `Badge` | Short, non-interactive label |

**Rule:** never put a table inside a card just for the border. A card around a table adds
two nested surfaces and one redundant border.

---

## 2. Component index

| Component | One-line purpose |
| --- | --- |
| [Card](#21-card) | Group related content in a surface |
| [Table](#22-table) | Compare rows across columns |
| [Data Table](#23-data-table) | Table + sorting, selection, filtering |
| [Badge](#24-badge) | Short status or count label |
| [Avatar](#25-avatar) | Person or entity identity |
| [Avatar Group](#26-avatar-group) | Several identities in one row |
| [Separator](#27-separator) | Structural divider |
| [Skeleton](#28-skeleton) | Loading placeholder |
| [Progress](#29-progress) | Determinate task progress |
| [Spinner](#210-spinner) | Indeterminate activity |
| [Kbd](#211-kbd) | Keyboard shortcut or key |
| [Empty](#212-empty) | No-data state with a next step |
| [Item](#213-item) | Compact row with media and actions |
| [Scroll Area](#214-scroll-area) | Styled, consistent scrolling |
| [Aspect Ratio](#215-aspect-ratio) | Fixed-ratio media frame |

---

## 2.1 Card

**Purpose.** A bounded surface for one object or one idea: a project summary, a metric, a
settings section.

**Use when**
- Content needs its own visual boundary inside a page.
- A repeated object has several fields and an action.
- A dashboard cell needs a title, value and supporting text.

**Don't use when**
- The content is a row in a list — use `Item` or a table row.
- The card is the only thing on the page and already sits on a plain background.
- You are nesting cards. Use separators and headings instead.

### Geometry

| Size | Inner spacing | Title | Use |
| --- | --- | --- | --- |
| `default` | 16 px (`--spacing(4)`) | 16 px medium | Standard cards |
| `sm` | 12 px (`--spacing(3)`) | 14 px medium | Dense dashboards, sidebars |

- Radius: 12 px (`rounded-xl`).
- Separation: `ring-1 ring-foreground/10` — a ring, not a shadow. Cards are not floating.
- Footer: top border + `bg-muted/50`, flush to the bottom edge (no bottom padding).
- A leading image is flush to the top; a trailing image is flush to the bottom.

### Parts

`Card` · `CardHeader` · `CardTitle` · `CardDescription` · `CardAction` · `CardContent` ·
`CardFooter`.

`CardHeader` becomes a two-column grid when `CardAction` is present; `CardDescription`
occupies the second row. Do not hand-roll this layout with absolute positioning.

### States

Cards are static. Interactive cards (whole-card links) need a hover surface
(`hover:bg-muted/50`), a focus ring, and a real link element covering the title only —
never a clickable `div` with no keyboard path.

### Accessibility

- `CardTitle` is a `div`; wrap it in the correct heading level (`h2`, `h3`) for the page
  outline, or set `role="heading" aria-level`.
- A card that behaves as a link must be a link, not a div with `onClick`.
- Do not use color alone to mark a selected card; add a border/ring and a check.
- Card actions need labels; icon-only actions follow the icon-button rule.

### Composition

```tsx
<Card>
  <CardHeader>
    <CardTitle>Atlas migration</CardTitle>
    <CardDescription>Last run 12 minutes ago</CardDescription>
    <CardAction>
      <Button variant="ghost" size="icon-sm" aria-label="Project actions">
        <MoreHorizontalIcon />
      </Button>
    </CardAction>
  </CardHeader>
  <CardContent className="text-body-md text-muted-foreground">
    4 of 6 steps complete.
  </CardContent>
  <CardFooter className="justify-between">
    <Badge variant="secondary">Running</Badge>
    <Button variant="outline" size="sm">Open</Button>
  </CardFooter>
</Card>
```

---

## 2.2 Table

**Purpose.** Compare many records across shared columns.

**Use when**
- There are 3+ columns and users need to compare values vertically.
- Row actions are secondary to the data.
- Sorting or selection is meaningful.

**Don't use when**
- Each record needs a long description or media — use `Item` or cards.
- There are only two fields per record — cards scan faster.
- The layout must reflow on narrow widths — use a list.

### Geometry

| Part | Spec |
| --- | --- |
| Container | Full width, horizontal scroll when needed |
| Header cell | 40 px tall, `px-2`, 14 px medium, `foreground` |
| Body cell | `p-2`, 14 px, `whitespace-nowrap` by default |
| Row | 1 px bottom border; hover `muted/50`; selected `muted` |
| Footer | Top border, `bg-muted/50`, medium |
| Caption | Below the table, 14 px muted |

### Rules

- Numeric columns are right-aligned and use `tabular-nums`. Text columns are left-aligned.
- The first column is the identifier and is never truncated to invisibility.
- Row height is driven by content; do not set a fixed height per row.
- Actions live in a trailing cell, usually one overflow menu. Never five icon buttons.
- Selection uses a leading checkbox column with a select-all in the header.
- Long cells either truncate with a tooltip or wrap intentionally — never overflow the row.
- Horizontal scroll is acceptable for wide data; vertical scroll belongs to the page or a
  `ScrollArea`, not the table itself.

### Accessibility

- Use real `<table>`, `<thead>`, `<tbody>`, `<th scope="col">`.
- Sortable headers are buttons inside `<th>` with `aria-sort`.
- Selected rows expose `aria-selected`; the checkbox has a label ("Select Atlas migration").
- Row click targets must not swallow the checkbox or action menu.
- A caption or `aria-label` names the table ("Runs, newest first").

---

## 2.3 Data Table

`Data Table` is **not** a separate component in this system. It is a composition of
`Table` with a headless table library (TanStack Table) for sorting, filtering, selection,
column visibility and pagination. Documenting it as a component would invent an API that
does not exist.

### Requirements for any Florhema data table

| Capability | Requirement |
| --- | --- |
| Sorting | At least one sortable column; `aria-sort` on the header; default sort is visible |
| Selection | Optional; leading checkbox column; selection count shown in a toolbar |
| Filtering | Search above the table, debounced; filters are visible as chips |
| Pagination | `Pagination` below the table with a range summary |
| Column visibility | Optional; in a `DropdownMenu` with checkbox items |
| Empty | `Empty` inside the table container, with a primary action |
| Loading | `Skeleton` rows matching the final row height |
| Error | `Alert` above the table with a retry action |
| Density | One density per table; compact tables use `text-body-sm` and `py-1.5` |
| Sticky header | Required when the table scrolls vertically |

### Composition skeleton

```tsx
<div className="flex flex-col gap-3">
  <div className="flex items-center justify-between gap-2">
    <InputGroup className="max-w-xs">
      <InputGroupAddon><SearchIcon /></InputGroupAddon>
      <InputGroupInput placeholder="Filter runs…" aria-label="Filter runs" />
    </InputGroup>
    <Button variant="outline" size="sm">Columns</Button>
  </div>

  <div className="overflow-hidden rounded-lg border">
    <Table>
      <TableHeader>
        <TableRow>
          <TableHead className="w-10"><Checkbox aria-label="Select all" /></TableHead>
          <TableHead>Run</TableHead>
          <TableHead>Status</TableHead>
          <TableHead className="text-right">Duration</TableHead>
        </TableRow>
      </TableHeader>
      <TableBody>{rows}</TableBody>
    </Table>
  </div>

  <Pagination>{/* … */}</Pagination>
</div>
```

---

## 2.4 Badge

**Purpose.** A compact, non-interactive label for status, category or count.

**Use when**
- A row needs a short status ("Running", "Failed").
- A count needs to sit next to a label.
- A category must be scannable without reading the row.

**Don't use when**
- The label is a filter the user can toggle — use a `Toggle` chip.
- The content is a full sentence — use text.
- The badge would be the only indicator of a destructive state — pair with an icon.

### Variants

| Variant | Appearance | Use |
| --- | --- | --- |
| `default` | Solid primary | High-emphasis count or "New" |
| `secondary` | Muted surface | Neutral status, categories |
| `destructive` | Tinted destructive | Failed, blocked, at risk |
| `outline` | Bordered, transparent | Low-emphasis tags |
| `ghost` | Transparent, hover surface | Dense rows, inline metadata |
| `link` | Primary text with underline on hover | Badge that is also a link (rare) |

### Geometry

24 px tall, `rounded-4xl` (fully rounded), `px-2`, 12 px medium text, icon size 12 px.
There is one size. Badges do not scale with the surrounding text.

### Rules and accessibility

- Badge text is meaning, not decoration: "Failed", not "Red".
- Color is never the only signal — include a word or icon.
- Badges are not buttons. If it must be clickable, it is a link or a button styled as a tag.
- Truncate long labels rather than letting the badge grow without bound.

---

## 2.5 Avatar

**Purpose.** Identity for a person, team or entity, with an image and a text fallback.

**Use when**
- A list or header needs to show who owns or did something.
- Space is tight and a name alone is not enough.

**Don't use when** the identity is not relevant to the task.

### Sizes

| Size | Dimensions | Fallback text | Use |
| --- | --- | --- | --- |
| `sm` | 24 px | 12 px | Dense rows, comments |
| `default` | 32 px | 14 px | Most UI |
| `lg` | 40 px | 14 px | Headers, profile cards |

`AvatarImage` is `object-cover` and clipped to a circle; `AvatarFallback` uses `bg-muted`
with muted text. `AvatarBadge` sits at the bottom-right with a 2 px `background` ring and
scales with the avatar (8 / 10 / 12 px).

### Accessibility

- The image needs `alt` text with the person's name; a decorative avatar next to a visible
  name can be `alt=""`.
- Fallback initials are text; ensure they contrast against `muted`.
- Status badges are decorative unless they carry information — then label them ("Online").
- Do not use an avatar as the only clickable target for an action without a label.

---

## 2.6 Avatar Group

**Purpose.** Show a small set of identities as one overlapping row, with a remainder count.

**Use when** 2–5 people are relevant and space is limited.

**Don't use when** the exact membership matters — show a list.

`AvatarGroup` overlaps avatars by 8 px and rings each in `background` so the separation is
visible on any surface. `AvatarGroupCount` renders "+3" and matches the group's avatar size
(24 / 32 / 40 px). Cap at 4 avatars plus the count; more than that is a list.

### Accessibility

- The group needs a summary label: `aria-label="Assigned to Ana, Luis and 3 others"`.
- Individual avatars can be `aria-hidden` inside the group if the summary is present.
- The count is not a button unless it opens the full list; if it does, make it one.

---

## 2.7 Separator

**Purpose.** A hairline that separates regions without adding a surface.

**Use when**
- Two groups need visual separation inside the same surface.
- A toolbar needs a vertical divider.
- A menu needs to separate command groups (menus have their own separator, prefer it).

**Don't use when** spacing alone would do the job. Most separators are unnecessary.

`orientation="horizontal"` is 1 px tall and full width; `vertical` is 1 px wide and
stretches to the container height (`self-stretch`). Color is `border`. It is decorative by
default in Base UI; if it conveys structure, set `role="separator"` semantics explicitly.

---

## 2.8 Skeleton

**Purpose.** Hold the shape of content while it loads, so the layout does not jump.

**Use when** the final layout is known and the wait is longer than ~300 ms.

**Don't use when** the wait is under ~200 ms (a flash of skeleton is worse than nothing) or
the layout is unknown (use a `Spinner` in the region).

### Rules

- Match the final dimensions: same height, same width, same radius.
- Compose skeletons into the real layout — do not center one gray block for a whole page.
- Animate with the built-in `animate-pulse`; do not invent shimmer gradients.
- Respect `prefers-reduced-motion`: pulse is subtle enough to keep, but never add movement.
- Announce loading once with text or `aria-busy` on the region; skeletons themselves are
  `aria-hidden`.

```tsx
<div className="flex items-center gap-3" aria-busy="true" aria-label="Loading runs">
  <Skeleton className="size-8 rounded-full" />
  <div className="flex flex-1 flex-col gap-2">
    <Skeleton className="h-3 w-40" />
    <Skeleton className="h-3 w-24" />
  </div>
</div>
```

---

## 2.9 Progress

**Purpose.** Show how much of a known task is complete.

**Use when** the total is known and progress is meaningful (upload, onboarding, quota).

**Don't use when** the total is unknown — use `Spinner`.

### Parts and geometry

`Progress` · `ProgressTrack` · `ProgressIndicator` · `ProgressLabel` · `ProgressValue`.
Track is 4 px tall, `rounded-full`, `bg-muted`; indicator is `bg-primary` and transitions
width. Label is 14 px medium; value is 14 px muted with `tabular-nums`.

### Rules

- Always show the value as text next to the bar (`ProgressValue` or a caption). A 4 px bar
  is not precise enough to read alone.
- Do not use color to indicate completion; width carries it.
- Never animate progress backwards or fake increments. If the work is indeterminate, use
  `Spinner`.
- For multi-step flows, pair the bar with the step name ("Step 2 of 4").

### Accessibility

- Expose `role="progressbar"` with `aria-valuemin`, `aria-valuemax`, `aria-valuenow`, and
  `aria-label` or `aria-labelledby`.
- Throttle announcements: update `aria-valuenow` at meaningful increments (for example 10%),
  not on every frame.

---

## 2.10 Spinner

**Purpose.** Indeterminate activity: something is happening, duration unknown.

**Use when** the wait is unknown or short, and layout stability is not critical.

**Don't use when** the shape of the result is known (use `Skeleton`) or the total is known
(use `Progress`).

`Spinner` is a 16 px spinning `Loader2` with `role="status"` and `aria-label="Loading"`.
Size it with utilities (`size-3`, `size-5`) rather than a new component. Inside a button,
it replaces the leading icon and the button stays disabled with its label intact.

### Accessibility

- The label is "Loading" by default; override it to be specific ("Saving changes") when
  several spinners can coexist.
- A spinner alone does not announce completion. Announce the result with a `Toast` or by
  updating the surrounding text.
- Respect reduced motion: the rotation is functional, keep it; do not add pulsing rings.

---

## 2.11 Kbd

**Purpose.** Show a keyboard key or shortcut inline with text.

**Use when**
- A tooltip or menu shows its shortcut.
- Documentation needs to name a key.
- A field shows its command shortcut (`⌘K` in a search input).

**Don't use when** the text is not a key ("Press enter" in prose is fine as text).

### Geometry and rules

20 px tall, `rounded-sm`, `bg-muted`, 12 px **sans** text (not mono — keys are labels, not
code), muted foreground. Inside a tooltip it inverts to a translucent background token.
`KbdGroup` joins multiple keys with an 4 px gap.

- Use the platform symbol (`⌘`, `⌥`, `⇧`, `⌃`) on macOS and words (`Ctrl`, `Alt`) on
  Windows/Linux. Do not show both in one string.
- One key per `Kbd`; join with `KbdGroup`.
- Never make `Kbd` interactive.
- The shortcut is a hint: the action must also be reachable by mouse and menu.

---

## 2.12 Empty

**Purpose.** Explain that there is no data, and what to do next.

**Use when** a list, table, search or panel has zero items.

**Don't use when** the region is loading (`Skeleton`) or failed (`Alert` with retry).

### Parts and rules

`Empty` · `EmptyHeader` · `EmptyMedia` · `EmptyTitle` · `EmptyDescription` ·
`EmptyContent`. Dashed border, 24 px padding, centered, max width 384 px for text.

Every empty state answers three questions:

1. **What is empty?** Title: "No runs yet".
2. **Why?** Description: "Runs appear here after you connect a repository."
3. **What now?** One action: "Connect repository" (primary) or a secondary pair.

- Use the `icon` media variant for a quiet 32 px icon tile; skip media for inline empties
  inside a dense panel.
- Do not use an illustration; the system has none and does not need one.
- Search-empty is different from never-created: "No results for 'atlas'" plus "Clear search".
- Empty states are not errors. Keep the tone neutral.

```tsx
<Empty>
  <EmptyHeader>
    <EmptyMedia variant="icon"><InboxIcon /></EmptyMedia>
    <EmptyTitle>No runs yet</EmptyTitle>
    <EmptyDescription>Runs appear here after you connect a repository.</EmptyDescription>
  </EmptyHeader>
  <EmptyContent>
    <Button size="sm">Connect repository</Button>
  </EmptyContent>
</Empty>
```

---

## 2.13 Item

**Purpose.** A compact, repeatable row that is richer than a table row and lighter than a
card: media, title, description, metadata and actions.

**Use when**
- A list of objects needs an icon/avatar, two lines of text, and a trailing action.
- The data does not need column alignment.
- Rows are scannable and similar in structure.

**Don't use when** values must align across rows (use `Table`) or the object needs a large
preview (use `Card`).

### Variants and sizes

| Prop | Values | Effect |
| --- | --- | --- |
| `variant` | `default`, `outline`, `muted` | Transparent, bordered, or muted surface |
| `size` | `default` (10 px padding), `sm`, `xs` | Density; `xs` also tightens gaps |
| `ItemMedia variant` | `default`, `icon`, `image` | Media treatment; `image` is 40/32/24 px |

`ItemGroup` stacks items with 16 px gaps (10 px for `sm`, 8 px for `xs`).
`ItemSeparator` divides rows without a full border. `ItemHeader`/`ItemFooter` span the full
row width for metadata above or below.

### States

Hover (`bg-muted` via links), focus-visible ring, selected (`data-state=selected` or a
checked leading control), disabled (50% opacity). If the whole row is clickable, it is a
link with `render`; do not attach `onClick` to a div.

### Accessibility

- `ItemGroup` is `role="list"`; each `Item` should be a list item or a link.
- The title is the accessible name; the description is supplementary.
- Trailing actions need labels and must not be nested inside the row link.
- Use real headings inside items only when the list is a navigational outline.

---

## 2.14 Scroll Area

**Purpose.** Consistent, styled scrolling for panels and popups.

**Use when**
- A fixed-height region scrolls independently (sidebar content, command list, detail panel).
- You need a scrollbar that matches the theme on every platform.

**Don't use when** the page itself scrolls — let the document scroll.

### Geometry and behavior

The scrollbar is 10 px thick, `rounded-full` thumb in `border`, with a transparent border
gutter. Vertical and horizontal orientations are supported via `orientation` on `ScrollBar`.
The viewport has a focus-visible ring so keyboard scrolling is visible.

### Accessibility

- The viewport must be focusable when it scrolls (`tabIndex={0}`) so keyboard users can
  scroll it.
- Add `aria-label` to the region ("Project list").
- Do not hide the scrollbar entirely; a scrollable region with no affordance is a trap.
- Nested scroll areas are forbidden. One scroll context per axis.

---

## 2.15 Aspect Ratio

**Purpose.** Reserve a fixed shape for media before it loads, preventing layout shift.

**Use when** rendering thumbnails, video posters, maps or previews with a known ratio.

**Don't use when** the content's height is naturally determined by text.

`AspectRatio` takes a numeric `ratio` (for example `16 / 9` or `1`) and sets a CSS
`aspect-ratio`. Child media should be `size-full object-cover`. Common ratios: `16/9`
(video), `4/3` (previews), `1` (avatars, tiles).

### Accessibility

- The container is presentational; the image still needs `alt`.
- A clickable media frame is a link or button wrapping the frame, with a label.
- Cropping with `object-cover` can hide content — provide a full view on click when the
  image carries information.

---

## 3. Rules for this category

1. **Data first, chrome second.** No card inside a card; no shadow on a flat surface.
2. **Align numbers, wrap text.** `tabular-nums` for metrics; truncate with a tooltip.
3. **Every list has four states:** loading, empty, error, populated. Design all four.
4. **Badges are labels, not buttons.** Interactive tags are toggles or links.
5. **Color never carries meaning alone.** Add a word, an icon or a shape.
6. **Skeletons match final geometry.** No centered gray blocks.
7. **One scroll context per axis.** No nested scroll areas.
8. **Tables are semantic.** Real table elements, `scope`, `aria-sort`, `aria-selected`.

---

## 4. Related documents

- [Navigation](./navigation.md) — pagination, breadcrumbs, list shells
- [Feedback](./feedback.md) — alerts, toasts, loading and error states
- [Overlays](./overlays.md) — row actions in menus and dialogs
- [Patterns](../patterns.md) — list, detail and dashboard layouts
- [Foundations](../foundations.md) — chart colors, elevation, radius
