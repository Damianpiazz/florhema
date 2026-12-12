# Patterns

Patterns are the repeatable answers to product questions: where an action lives, how a list
behaves when it is empty, what a destructive flow asks before it deletes. Components are the
vocabulary; this document is the grammar.

> Tokens: [Foundations](./foundations.md) · Components:
> [Actions](./components/actions.md) · [Forms](./components/forms.md) ·
> [Navigation](./components/navigation.md) · [Data display](./components/data-display.md) ·
> [Feedback](./components/feedback.md) · [Overlays](./components/overlays.md) ·
> [Layout and advanced](./components/layout-advanced.md)

---

## 1. Usage decision matrix

### 1.1 By task

| The user needs to… | Use | Not |
| --- | --- | --- |
| Create or edit a record in place | `Dialog` (short form) or a page (long form) | A sheet for a three-field form |
| Edit one field from a list | Inline `Input`, or a `Popover` anchored to the cell | A full dialog per cell |
| Confirm an irreversible action | `AlertDialog` | `Dialog`, toast, or browser `confirm()` |
| Undo a reversible action | Do it, then `Toast` with Undo | A confirmation dialog |
| Pick one of 2–5 mutually exclusive options | `RadioGroup` (form) or `ToggleGroup` (view state) | A `Select` with three items |
| Pick one of many options | `Select` or `Combobox` | A long radio list |
| Pick several options | `Checkbox` group or multi-select `Combobox` | A multi-select native list box |
| Answer a short guided sequence | `Questionnaire` | A wall of fields on one page |
| Pick a date | Date Picker (`Popover` + `Calendar`) | Three number inputs |
| Search a large dataset | `InputGroup` with search icon, debounced | A `Command` palette scoped to the page |
| Run any command from the keyboard | Command Palette (`⌘K`) | A hidden shortcut with no UI |
| Move between peer sections | `Tabs` | `Accordion` for page navigation |
| Move between screens | `Sidebar` + `Breadcrumb` | Tabs |
| Show secondary detail without leaving | `Sheet` (side) or `Popover` (small) | A nested dialog |
| Explain an icon-only control | `Tooltip` | A permanent caption under every icon |
| Show a transient result | `Toast` | `Alert` that the user must dismiss |
| Show a blocking problem | `Alert variant="destructive"` | A toast that disappears |
| Show progress of a known task | `Progress` | An indefinite `Spinner` |
| Show first-load placeholders | `Skeleton` | A centered spinner over the whole app |
| Compare records | `Table` + `Pagination` | A grid of cards for dense data |
| Inspect one record | Detail page, or `Sheet` for a quick peek | A dialog with tabs and a table inside |
| Let the user size panes | `Resizable` | A fixed split with no control |
| Show a quantity over time | `Chart` + table equivalent | A chart with no text alternative |

### 1.2 By content shape

| Content | Best container | Why |
| --- | --- | --- |
| One short decision | `AlertDialog` | Blocks, names the consequence, two actions |
| A short form (1–5 fields) | `Dialog` | Keeps context, one primary action |
| A long form or wizard | Page or `Sheet` | Needs room, scrolling and validation summary |
| Peer views of one record | `Tabs` | Same context, different slice |
| Several independent sections | `Accordion` | Scannable, one or many open |
| One optional region | `Collapsible` | The trigger belongs to the page |
| Small contextual detail | `Popover` or `HoverCard` | Anchored, dismissible, no navigation |
| Media or a small card set | `Carousel` | Sequential, explicit controls |
| Dense records | `Table` | Alignment, sorting, comparison |
| One record's full data | Detail layout | Space for metadata, relations, actions |
| Numbers over time | `Chart` + `Table` | Shape first, precision on demand |

### 1.3 The overlay ladder

Each step adds commitment, focus, and screen coverage. Choose the **lowest** step that solves
the problem.

| Step | Component | Dismissal | Use for |
| --- | --- | --- | --- |
| 1 | Inline `Alert` / `FieldError` | Resolves with the condition | Validation, permission, failed region |
| 2 | `Tooltip` | Pointer/focus leave, `Esc` | A name or a hint, never essential content |
| 3 | `Popover` | Outside click, `Esc`, explicit close | Short forms, filters, date picking |
| 4 | `Sheet` | Close button, `Esc`, backdrop | Side detail, long filters, mobile nav |
| 5 | `Dialog` | Close, `Esc`, backdrop (unless dirty) | A focused create/edit task |
| 6 | `AlertDialog` | Explicit choice only | Irreversible or high-impact confirmation |
| 7 | Page | Navigation | A full workflow with its own URL and state |

Rules:

- **Never skip a step for convenience.** A date picker is not a dialog. A delete confirmation
  is not a toast.
- **Never stack two modals.** If a dialog needs another dialog, the flow belongs on a page or
  in a sheet.
- A higher step must return focus to the element that opened it.

---

## 2. Composition principles

### 2.1 One primary action

A view, dialog, sheet, or card footer has **at most one** `default` (primary) button. Every
other action is `outline`, `secondary`, `ghost`, or `link`.

| Surface | Primary | Neighbors |
| --- | --- | --- |
| Page header | Create / Save | Export (`outline`), overflow (`ghost`) |
| Dialog footer | Confirm | Cancel (`outline`), destructive (`destructive`, last) |
| Form footer | Save | Cancel (`outline`), Reset (`ghost`) |
| Empty state | Create | Learn more (`link`) |
| Toolbar | One contextual action | Filters, search, view switch |

If two actions feel equally primary, the screen is asking two questions. Split it or demote
one.

### 2.2 Layers and focus

- Every overlay has a title. `DialogTitle` and `SheetTitle` are mandatory; use `sr-only` when
  the design has no visible title.
- A description is strongly recommended. It becomes `aria-describedby` and tells the user why
  the layer exists.
- Focus moves into the layer on open, stays trapped while it is modal, and returns to the
  trigger on close.
- The least destructive action receives initial focus in confirmations; the first meaningful
  field receives it in forms.
- Background content is inert. Do not allow scroll or tabbing behind an overlay.
- Pointer dismissal is a privilege, not a default: disable it while a form is dirty or a
  request is pending.

### 2.3 Label, hint, error

Every field has, in this order:

1. a visible `FieldLabel` associated with the control,
2. the control,
3. either a `FieldDescription` (helper) **or** a `FieldError` — never both at once,
4. an optional inline action (unit, clear, reveal) inside the control.

| Element | Token | Rule |
| --- | --- | --- |
| Label | `text-sm font-medium text-foreground` | Above the control, 8 px gap |
| Helper | `text-sm text-muted-foreground` | Explains format or consequence, not restates the label |
| Error | `text-sm text-destructive`, `role="alert"` | States cause and fix; replaces helper |
| Required | Text "Required" or a marker with a legend | Never a bare asterisk |
| Optional | The word "Optional" | Preferred over marking everything required |

Placeholders are examples, never labels. A placeholder disappears on input and fails
contrast requirements when used as the only label.

### 2.4 Density and rhythm

| Relationship | Space |
| --- | --- |
| Icon to its label | 8 px (`gap-2`) |
| Label to control | 8 px (`gap-2` in `Field`) |
| Field to field | 20 px (`FieldGroup` default) |
| Form section to section | 32 px (`gap-8`) plus a `Separator` or heading |
| Page header to content | 24 px |
| Card padding | 16 px (`size="sm"` 12 px) |
| Content page padding | 24 px desktop, 16 px below `md` |
| Toolbar to list | 16 px |
| Table row height | 40–44 px |
| Action row | 8 px gaps, one size |

Use spacing to group, borders to separate regions, and elevation only for floating layers.

### 2.5 State ownership

- **Components** own hover, focus-visible, active, disabled, checked, open and highlighted
  states. Do not re-implement them with `className`.
- **Screens** own empty, loading, error, no-results, permission and partial-data states.
- **The app shell** owns theme, global shortcuts, toasts and the command palette.
- **The server** owns truth. Optimistic UI must have a rollback path.

---

## 3. Composition recipes

### 3.1 App shell

The shell is the frame every screen lives in: a collapsible sidebar, a compact top bar, and
one scrolling content region.

```tsx
<SidebarProvider className="h-svh overflow-hidden">
  <a
    href="#main-content"
    className="sr-only focus:not-sr-only focus:absolute focus:top-3 focus:left-3 focus:z-50 focus:rounded-lg focus:bg-background focus:px-3 focus:py-2 focus:text-sm focus:ring-3 focus:ring-ring/50"
  >
    Skip to content
  </a>

  <AppSidebar />

  <SidebarInset id="main-content" className="min-w-0">
    <header className="flex h-12 shrink-0 items-center gap-2 border-b px-3">
      <SidebarTrigger />
      <Separator orientation="vertical" className="h-4" />
      <Breadcrumb>{/* current location */}</Breadcrumb>

      <div className="ml-auto flex items-center gap-1">
        <Button variant="ghost" size="sm" onClick={openPalette}>
          <SearchIcon />
          <span className="hidden md:inline">Search</span>
          <Kbd>⌘K</Kbd>
        </Button>
        <ThemeToggle />
        <UserMenu />
      </div>
    </header>

    <div className="min-h-0 flex-1 overflow-y-auto p-6">{children}</div>
  </SidebarInset>
</SidebarProvider>
```

| Region | Metric | Rule |
| --- | --- | --- |
| Sidebar expanded | 16 rem | Default on desktop |
| Sidebar icon rail | 3 rem | `collapsible="icon"`; labels become tooltips |
| Sidebar mobile | 18 rem | Opens as a sheet, focus moves inside |
| Top bar | 48 px (`h-12`) | One row; no page title here |
| Content padding | 24 px | 16 px below `md` |
| Content width | Full width | Reading/form screens cap at 32–48 rem |

Rules:

- `SidebarInset` already renders `<main>`. Do not nest another `main`; use a `div` for the
  scroll region.
- A screen has exactly one `h1`, inside its page header, not in the top bar.
- The top bar holds global affordances only: navigation trigger, breadcrumb, search, theme,
  account. Page actions belong to the page header.
- The sidebar collapses with `⌘B` / `Ctrl+B`; the trigger must remain visible when collapsed.
- The skip link is the first focusable element and targets the scroll region.

### 3.2 Page header

The page header answers three questions in order: where am I, what is this, what can I do.

```tsx
<div className="flex flex-col gap-4">
  <Breadcrumb>
    <BreadcrumbList>
      <BreadcrumbItem><BreadcrumbLink href="/projects">Projects</BreadcrumbLink></BreadcrumbItem>
      <BreadcrumbSeparator />
      <BreadcrumbItem><BreadcrumbPage>Q4 launch</BreadcrumbPage></BreadcrumbItem>
    </BreadcrumbList>
  </Breadcrumb>

  <div className="flex flex-wrap items-start justify-between gap-3">
    <div className="flex min-w-0 flex-col gap-1">
      <h1 className="truncate text-heading-lg text-foreground">Q4 launch</h1>
      <p className="text-body-sm text-muted-foreground">
        12 runs · Updated 4 minutes ago
      </p>
    </div>

    <div className="flex shrink-0 items-center gap-2">
      <Button variant="outline" size="sm">Export</Button>
      <Button size="sm">New run</Button>
      <DropdownMenu>{/* overflow */}</DropdownMenu>
    </div>
  </div>

  <Tabs>{/* optional peer views */}</Tabs>
</div>
```

- Breadcrumb only when the screen is nested. A top-level screen starts with the `h1`.
- Title uses `heading-lg` (24 px); reserve `heading-xl` for dashboard-level landing screens.
- Metadata line: one line, `text-body-sm text-muted-foreground`, separated by `·`. Truncate
  before wrapping.
- Actions: two visible buttons maximum plus an overflow menu. Exactly one primary.
- Do not put the page header inside a `Card`. It is page structure, not a content block.
- On narrow windows, actions wrap below the title and keep their order.

### 3.3 List layout

A list screen is a toolbar, a table, and a footer. The toolbar owns search and filters; the
footer owns pagination; the table owns the records.

```tsx
<div className="flex flex-col gap-4">
  <div className="flex flex-wrap items-center gap-2">
    <InputGroup className="w-full sm:w-64">
      <InputGroupInput placeholder="Search runs…" aria-label="Search runs" />
      <InputGroupAddon><SearchIcon /></InputGroupAddon>
    </InputGroup>

    <Select>{/* status filter */}</Select>
    <Button variant="outline" size="sm">
      <SlidersHorizontalIcon /> Filters
    </Button>

    <div className="ml-auto flex items-center gap-2">
      <ToggleGroup>{/* table / grid */}</ToggleGroup>
      <Button size="sm">New run</Button>
    </div>
  </div>

  <Card>
    <CardHeader>
      <CardTitle>Runs</CardTitle>
      <CardDescription>128 runs in this workspace</CardDescription>
    </CardHeader>

    <CardContent className="p-0">
      <Table>
        <TableHeader>{/* columns */}</TableHeader>
        <TableBody>{/* rows */}</TableBody>
      </Table>
    </CardContent>

    <CardFooter className="justify-between gap-3">
      <p className="text-sm text-muted-foreground">1–25 of 128</p>
      <Pagination>{/* pages */}</Pagination>
    </CardFooter>
  </Card>
</div>
```

| State | Treatment |
| --- | --- |
| Loading | 5–8 `Skeleton` rows at the final row height; header stays |
| Empty (no records) | `Empty` inside the table region with one create action |
| No results (filtered) | `Empty` with "No runs match these filters" and Clear filters |
| Error | `Alert variant="destructive"` above the table with Retry; keep filters |
| Selection | A selection bar replaces the toolbar: count, bulk actions, Clear |
| Stale | Subtle "Refreshing…" `Spinner` in the header; keep the old rows visible |

Rules:

- Search is debounced (~200 ms) and never clears filters.
- Sorting is a table-header button with `aria-sort`; the active sort is visible, not implied.
- Row actions live in an overflow `DropdownMenu` at the row end. The trigger is always
  keyboard reachable even if it only appears on hover.
- `TableCell` is `whitespace-nowrap` by default. For a description column, explicitly allow
  wrapping (`whitespace-normal`) and cap it to two lines.
- Pagination uses `PaginationLink isActive` for the current page; `aria-current="page"` is
  built in. Do not hide page numbers behind "Load more" for a desktop data table.
- Bulk actions that delete require the destructive flow in [§3.7](#37-dialog-and-destructive-flow).
- Do not put a second scroll container inside the page scroll region unless the table header
  is sticky and the table has a fixed height.

### 3.4 Detail layout

A detail screen gives one record room to breathe: identity, actions, peer views, and metadata.

```tsx
<div className="flex flex-col gap-6">
  <PageHeader />

  <Tabs defaultValue="overview">
    <TabsList>
      <TabsTrigger value="overview">Overview</TabsTrigger>
      <TabsTrigger value="activity">Activity</TabsTrigger>
      <TabsTrigger value="settings">Settings</TabsTrigger>
    </TabsList>

    <TabsContent value="overview" className="mt-4">
      <div className="grid gap-6 lg:grid-cols-[minmax(0,1fr)_18rem]">
        <div className="flex min-w-0 flex-col gap-6">
          {/* main content */}
        </div>
        <aside className="flex flex-col gap-4 lg:sticky lg:top-6 lg:self-start">
          <Card size="sm">{/* metadata */}</Card>
          <Card size="sm">{/* relations */}</Card>
        </aside>
      </div>
    </TabsContent>
  </Tabs>
</div>
```

| Region | Content |
| --- | --- |
| Breadcrumb | Parent list → record |
| Header | Title, status `Badge`, metadata line, actions |
| Tabs | Peer views of the same record, not steps |
| Main column | Description, form, activity, related table |
| Aside | Metadata, owner, timestamps, links, danger zone |

- The aside is 18 rem and sticky on `lg`+; below `lg` it stacks under the main column.
- Long values wrap; IDs, paths, and timestamps use `font-mono` at 12–13 px.
- Destructive actions live at the **bottom** of the aside (or in the overflow menu), after a
  separator, never beside the primary action.
- If edits are explicit, keep a sticky footer with Cancel/Save or guard navigation with the
  unsaved-changes confirmation.
- Empty tabs are removed, not shown with "Nothing here yet" as a permanent state.

### 3.5 Dashboard layout

A dashboard is a hierarchy, not a grid of equal cards. One question dominates; supporting
numbers and one trend answer the next question.

```tsx
<div className="flex flex-col gap-4">
  <div className="grid grid-cols-1 gap-4 md:grid-cols-2 xl:grid-cols-12">
    <Card className="xl:col-span-3">{/* KPI 1 */}</Card>
    <Card className="xl:col-span-3">{/* KPI 2 */}</Card>
    <Card className="xl:col-span-3">{/* KPI 3 */}</Card>
    <Card className="xl:col-span-3">{/* KPI 4 */}</Card>

    <Card className="xl:col-span-8">
      <CardHeader>
        <CardTitle>Runs over time</CardTitle>
        <CardDescription>Last 30 days</CardDescription>
        <CardAction><Select>{/* period */}</Select></CardAction>
      </CardHeader>
      <CardContent>{/* Chart, h-64 */}</CardContent>
    </Card>

    <Card className="xl:col-span-4">{/* breakdown */}</Card>
    <Card className="xl:col-span-12">{/* recent table */}</Card>
  </div>
</div>
```

| Block | Span | Rule |
| --- | --- | --- |
| KPI | 3 of 12 | Four is the maximum; one number + label + delta |
| Primary chart | 8 of 12 | One per dashboard, tallest block |
| Secondary | 4 of 12 | Breakdown, list, or a second small chart |
| Table | 12 of 12 | Recent records, 5–10 rows, link to the full list |

- KPI values use `text-heading-lg` and `tabular-nums`; deltas use an arrow icon plus text, not
  color alone.
- The period selector lives in the card header that it controls, not in the page header.
- Every chart has a text equivalent (`Table` or a summary sentence).
- Loading uses skeletons with the same heights as the final blocks. Never collapse the grid
  while loading.
- A first-run dashboard shows one `Empty` with the setup action, not eight zeroed cards.
- No gradients, no decorative illustrations, no "hero" band. This is a work surface.

### 3.6 Form layout

Forms are single-column by default. The label sits above the control, the helper below it, and
the actions sit at the end of the flow.

```tsx
<form className="flex max-w-lg flex-col gap-8" onSubmit={handleSubmit}>
  <section className="flex flex-col gap-4">
    <div className="flex flex-col gap-1">
      <h2 className="text-heading-sm">Project details</h2>
      <p className="text-body-sm text-muted-foreground">
        This information appears in the workspace.
      </p>
    </div>

    <FieldGroup>
      <Field data-invalid={!!errors.name}>
        <FieldLabel htmlFor="name">Name</FieldLabel>
        <Input id="name" aria-invalid={!!errors.name} aria-describedby="name-help" />
        {errors.name ? (
          <FieldError id="name-help">{errors.name.message}</FieldError>
        ) : (
          <FieldDescription id="name-help">Short and recognizable.</FieldDescription>
        )}
      </Field>
    </FieldGroup>
  </section>

  <Separator />

  <div className="flex items-center justify-end gap-2">
    <Button type="button" variant="outline">Cancel</Button>
    <Button type="submit" disabled={isPending}>
      {isPending && <Spinner />}
      Save changes
    </Button>
  </div>
</form>
```

| Concern | Rule |
| --- | --- |
| Width | 32 rem (`max-w-lg`) for one-column forms; 48 rem for two-column settings |
| Columns | Two only for short, related fields; collapse below `md` |
| Sections | `h2` + description, 32 px apart, `Separator` between groups |
| Field gap | 20 px (`FieldGroup`), 8 px label→control |
| Actions | Right-aligned, Cancel (`outline`) before Save (`default`) |
| Validation timing | On blur first, all on submit, clear on input once valid |
| Error summary | `Alert` at the top when more than three fields fail; focus the first invalid |
| Required | Mark the minority; explain the marker once at the top |
| Autosave | Settings only, with a quiet "Saved" timestamp; explicit forms keep Save |
| Unsaved guard | Intercept navigation/close and offer Discard / Keep editing |

- Pressing `Enter` submits a single-line form. Textareas keep `Enter` for newlines.
- Disable Save only while submitting, not because the form is untouched; users need to see
  that saving is possible.
- Show request errors inside the form, above the actions, and keep the entered values.
- The destructive alternative (Delete project) is a separate zone below a `Separator`, not a
  third button in the action row.

### 3.7 Dialog and destructive flow

**Button + Dialog.** Trigger with a primary button, edit in isolation, return focus on close.

```tsx
const [open, setOpen] = React.useState(false)
const [pending, setPending] = React.useState(false)
const [error, setError] = React.useState<string>()

async function onSubmit(event: React.FormEvent) {
  event.preventDefault()
  setPending(true)
  setError(undefined)
  try {
    await createProject(values)
    setOpen(false)
    toast.add({ title: "Project created", type: "success" })
  } catch {
    setError("Could not create the project. Check your connection and try again.")
  } finally {
    setPending(false)
  }
}

<Dialog open={open} onOpenChange={setOpen}>
  <DialogTrigger render={<Button />}>New project</DialogTrigger>
  <DialogContent disablePointerDismissal={pending}>
    <DialogHeader>
      <DialogTitle>New project</DialogTitle>
      <DialogDescription>Create a workspace for this initiative.</DialogDescription>
    </DialogHeader>

    {error && (
      <Alert variant="destructive">
        <AlertTitle>Could not save</AlertTitle>
        <AlertDescription>{error}</AlertDescription>
      </Alert>
    )}

    <form onSubmit={onSubmit} className="flex flex-col gap-4">
      <Field>…</Field>
      <DialogFooter>
        <DialogClose render={<Button type="button" variant="outline" />}>Cancel</DialogClose>
        <Button type="submit" disabled={pending}>
          {pending && <Spinner />}
          Create project
        </Button>
      </DialogFooter>
    </form>
  </DialogContent>
</Dialog>
```

- The dialog stays open while submitting and while showing an error.
- Cancel closes immediately when the form is untouched. When it is dirty, ask before
  discarding; do not let a stray backdrop click erase work.
- The primary action is last in DOM order and matches the visual position.
- On success, close, toast, and move focus to a sensible place (the new row or the list
  heading), not back to a stale trigger inside a closed layer.

**AlertDialog + destructive.** A confirmation that names the object, the consequence, and the
way out.

```tsx
<AlertDialog>
  <AlertDialogTrigger render={<Button variant="destructive">Delete project</Button>} />
  <AlertDialogContent>
    <AlertDialogHeader>
      <AlertDialogTitle>Delete “Q4 launch”?</AlertDialogTitle>
      <AlertDialogDescription>
        This permanently deletes the project, its 12 runs, and all saved views. This cannot
        be undone.
      </AlertDialogDescription>
    </AlertDialogHeader>
    <AlertDialogFooter>
      <AlertDialogCancel>Cancel</AlertDialogCancel>
      <AlertDialogAction variant="destructive" onClick={deleteProject}>
        Delete project
      </AlertDialogAction>
    </AlertDialogFooter>
  </AlertDialogContent>
</AlertDialog>
```

| Situation | Pattern |
| --- | --- |
| Reversible (archive, move, toggle) | Perform, then `Toast` with Undo (7–10 s) |
| Delete one item | `AlertDialog`, cancel first, destructive last |
| Delete a workspace or many items | `AlertDialog` + typed name or explicit checkbox, plus the count |
| Leave with unsaved changes | `AlertDialog` with Keep editing / Discard |
| Permission denied | `Alert`, not a confirmation; there is nothing to confirm |

- Title names the object. "Are you sure?" is not a title.
- Description states the consequence and whether it can be undone.
- The confirm button repeats the verb ("Delete project"), never "OK".
- Cancel receives initial focus. `Escape` cancels. There is no close icon.
- One confirmation per action. Do not ask twice.
- After deletion, focus the next row or the list heading and announce the result with a toast.

### 3.8 Compact recipes

**Field + Input.** Label above, control, helper or error; 8 px inside the field.

```tsx
<Field data-invalid={invalid}>
  <FieldLabel htmlFor="workspace">Workspace name</FieldLabel>
  <Input id="workspace" aria-invalid={invalid} aria-describedby="workspace-help" />
  <FieldDescription id="workspace-help">Used in URLs and mentions.</FieldDescription>
</Field>
```

**Tooltip + icon button.** The tooltip names the action; the button carries the accessible
name. Both are required.

```tsx
<Tooltip>
  <TooltipTrigger render={<Button variant="ghost" size="icon-sm" aria-label="Search" />}>
    <SearchIcon />
  </TooltipTrigger>
  <TooltipContent>Search <Kbd>⌘K</Kbd></TooltipContent>
</Tooltip>
```

**Table + Pagination.** Count on the left, page size and pages on the right. The current page
is `aria-current="page"`.

```tsx
<CardFooter className="justify-between gap-3">
  <p className="text-sm text-muted-foreground">1–25 of 128</p>
  <div className="flex items-center gap-3">
    <Select defaultValue="25">{/* 25 / 50 / 100 */}</Select>
    <Pagination>
      <PaginationContent>
        <PaginationItem><PaginationPrevious href="?page=1" /></PaginationItem>
        <PaginationItem><PaginationLink href="?page=1" isActive>1</PaginationLink></PaginationItem>
        <PaginationItem><PaginationLink href="?page=2">2</PaginationLink></PaginationItem>
        <PaginationItem><PaginationNext href="?page=2" /></PaginationItem>
      </PaginationContent>
    </Pagination>
  </div>
</CardFooter>
```

**Sidebar + navigation.** One active item, groups as headings, collapsed labels as tooltips.
See [§3.1](#31-app-shell) for the shell.

```tsx
<SidebarMenuButton isActive={pathname === "/projects"} render={<a href="/projects" />}>
  <FolderIcon />
  <span>Projects</span>
</SidebarMenuButton>
```

**Toast + promise.** For a background action, show loading, then resolve to success or error.
Never leave a loading toast on screen.

```tsx
toast.promise(syncWorkspace(), {
  loading: "Syncing workspace…",
  success: "Workspace synced",
  error: "Sync failed. Try again.",
})
```

**Empty + action.** One icon, one sentence, one action. The empty state is not a tutorial.

```tsx
<Empty>
  <EmptyHeader>
    <EmptyMedia variant="icon"><FolderIcon /></EmptyMedia>
    <EmptyTitle>No projects yet</EmptyTitle>
    <EmptyDescription>Create a project to organize runs and saved views.</EmptyDescription>
  </EmptyHeader>
  <EmptyContent>
    <Button size="sm">New project</Button>
  </EmptyContent>
</Empty>
```

---

## 4. Interaction states

### 4.1 State matrix

| Element | Default | Hover | Active / selected | Focus-visible | Disabled |
| --- | --- | --- | --- | --- | --- |
| Button `default` | `primary` fill | `primary/80` | 1 px down shift | 3 px `ring-ring/50` + `border-ring` | 50% opacity, no pointer |
| Button `outline` | Border `border`, `background` | `bg-muted` | 1 px down shift | Same ring | Same |
| Button `ghost` | Transparent | `bg-muted` | 1 px down shift | Same ring | Same |
| Button `destructive` | `destructive/10` fill + `text-destructive` | `destructive/20` | 1 px down shift | Destructive-tinted ring | Same |
| Input | `border-input`, transparent | No change | — | 3 px ring + `border-ring` | `bg-input/50`, 50% opacity |
| Input invalid | `border-destructive` | — | — | Destructive ring | — |
| Menu item | Transparent | Highlight (`bg-accent`) | `bg-accent` while open | Highlight moves with focus | 50% opacity |
| Table row | Transparent | `bg-muted/50` | `bg-muted` when selected | Row action receives ring | — |
| Sidebar item | Transparent | `sidebar-accent` | `sidebar-accent` + medium | 2 px `sidebar-ring` | 50% opacity |
| Tab | `foreground/60` | `foreground` | `bg-background` + `shadow-sm` (default variant) | 3 px ring + border | 50% opacity |
| Checkbox / Switch | Unchecked border | Border darkens | `primary` fill | 3 px ring | 50% opacity |
| Pagination link | Ghost | `bg-muted` | `outline` + `aria-current` | Standard ring | 50% opacity |

Rules:

- Focus is never removed, only replaced. `outline-none` without a ring is a bug.
- Hover is not a state on touch; do not put essential actions behind hover only.
- Pressed state is a 1 px translate, not a color change.
- Selection and highlight are different: selection persists, highlight follows the pointer or
  keyboard.
- Invalid is a semantic state (`aria-invalid`), not a red border applied by hand.

### 4.2 Loading hierarchy

| Wait | Feedback | Where |
| --- | --- | --- |
| < 100 ms | Nothing | Avoid flashing a spinner |
| 100 ms–1 s | `Spinner` in the control, control disabled | Button, inline action |
| First load, known layout | `Skeleton` matching final geometry | Region, not full screen |
| > 1 s, determinate | `Progress` + count or percentage | Inline, near the task |
| Background work | `Toast` loading → success/error | Global, dismissible |
| Optimistic toggle | Immediate state, rollback on failure | Row or cell + error toast |

- Disable the triggering control during a request; do not disable the whole form.
- Keep the page height stable between loading and loaded states.
- A full-screen spinner is reserved for app boot. A region uses a region-sized skeleton.
- Never show two loading indicators for one operation.

### 4.3 Empty, error, no-results

| State | Meaning | Composition |
| --- | --- | --- |
| Empty | No data exists yet | Icon, title, one sentence, primary create action |
| No results | Data exists but filters exclude it | Search icon, query in the message, Clear filters |
| Error | The request failed | `Alert variant="destructive"` with cause and Retry; keep inputs |
| Partial | Some data loaded | Render what exists; `Alert` for the missing region |
| Permission | The user cannot see this | Lock icon, explanation, request-access action |
| Offline | The network is unavailable | Persistent `Alert` with reconnect guidance |

Empty states never pretend to be errors, and errors never pretend to be empty. "No projects
yet" when the API failed is a lie that hides a bug.

### 4.4 Destructive actions and undo

1. **Reversible?** Do it, show a toast with Undo, keep the undo for 7–10 seconds.
2. **Irreversible, single item?** `AlertDialog` naming the item and the consequence.
3. **Irreversible, high impact?** `AlertDialog` plus typed confirmation or an explicit
   checkbox, and the number of affected records.
4. **Bulk?** Count in the title ("Delete 12 runs?"), destructive action last, cancel focused.

After success: close the layer, remove the row or navigate to the parent, move focus
deliberately, and announce with a toast. Never leave focus on a removed element.

### 4.5 Shortcuts

| Shortcut | Action | Scope |
| --- | --- | --- |
| `⌘K` / `Ctrl+K` | Open command palette | Global |
| `⌘B` / `Ctrl+B` | Toggle sidebar | Global |
| `⌘S` / `Ctrl+S` | Save (only when the screen has explicit save) | Screen |
| `⌘Z` / `Ctrl+Z` | Undo the last reversible action | Screen |
| `Esc` | Close the top layer, clear search, cancel edit | Layer/screen |
| `Enter` | Submit a single-line form, run the active command | Context |
| `↑` `↓` | Move through menu, list, command results | Open popup/list |
| `Home` / `End` | First/last item | Open popup/list |

- Show shortcuts in menus with `CommandShortcut` or `Kbd`; do not document a shortcut that is
  not implemented.
- Do not hijack OS or browser combinations, and do not use bare letter shortcuts while a text
  field has focus.
- Shortcuts are accelerators. Every one has a visible path.

---

## 5. Accessibility

### 5.1 Keyboard map

| Key | Expected behavior |
| --- | --- |
| `Tab` / `Shift+Tab` | Move through focusable controls in DOM order |
| `Enter` / `Space` | Activate button, toggle, checkbox, selected item |
| `Esc` | Dismiss the topmost popup, clear a search, cancel an edit |
| Arrows | Move within menus, tabs, radio groups, calendar, carousel |
| `Home` / `End` | First/last item in a composite widget |
| `PageUp` / `PageDown` | Month/year navigation in the calendar |
| Typeahead | Jump to an item in a `Select` or menu |

- The tab order follows the visual order. Do not use positive `tabIndex`.
- Composite widgets keep one tab stop and move with arrows inside.
- No keyboard trap outside a modal. A modal traps by design and returns focus on close.

### 5.2 Focus management

- Visible focus on every interactive element: 3 px translucent ring + 1 px solid border.
- On route change, move focus to the `h1` or the main region; announce the page name.
- On overlay open: first meaningful control. On close: the trigger.
- On delete: next row, then the list heading if the list is empty.
- On validation: the first invalid field, with its error announced.
- Do not move focus on initial page load unless the user arrived through navigation or an
  overlay.

### 5.3 Forms

- Every control has a programmatic label (`htmlFor` / `id`), not a placeholder.
- Required is conveyed in text, not only with color or an asterisk.
- Errors are associated with `aria-describedby` and marked with `aria-invalid`.
- `FieldError` uses `role="alert"`; mount it only after validation so it does not interrupt on
  every keystroke.
- Group related controls with `FieldSet` + `FieldLegend` (radio groups, checkbox groups).
- Use the correct `type`, `inputMode`, and `autoComplete` so mobile and password managers work.
- Target size is at least 24 × 24 px; the default controls are 32 px.
- Error messages state the cause and the fix: "Enter a date after today", not "Invalid".

### 5.4 Tables and data

- Give every table a caption or `aria-label`.
- Use `<th scope="col">`; sortable headers are buttons with `aria-sort`.
- Selection checkboxes need accessible names that include the row identity.
- The actions column header is `sr-only` ("Actions").
- Charts ship with a table or a summary; color is never the only encoding.
- Empty and error states are announced when they replace data (`role="status"` for results,
  `role="alert"` for failures).

### 5.5 Motion, zoom and contrast

- Respect `prefers-reduced-motion`: remove non-essential transitions, keep loading feedback.
- At 200% zoom, no content is clipped and no horizontal scroll appears at the app's minimum
  width. Tables scroll inside their container instead of the page.
- Text meets WCAG AA against its actual surface; see the contrast matrix in
  [Foundations §1.4](./foundations.md#14-accessible-combinations).
- Non-text indicators (borders, focus rings, chart fills) follow the documented findings in
  [Foundations §1.6](./foundations.md#16-non-text-contrast-findings).
- Never use color alone for status. Pair it with an icon and a word.

### 5.6 Screen reader checklist

- [ ] One `h1` per screen; headings descend without skipping.
- [ ] Landmarks: `nav`, `main`, `header`; the sidebar is a `nav` with a label.
- [ ] Every icon-only control has an accessible name.
- [ ] Every image has `alt`; decorative images use `alt=""`.
- [ ] Every overlay has a title and, when useful, a description.
- [ ] Live regions are used for results and errors, not for every state change.
- [ ] Loading and empty states are announced once, not repeatedly.
- [ ] Shortcuts are exposed in the UI and do not conflict with assistive technology.

---

## 6. Do's and don'ts

**1. Primary action**
- Don't: three solid buttons in a dialog footer.
- Do: one `default`, one `outline` cancel, everything else in overflow.
- Why: emphasis is a hierarchy; three primaries mean none.

**2. Destructive color**
- Don't: `bg-red-600 text-white` or a full red panel.
- Do: `variant="destructive"` (tinted) or `text-destructive` with a destructive ring.
- Why: risk is the only chromatic signal; it must stay rare and legible.

**3. Labels**
- Don't: `<Input placeholder="Email" />` as the only label.
- Do: `<FieldLabel htmlFor="email">Email</FieldLabel>` plus an example placeholder.
- Why: placeholders vanish and fail as accessible names.

**4. Errors**
- Don't: a toast for a field validation error.
- Do: `FieldError` under the field, `aria-invalid`, focus the first invalid field.
- Why: feedback belongs where the user is looking and where the fix happens.

**5. Dialogs**
- Don't: put a five-step workflow with its own navigation inside a dialog.
- Do: use a page or a sheet with a clear header and one primary action.
- Why: modals are for focused tasks, not for whole products.

**6. Confirmation**
- Don't: `AlertDialog` for archiving, moving, or toggling.
- Do: perform the action and offer Undo in a toast.
- Why: confirmation fatigue trains users to click through risk.

**7. Empty states**
- Don't: render an empty table with headers and no explanation.
- Do: `Empty` with a title, one sentence, and the create action.
- Why: a blank region reads as a bug.

**8. Charts**
- Don't: import a rainbow palette or encode series by hue alone.
- Do: `var(--chart-1…5)`, direct labels or markers, and a table equivalent.
- Why: the system is neutral, and accessibility is not optional.

**9. Tokens**
- Don't: `className="bg-[#f5f5f5] text-[#737373]"`.
- Do: `bg-muted text-muted-foreground`.
- Why: literal values break dark mode and the token contract.

**10. Nesting**
- Don't: a card inside a card inside a card.
- Do: one surface, then headings, dividers, and spacing.
- Why: stacked borders create noise and hide the actual hierarchy.

**11. Motion**
- Don't: springy, looping, or attention-seeking animation.
- Do: 100–200 ms opacity/transform transitions that confirm a change.
- Why: motion communicates state; decoration competes with work.

**12. Density**
- Don't: shrink rows below 32 px or reduce label size to fit more.
- Do: reduce the number of columns or move detail to a side panel.
- Why: compact is not cramped; 12 px is the floor for UI text.

---

## 7. Related documents

- [Foundations](./foundations.md) — colors, type, spacing, radius, elevation, motion.
- [Actions](./components/actions.md) — button hierarchy, menus, toggles.
- [Forms](./components/forms.md) — fields, validation, selects, combobox.
- [Navigation](./components/navigation.md) — shell, tabs, breadcrumbs, pagination, command.
- [Data display](./components/data-display.md) — tables, cards, empty, skeleton, badges.
- [Feedback](./components/feedback.md) — alerts, toasts, progress, loading.
- [Overlays](./components/overlays.md) — dialog, alert dialog, sheet, popover, tooltip.
- [Layout and advanced](./components/layout-advanced.md) — accordion, resizable, calendar, chart.
- [Conversational](./components/conversational.md) — messages, bubbles, scroller, trace, questionnaire.
