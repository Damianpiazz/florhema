# Layout and advanced

Components that organize space, reveal secondary content, and visualize data. They are
**containers**, not decoration: each one answers a structural question — how much is shown,
who controls the split, or what the numbers mean.

> Files: `desktop/src/components/ui/{accordion,collapsible,resizable,calendar,carousel,chart}.tsx`
> Compositions: Date Picker and Command Palette have no dedicated file — build them from the
> primitives listed here and in [Navigation](./navigation.md#28-command-dialog).
> Patterns: [Composition recipes](../patterns.md#3-composition-recipes)

---

## 1. Choosing the container

| Need | Component | Why |
| --- | --- | --- |
| Several independent sections, one or many open | `Accordion` | Peer sections with shared semantics and arrow-key navigation |
| One secondary region toggled by a control | `Collapsible` | A single disclosure, owned by the surrounding layout |
| User-controlled split between two work areas | `Resizable` | Persistent, keyboard-operable pane sizes |
| Pick a date or a date range | `Calendar` | Full month grid with keyboard model |
| Date entry inside a form | Date Picker (`Popover` + `Calendar` + `Button`) | Compact trigger, calendar on demand |
| Browse a small set of media or cards | `Carousel` | Sequential, swipeable content with explicit controls |
| Quantitative comparison | `Chart` | Series, axes, tooltip and legend built on the token ramp |
| Run any action from the keyboard | Command Palette (`CommandDialog`) | Global search and execution surface |

**Rules of thumb**

- If the content must be visible while the user works elsewhere on the page, none of these
  containers apply. Use normal layout and `Card`.
- If hiding content would make the page harder to scan, do not hide it. Progressive
  disclosure is for secondary detail, not for primary answers.
- Do not nest a disclosure inside another disclosure more than one level deep. Move the
  inner content to a detail view or a dialog instead.

---

## 2. Component index

| Component | One-line purpose |
| --- | --- |
| [Accordion](#21-accordion) | Stack of collapsible sections |
| [Collapsible](#22-collapsible) | Single show/hide region |
| [Resizable](#23-resizable) | User-sized panes |
| [Calendar](#24-calendar) | Month grid for date selection |
| [Date Picker](#25-date-picker) | Popover date field |
| [Carousel](#26-carousel) | Horizontal or vertical slide browser |
| [Chart](#27-chart) | Token-driven data visualization |
| [Command Palette](#28-command-palette) | Global keyboard action surface |

---

## 2.1 Accordion

**Purpose.** A vertical stack of sections where at most a few are expanded at once. It keeps a
long reference page scannable without routing every section to its own screen.

**Use when**
- Settings or preferences split into independent groups.
- FAQ, release notes, or documentation sections of unequal length.
- A summary list where each row expands into detail the user reads in place.
- Advanced options that most users never open, but that must remain discoverable.

**Don't use when**
- The content is primary and always relevant → render it, do not hide it.
- The user must compare two sections side by side → use columns or a table.
- The sections are steps in a sequence → use a form or a stepper-like layout.
- The row is really navigation → use `Sidebar`, `Tabs`, or a link list.

### Anatomy

`Accordion` (root) · `AccordionItem` · `AccordionTrigger` (renders a header with a button) ·
`AccordionContent` (panel).

- Root is a full-width flex column.
- Items are separated by a 1 px bottom border, except the last one.
- Trigger is a full-width row: label left, chevron right, 10 px vertical padding.
- Panel is `text-sm` with 10 px bottom padding and no top padding.
- The chevron swaps from down to up when open; it is decorative, not a second control.

### Variants

There is **one** visual variant: a flush list with hairline dividers. Variation comes from
behavior, not skin.

| Behavior | Prop | Use |
| --- | --- | --- |
| Single open item (default) | none | Most settings groups; keeps the page short |
| Multiple open items | `multiple` | Reference content the user may compare |
| Initially open | `defaultValue={["key"]}` | The section the user came for |
| Controlled | `value` + `onValueChange` | Persisted state or deep links |

```tsx
<Accordion multiple defaultValue={["general"]}>
  <AccordionItem value="general">
    <AccordionTrigger>General</AccordionTrigger>
    <AccordionContent>Workspace name, language and start view.</AccordionContent>
  </AccordionItem>
  <AccordionItem value="advanced">
    <AccordionTrigger>Advanced</AccordionTrigger>
    <AccordionContent>Cache location and diagnostic logging.</AccordionContent>
  </AccordionItem>
</Accordion>
```

> **Base UI, not Radix.** Values are always arrays, even without `multiple`. Use
> `defaultValue={["general"]}`, not `defaultValue="general"`. `onValueChange` receives the
> next array.

### Sizes

There is no `size` prop. The trigger is 40 px tall at the default text size and must not be
compressed: 32 px is the floor for a pointer target, and the label plus 16 px icon already
uses most of it. For dense panels, reduce the number of sections, not the row height.

### States

| State | Treatment |
| --- | --- |
| Closed | Chevron down, muted icon, foreground label |
| Open | Chevron up, foreground label, panel visible |
| Hover | Label underlines; icon stays muted |
| Focus-visible | 3 px `ring-ring/50` plus 1 px `border-ring` on the trigger |
| Disabled (`disabled` on root) | 50% opacity, pointer events removed |
| Reduced motion | Height animation removed; panel appears instantly |

Open and close use the shared 200 ms height animation. Do not add fade or slide on top of it.

### Accessibility

- The pattern follows the ARIA accordion model: each trigger is a button with
  `aria-expanded` and `aria-controls`; each panel is a `region` labelled by its trigger.
- Each trigger is wrapped in a heading (`h3` by default). Place the accordion under an `h2`
  so the document outline stays correct; do not skip levels.
- Keyboard: `Enter`/`Space` toggles, `ArrowDown`/`ArrowUp` moves between headers, `Home` and
  `End` jump to the first and last header.
- Never put a button or link inside `AccordionTrigger`; the whole header is the control.
  Interactive content belongs in the panel.
- For long reference content, set `hiddenUntilFound` on the root so the browser's find-in-page
  can open a closed panel.
- Announce nothing on toggle. The expanded state is already exposed; a live region would be
  noise.

### Composition

- **Settings page:** `h2` section title → `Accordion` → `Field` groups inside panels. Save
  actions stay outside the accordion so they are always visible.
- **Detail sidebar:** accordion of metadata sections under a `Card` header, one item open by
  default.
- **Do not** wrap each item in its own `Card`. The divider list is the canonical form; nested
  cards turn a quiet page into a stack of boxes.

---

## 2.2 Collapsible

**Purpose.** A single region that one control shows and hides. It is the primitive behind
"advanced filters", "show raw payload", and inline settings drawers.

**Use when**
- A form has optional advanced fields that most users skip.
- A read-only view can reveal technical detail (raw JSON, request ID, logs).
- A sidebar section holds secondary filters below the primary ones.
- Content is long but only sometimes needed, and the trigger belongs to the page, not to a
  list of peers.

**Don't use when**
- There are multiple peer sections → `Accordion`.
- The region is a menu, popover, or overlay → use the matching overlay component.
- The user needs the content to persist across navigation → keep it visible or persist the
  open state explicitly.

### Anatomy

`Collapsible` (root) · `CollapsibleTrigger` · `CollapsibleContent` (panel).

The component is intentionally unstyled. Compose the trigger from `Button` or a row with the
same paddings as a list item, and add the container border and radius at the call site.

```tsx
<Collapsible defaultOpen={false} className="rounded-lg border">
  <CollapsibleTrigger
    render={
      <Button variant="ghost" className="w-full justify-between px-3">
        Advanced filters
        <ChevronDownIcon className="size-4 text-muted-foreground" />
      </Button>
    }
  />
  <CollapsibleContent>
    <div className="border-t p-3">
      <Field>…</Field>
    </div>
  </CollapsibleContent>
</Collapsible>
```

### Behavior and motion

- Uncontrolled: `defaultOpen`. Controlled: `open` + `onOpenChange`.
- The panel is removed from the DOM when closed by default. Use `keepMounted` when the
  content holds state that must survive a close (for example a scrolled log).
- `hiddenUntilFound` keeps the content in the DOM with `hidden="until-found"`, letting
  find-in-page reveal it.
- **No height animation is wired for this component.** Show and hide instantly. If a specific
  screen needs motion, add a registered keyframe that consumes
  `--collapsible-panel-height`; do not animate to a hardcoded height.
- Do not rotate the chevron with a spring. A 100 ms transform tied to the open state is
  enough.

### Accessibility

- The trigger is a button with `aria-expanded` and `aria-controls` wired by the primitive.
- Keep the trigger label stable ("Advanced filters"), not "Show more"/"Show less"; the
  expanded state is announced already.
- If the trigger is an icon-only button, it needs an accessible name and a tooltip.
- The panel is not a landmark and gets no `role`. Do not add `aria-live`.

### Composition

- **Filter rail:** primary filters visible, `Collapsible` for "More filters", applied-filter
  count in the trigger label.
- **Detail metadata:** a "Technical details" collapsible at the bottom of a `Card`, closed by
  default, containing `Kbd`, IDs in `font-mono`, and timestamps.
- **Form:** advanced options inside a bordered collapsible below the main fields; validation
  still applies while closed, so surface errors in the trigger when a hidden field is invalid.

---

## 2.3 Resizable

**Purpose.** Two or more panes whose sizes the user controls, with the split persisted between
sessions. This is the desktop split-view primitive.

**Use when**
- A list/detail workspace benefits from a wider list or a wider detail pane.
- A code or log viewer sits beside rendered output.
- A properties inspector can be widened for long values.
- The user returns to the same workspace repeatedly and expects their layout to survive.

**Don't use when**
- The split is fixed by the content (a 240 px sidebar is not resizable).
- The layout is responsive rather than user-controlled → use grid and breakpoints.
- There are more than three panes in one group → use tabs or a workspace layout.
- Resizing would let the user hide the only primary action → constrain `minSize`.

### Anatomy

`ResizablePanelGroup` · `ResizablePanel` · `ResizableHandle`.

- Group fills its container (`h-full w-full`) and lays panes out horizontally by default.
- `orientation="vertical"` stacks panes top to bottom.
- Handle is a 1 px `border` line with a 4 px invisible hit area centered on it.
- `withHandle` adds a visible 24 × 4 px grip; it does not enlarge the pointer target.

### Sizes and constraints

Sizes follow `react-resizable-panels` v4 rules:

| Value | Interpretation | Example |
| --- | --- | --- |
| Number | Pixels | `minSize={240}` |
| String without unit | Percent | `defaultSize="30"` |
| String with unit | That unit | `maxSize="40rem"` |

Always set a `minSize` that keeps the pane usable (240–280 px for a list, 320 px for content).
Set `maxSize` on panes that should never dominate. Use `collapsible` + `collapsedSize` only
when the pane has a dedicated reopen control.

```tsx
<ResizablePanelGroup
  orientation="horizontal"
  defaultLayout={{ list: 32, detail: 68 }}
  onLayoutChanged={(layout) => saveLayout(layout)}
  className="min-h-80 rounded-xl border"
>
  <ResizablePanel id="list" minSize={240} maxSize="45">
    <div className="h-full overflow-auto p-3">…</div>
  </ResizablePanel>
  <ResizableHandle withHandle />
  <ResizablePanel id="detail" minSize={320}>
    <div className="h-full overflow-auto p-4">…</div>
  </ResizablePanel>
</ResizablePanelGroup>
```

### States and behavior

| State | Treatment |
| --- | --- |
| Rest | 1 px `border` line |
| Hover | Cursor changes; grip stays neutral |
| Dragging | Panes update live; no shadow or color flash |
| Focus-visible | Handle shows `ring-1 ring-ring` |
| Disabled | `disabled` on group or handle; cursor stays default |
| Reset | Double-click returns the adjacent pane to its default size |

- Keyboard: focus the handle, then `ArrowLeft`/`ArrowRight` (or `ArrowUp`/`ArrowDown`)
  resize; `Home`/`End` move to the constraint; `Enter` collapses or expands a collapsible
  pane.
- Persist with `defaultLayout` + `onLayoutChanged`. Do not debounce into a store on every
  pixel; the v4 callback already reports completed layout changes.
- `Panel` applies `className` to a nested element. Put scrolling and padding on an inner
  `div` so the pane's flex sizing is not disturbed.
- Handles are 4 px wide on purpose. They are usable with a mouse and fully operable by
  keyboard; do not copy that target size for ordinary buttons.

### Accessibility

- Each handle is a focusable `separator` with `aria-orientation`. Do not remove it from the
  tab order.
- The panes are plain regions. If each pane has a heading, associate it with
  `aria-labelledby`; otherwise the surrounding landmark names the workspace.
- Announce nothing while dragging. Size changes are continuous and would flood a screen
  reader.
- Remember that a keyboard user may never discover the handle: also provide a menu command
  ("Reset layout") in the workspace menu.

### Composition

- **List + detail:** list pane 280–360 px, detail flexible, handle with grip.
- **Editor + preview:** equal split, vertical orientation on narrow windows.
- **Inspector:** detail pane collapsible, toggled from the toolbar; the reopen control must
  remain visible when the pane collapses.
- Do not nest more than one resizable group per axis. Nested splits are hard to operate and
  hard to persist.

---

## 2.4 Calendar

**Purpose.** A month grid for selecting one date, several dates, or a range. It is the visual
picker; the formatted value belongs in an input or trigger beside it.

**Use when**
- The user is choosing a date relative to today and benefits from seeing the month.
- A range needs visual context (scheduling, reporting periods, filters).
- Disabled dates matter (availability, blackout periods, past dates).

**Don't use when**
- The date is known and typed quickly (a birth date, a document date) → use `Input` with a
  date mask, and keep the calendar as an optional picker.
- The value is a time or a duration → use time inputs and selects.
- The user is choosing a time zone → use `Select`, not the calendar.

### Anatomy

`Calendar` wraps `react-day-picker` v10 and `CalendarDayButton`.

- Root: 8 px padding, `w-fit`, transparent inside a card or popover.
- Cells: 28 px square (`--cell-size`), 6 px radius (`--radius-md`).
- Weekday labels: 12.8 px, `muted-foreground`.
- Navigation buttons: 28 px, ghost, chevrons 16 px.
- Selected day: `primary` background, `primary-foreground` text.
- Today (unselected): `muted` background, foreground text.
- Outside days: `muted-foreground`; visible by default.
- Disabled days: 50% opacity, not focusable.

### Selection modes

| Mode | Value type | Use |
| --- | --- | --- |
| `mode="single"` | `Date \| undefined` | Due date, start date |
| `mode="single" required` | `Date` | A field that cannot be empty |
| `mode="multiple"` | `Date[]` | Non-contiguous days (blackout dates) |
| `mode="range"` | `DateRange` | Reporting period, stay dates |

`captionLayout` is `"label"` by default. Use `"dropdown"` only when jumping across years is a
real task; the dropdown adds a second interaction model to the header. Set `startMonth` and
`endMonth` whenever the range is bounded, so the user cannot page into empty decades.

```tsx
<Calendar
  mode="single"
  selected={date}
  onSelect={setDate}
  weekStartsOn={1}
  startMonth={new Date(2024, 0)}
  endMonth={new Date(2027, 11)}
  disabled={{ before: new Date() }}
/>
```

### States

| State | Treatment |
| --- | --- |
| Default day | Transparent, foreground text |
| Hover | Ghost button hover surface (`muted`) |
| Focus-visible | 3 px `ring-ring/50` plus a ring-colored border |
| Selected | `primary` fill, `primary-foreground` text |
| Range start / end | `primary` fill, rounded on the outer edge |
| Range middle | `muted` fill, square edges |
| Today | `muted` fill until selected |
| Disabled | 50% opacity, no hover, not selectable |
| Outside month | Muted text; still selectable unless disabled |

### Accessibility

- The grid exposes a `grid` role with row and column semantics from `react-day-picker`; do not
  rebuild it with divs.
- Keyboard: arrows move by day, `PageUp`/`PageDown` by month, `Shift+PageUp`/`Shift+PageDown`
  by year, `Home`/`End` to week edges, `Enter`/`Space` selects.
- Give the calendar an accessible name via the surrounding `Field`, `Popover` title, or
  `aria-label` ("Report start date").
- Localize the month and weekday names with `locale`; set `weekStartsOn` to match the locale
  (Monday for most of Europe and Latin America).
- Do not rely on color for selection. The `primary` fill plus the `aria-selected` state carry
  the meaning; range middle cells are additionally styled by position.

### Composition

- **Field + popover:** calendar inside `PopoverContent` with `w-auto p-0`, trigger is an
  outline button with a calendar icon and the formatted date.
- **Range filter:** two months side by side on wide windows (`numberOfMonths={2}`), one month
  below `md`.
- **Blackout dates:** `mode="multiple"` is for choosing several dates; use the `disabled`
  matcher for dates the user cannot pick.

---

## 2.5 Date Picker

**Purpose.** A compact form field for a date, composed from `Popover`, `Button`, `Calendar`,
and optionally `Input`. There is no `date-picker.tsx`; the composition is the component.

**Use when**
- A form needs a date but the calendar should not occupy permanent space.
- A filter bar needs a date or range without a full filter panel.
- The user may type a date or pick one.

**Don't use when**
- The date is edited inline in a table row → use a small `Input` or a popover anchored to the
  cell.
- Several dates are edited together → use a dedicated scheduling view.
- The value is "now" or a relative period ("Last 7 days") → use a `Select` of presets.

### Anatomy

- Trigger: `Button variant="outline"` with a 16 px calendar icon and the formatted date.
- Empty state: muted placeholder text ("Pick a date"), never an empty button.
- Content: `PopoverContent className="w-auto p-0"`, aligned to the trigger's start edge.
- Footer (optional): "Clear" as a ghost button; "Today" only when it is a valid shortcut.
- Range: two calendars on wide windows, one on narrow; the trigger shows "Mar 3 – Mar 17".

### Rules

- Format dates for the user's locale (`date-fns` `format(date, "PPP")`), not ISO, in the
  trigger. ISO belongs in the submitted value and in tables of machine data.
- Selecting a single date closes the popover. Selecting a range keeps it open until both
  ends are chosen.
- Never submit an invalid or half-completed range. Disable the apply action until the range
  is complete.
- Provide a clear action when the field is optional; a date picker with no way back to empty
  is a trap.
- Time zones: store the date as a calendar date when time does not matter. Do not shift it
  through UTC and back.

```tsx
const [date, setDate] = React.useState<Date>()
const [open, setOpen] = React.useState(false)

<Popover open={open} onOpenChange={setOpen}>
  <PopoverTrigger
    render={
      <Button variant="outline" className="w-56 justify-start font-normal">
        <CalendarIcon className="size-4 text-muted-foreground" />
        {date ? format(date, "PPP") : <span className="text-muted-foreground">Pick a date</span>}
      </Button>
    }
  />
  <PopoverContent align="start" className="w-auto p-0">
    <Calendar
      mode="single"
      selected={date}
      onSelect={(next) => {
        setDate(next)
        setOpen(false)
      }}
    />
  </PopoverContent>
</Popover>
```

### Accessibility

- The trigger is a button, not an input, unless the user can actually type. Label it with the
  visible `Field` label and expose the current value in its text.
- The popover returns focus to the trigger when it closes.
- Keyboard follows the Calendar model once focus is inside.
- If a typed input is also supported, both paths must write the same value and show the same
  validation message.

---

## 2.6 Carousel

**Purpose.** A sequential browser for a small set of similar items — screenshots, onboarding
cards, media — with explicit previous/next controls.

**Use when**
- There are 3–10 items of the same kind and only one or two fit at a time.
- Each item is optional to view; order matters but skipping is allowed.
- A gallery needs swipe on touch devices and buttons on desktop.

**Don't use when**
- The items are primary navigation → use `Tabs` or a list.
- The user must see all items to compare them → use a grid.
- There is one item → no carousel.
- Content auto-advances and carries meaning → do not auto-advance at all. If a marketing-like
  auto-play is ever required, it needs a visible pause control and must stop on hover/focus.

### Anatomy

`Carousel` · `CarouselContent` · `CarouselItem` · `CarouselPrevious` · `CarouselNext`.

- Root is `role="region"` with `aria-roledescription="carousel"`.
- Each item is a slide group; default width is `basis-full`.
- Gap is 16 px, implemented as padding on each item.
- Previous/next are 28 px outline icon buttons, circular, vertically centered, offset 48 px
  outside the content.
- Buttons disable at the bounds unless `loop` is enabled.
- No dots are included. Add them only when there are more than four slides, driven by
  `setApi` + `api.scrollTo(index)`.

### Options

| Option | Effect | Guidance |
| --- | --- | --- |
| `opts={{ align: "start" }}` | Aligns slides to the start edge | Use for card rows |
| `opts={{ loop: true }}` | Wraps at the ends | Only for galleries, never for steps |
| `opts={{ slidesToScroll: 2 }}` | Advances two at a time | Match the visible count |
| `orientation="vertical"` | Stacks and scrolls vertically | Rare; keep controls visible |
| `setApi` | Exposes the Embla API | Needed for dots or external controls |
| `plugins` | Embla plugins | None are installed by default; add only with a UX reason |

```tsx
<Carousel opts={{ align: "start" }} className="w-full max-w-2xl px-12">
  <CarouselContent>
    {shots.map((shot) => (
      <CarouselItem key={shot.id} className="md:basis-1/2">
        <Card>…</Card>
      </CarouselItem>
    ))}
  </CarouselContent>
  <CarouselPrevious />
  <CarouselNext />
</Carousel>
```

The `px-12` on the root reserves room for the offset buttons. Without it, the controls overlap
the page gutter or get clipped. In narrow containers, override the button position to
`left-2`/`right-2` instead of removing the controls.

### States and behavior

| State | Treatment |
| --- | --- |
| At start | Previous disabled |
| At end | Next disabled (unless looping) |
| Hover | Buttons use the standard outline hover |
| Focus-visible | Standard 3 px ring on the buttons |
| Dragging | Content follows the pointer; no snap beyond the configured alignment |
| Reduced motion | Dragging still works; programmatic scrolling jumps instead of animating |

Keyboard: `ArrowLeft`/`ArrowRight` scroll while focus is inside the carousel. The buttons are
reachable by `Tab`. Do not trap focus.

### Accessibility

- Give the region an accessible name: `aria-label="Screenshots"` on `Carousel`.
- The built-in buttons include `sr-only` labels ("Previous slide", "Next slide"); if you
  replace them, keep the labels.
- If slides auto-advance (not recommended), announce the current slide and provide pause.
- Images need meaningful `alt` text; decorative images use `alt=""`. Do not put essential
  copy only inside an image.
- Slide content must remain operable when off-screen: links are still in the tab order, which
  is why carousels with many links are a poor choice for navigation.

### Composition

- **Media gallery:** one slide per image, loop off, counter in the toolbar.
- **Card row:** two or three cards visible, `align: "start"`, no loop.
- **Onboarding:** fixed steps, no loop, "Skip" and "Continue" inside each slide; the carousel
  is not the only way to finish.

---

## 2.7 Chart

**Purpose.** Show quantitative change or comparison using a small set of neutral series. The
chart layer wraps Recharts with the semantic chart tokens so light and dark mode stay correct
without per-chart colors.

**Use when**
- The user needs trend, distribution, or comparison over time.
- A dashboard summarizes activity and the numbers need visual context.
- A report shows a series that is also available as a table.

**Don't use when**
- A single number is enough → use a stat block or `Item`.
- The data is categorical with more than five series → use a table or small multiples.
- Precision matters more than shape → put the table first and the chart second.
- The chart would encode identity by color alone → add markers or direct labels.

### Anatomy

`ChartContainer` · `ChartConfig` · `ChartTooltip` + `ChartTooltipContent` ·
`ChartLegend` + `ChartLegendContent` · `ChartStyle` (internal).

- `ChartContainer` owns the responsive wrapper, the `data-chart` scope, and the generated
  `--color-<key>` variables.
- `ChartConfig` maps each data key to a label, an optional icon, and a color (`color`) or a
  per-theme pair (`theme`).
- The default box is `aspect-video`; override height with a documented step (`h-64`, `h-80`).
- Grid lines are `border/50`; axis labels are `muted-foreground` at 12 px.
- Tooltip is a popover surface on the elevated layer, with 12 px text.
- Legend is centered, 12 px items, 8 px swatches.

### Series colors

Use the chart ramp, strongest first. `chart-1` is always the primary series in both modes.

| Series | Token | Use |
| --- | --- | --- |
| Primary | `var(--chart-1)` | The metric the chart is about |
| Secondary | `var(--chart-2)` | A comparable series |
| Tertiary | `var(--chart-3)` | A third series |
| Fill | `var(--chart-4)` | Areas, stacks, low emphasis |
| Band | `var(--chart-5)` | Background bands, targets |

Never introduce a chromatic series. If two series need more separation, change the mark
(line vs dashed vs area) or label them directly.

```tsx
const chartConfig = {
  runs: { label: "Runs", color: "var(--chart-1)" },
  failed: { label: "Failed", color: "var(--chart-3)" },
} satisfies ChartConfig

<ChartContainer config={chartConfig} className="h-64 w-full">
  <BarChart accessibilityLayer data={data}>
    <CartesianGrid vertical={false} />
    <XAxis dataKey="month" tickLine={false} axisLine={false} tickMargin={8} />
    <ChartTooltip content={<ChartTooltipContent indicator="line" />} />
    <ChartLegend content={<ChartLegendContent />} />
    <Bar dataKey="runs" fill="var(--color-runs)" radius={4} />
    <Bar dataKey="failed" fill="var(--color-failed)" radius={4} />
  </BarChart>
</ChartContainer>
```

Referencing `var(--color-runs)` (the key), not the token directly, is what lets `ChartConfig`
theme overrides work. When a series must shift emphasis between modes, use the `theme` form:

```tsx
const config = {
  runs: {
    label: "Runs",
    theme: { light: "var(--chart-1)", dark: "var(--chart-2)" },
  },
} satisfies ChartConfig
```

### Rules

- Maximum five series, including fills. Beyond that, split the chart.
- Label axes with units. A number without a unit is not a chart, it is decoration.
- Start bar and area charts at zero. Line charts may zoom the value axis only when the
  baseline is labelled.
- Use `ChartTooltipContent` so values are formatted with `tabular-nums` and the series label
  comes from the config.
- Empty data renders an `Empty` block, not an empty grid.
- Loading renders a `Skeleton` with the chart's final height to avoid layout shift.
- Do not put a chart inside a `Collapsible` that starts closed; the container cannot measure
  itself and renders at the initial fallback size until reopened.

### Accessibility

- A chart is not a table. Always provide the same data as text: a caption summary for one or
  two figures, a `Table` for anything the user must inspect.
- Pass `accessibilityLayer` to the Recharts root when the chart should be explorable with the
  keyboard, and keep the surrounding heading and summary in the reading order.
- Do not encode a category by shade alone. Add direct labels, markers, or a legend with text.
- Tooltips must not be the only place a value exists. The table or summary carries it too.
- Respect `prefers-reduced-motion`; do not animate bars or lines on every mount.

### Composition

- **Dashboard card:** `Card` header with title + period `Select`; chart body `h-64`; footer
  with the table link.
- **Report section:** chart plus table, chart first on wide screens, table first on narrow.
- **Sparkline:** no axes, no legend, one series, `h-12`; the numeric value sits beside it.

---

## 2.8 Command Palette

**Purpose.** A global, keyboard-first surface to search and run any action or navigate
anywhere. It is a composition of `CommandDialog` (see
[Navigation §2.8](./navigation.md#28-command-dialog)) with an application-level registry.

**Use when**
- The app has more than a handful of screens or actions.
- Power users work with the keyboard and expect `⌘K` / `Ctrl+K`.
- Actions are otherwise buried in menus or settings.

**Don't use when**
- There is a single search field on one page → use `Input` with search semantics.
- The action needs parameters or a confirmation → open a dialog or a form after the palette
  closes.
- The app is a single-screen tool with three actions → the palette adds ceremony.

### Structure

| Group | Contents | Limit |
| --- | --- | --- |
| Go to | Screens, recent projects, saved views | 5 |
| Actions | Create, import, export, toggle theme | 8 |
| Recent | Last commands actually run, most recent first | 5 |

- Input: 32 px tall, search icon, placeholder "Search commands…", `aria-label` when the
  placeholder is the only visible label.
- List: `max-h-72`, scrolls; group headings are 12 px medium muted.
- Item: 16 px icon, label, optional `CommandShortcut`; selected item gets `bg-muted` and a
  check icon replaces the shortcut.
- Empty: "No commands match “query”." plus a hint such as "Try “export” or “settings”."
- Footer: `Kbd` hints for `↑↓` navigate, `↵` run, `Esc` close.

### Behavior

- The shortcut opens the palette from anywhere except inside a text field that owns the
  combination. On macOS show `⌘K`, on Windows/Linux `Ctrl+K`.
- Opening focuses the input and resets the query. Closing returns focus to the previously
  focused element.
- `ArrowUp`/`ArrowDown` move the active option, `Enter` runs it, `Esc` closes, `Tab` stays
  inside the dialog.
- Running a command closes the palette first. If the command opens a dialog, open it after
  the palette's exit so two focus traps never overlap.
- Destructive commands are allowed in the palette only if they then open the standard
  `AlertDialog` confirmation. Never delete directly from a command item.
- Store recents per user, cap at five, and deduplicate by command id.

```tsx
<CommandDialog open={open} onOpenChange={setOpen}>
  <CommandInput placeholder="Search commands…" aria-label="Search commands" />
  <CommandList>
    <CommandEmpty>No commands match.</CommandEmpty>
    <CommandGroup heading="Go to">
      <CommandItem onSelect={() => go("/projects")}>
        <FolderIcon /> Projects <CommandShortcut>G P</CommandShortcut>
      </CommandItem>
    </CommandGroup>
    <CommandGroup heading="Actions">
      <CommandItem onSelect={() => createProject()}>
        <PlusIcon /> New project <CommandShortcut>⌘N</CommandShortcut>
      </CommandItem>
    </CommandGroup>
  </CommandList>
</CommandDialog>
```

### Accessibility

- `CommandDialog` already provides a visually hidden title and description; do not remove
  them.
- The input and list follow the combobox/listbox model from `cmdk`; keep `CommandItem`
  labels as text so they are announced.
- Announce the result count only if it changes usefully; `cmdk` handles the active option.
- Every command must also exist in a visible menu or shortcut. The palette is an accelerator,
  never the only path to an action.
- Do not use `aria-keyshortcuts` for combinations the app does not actually handle.

---

## 3. Rules for this category

1. **Disclosure is earned.** Hide content only when it is secondary, long, or infrequently
   needed. Primary answers stay visible.
2. **One control per region.** An accordion item has one trigger; a collapsible has one
   trigger; a resizable split has one handle per boundary.
3. **No nested cards.** Use dividers and spacing inside these containers, not stacked
   surfaces.
4. **Persist what the user adjusts.** Accordion open state, resizable layout, and chosen date
   range should survive navigation when the screen is part of a workflow.
5. **Measure, then animate.** Height animations consume the primitive's measured variable;
   never hardcode a panel height.
6. **Data has a text equivalent.** Every chart ships with a summary or table.
7. **Keyboard parity.** Every pointer interaction in this category has a keyboard path, and
   every focusable control has a visible ring.

---

## 4. Related documents

- [Foundations](../foundations.md) — chart ramp, elevation, motion, radius.
- [Forms](./forms.md) — `Field`, `Input`, `Popover` triggers, validation.
- [Navigation](./navigation.md#28-command-dialog) — `Command`, `CommandDialog`, `Sidebar`.
- [Data display](./data-display.md) — `Card`, `Table`, `Empty`, `Skeleton`, `Kbd`.
- [Overlays](./overlays.md) — `Popover`, `Dialog`, focus and dismissal rules.
- [Patterns](../patterns.md#3-composition-recipes) — dashboard, detail, and list layouts.
