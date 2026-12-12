# Feedback

Components that tell the user **what just happened, what is happening, and what went
wrong**. Feedback is not decoration: every asynchronous action needs a visible result, and
every destructive action needs a way back.

> Files: `desktop/src/components/ui/{alert,toast,progress,skeleton,spinner}.tsx`
> Patterns: [Feedback recipes](../patterns.md#4-interaction-states)

---

## 1. Choosing a feedback channel

| Channel | Scope | Persistence | Use for |
| --- | --- | --- | --- |
| `Alert` | Inline, tied to a region | Until dismissed or resolved | Validation summary, permission problem, failed load with retry |
| `Toast` | Global, floating | Auto-dismiss (or manual) | Save succeeded, background job finished, undo |
| `Progress` | Inline | While the task runs | Determinate upload/import |
| `Spinner` | Inline or in a button | While the request runs | Indeterminate short waits |
| `Skeleton` | Inline, replaces content | While first load runs | Known layout, unknown data |

**Rule:** feedback appears where the user is looking. A toast for a field error is wrong; an
inline alert for "copied to clipboard" is equally wrong.

### Severity language

| Severity | Component | Color rule | Example |
| --- | --- | --- | --- |
| Neutral | `Alert` default, `Toast type="info"` | Neutral surface | "A new version is available." |
| Success | `Toast type="success"` | Neutral surface + check icon | "Project saved." |
| Warning | `Alert` default with warning icon, `Toast type="warning"` | Neutral surface + triangle icon | "This export may take a few minutes." |
| Error | `Alert variant="destructive"`, `Toast type="error"` | Destructive text/border | "Could not save. Check your connection." |
| Progress | `Toast type="loading"`, `Spinner`, `Progress` | Neutral | "Importing 42 rows…" |

There is **no** success or warning color token. Success is communicated with an icon and a
verb; risk is the only chromatic signal in the system. Do not introduce green or amber.

---

## 2. Component index

| Component | One-line purpose |
| --- | --- |
| [Alert](#21-alert) | Persistent inline message |
| [Toast](#22-toast) | Transient global message |
| [Progress](#23-progress) | Determinate task progress |
| [Skeleton](#24-skeleton) | Loading placeholder |
| [Spinner](#25-spinner) | Indeterminate activity |

---

## 2.1 Alert

**Purpose.** A message attached to a region that the user should read before continuing.

**Use when**
- A form failed validation and the summary belongs at the top of the form.
- A permission or configuration problem blocks the region below.
- A dataset failed to load and the user needs a retry.
- A warning must remain visible while the user works (for example, read-only mode).

**Don't use when**
- The result is transient and non-blocking → `Toast`.
- The message is field-specific → `FieldError`.
- The message is the page's main content → use normal prose with a heading.

### Variants

| Variant | Appearance | Use |
| --- | --- | --- |
| `default` | Card surface, neutral text | Informational, warning with an icon |
| `destructive` | Card surface, destructive title/icon | Blocking error, failed state |

The destructive variant colors the title, icon and description; it does not fill the block
with red. This keeps error states legible without turning the page into an alarm.

### Anatomy and geometry

`Alert` (role `alert`) · `AlertTitle` · `AlertDescription` · `AlertAction`.

- Radius 8 px; border 1 px; padding 10 px / 8 px vertical.
- With a leading icon, the layout becomes a two-column grid and the icon spans both rows.
- `AlertAction` is absolutely positioned at the top right and reserves right padding (72 px).
- Description is `text-balance` on small screens and `text-pretty` above `md`.
- Links inside an alert are underlined and use foreground on hover.

### States and behavior

Alerts are static and persistent. They do not auto-dismiss. If the condition resolves, the
alert unmounts. A dismiss button is optional and belongs in `AlertAction` — only add it when
the message is advisory, never when it reports a blocking error.

### Accessibility

- `role="alert"` is assertive; use it only for messages that appear after an action. A
  static informational alert on page load should use `role="status"` or no live region.
- Do not stack two alerts in the same region. Merge them or move one to a toast.
- The icon is decorative (`aria-hidden`); the text carries the meaning.
- The action must be reachable by keyboard and must be the last focusable element in the
  alert.

### Composition

```tsx
<Alert variant="destructive">
  <OctagonXIcon />
  <AlertTitle>Could not load runs</AlertTitle>
  <AlertDescription>
    The connection timed out. Check your network and try again.
  </AlertDescription>
  <AlertAction>
    <Button variant="outline" size="sm">Retry</Button>
  </AlertAction>
</Alert>
```

---

## 2.2 Toast

**Purpose.** A short, global confirmation or failure message that does not interrupt the
task.

**Use when**
- An action completed and the result is not visible in place ("Copied", "Saved").
- A background job finished or failed.
- An action needs an undo affordance.
- A destructive action succeeded and the user should know.

**Don't use when**
- The message must be read before continuing → `Alert` or `Dialog`.
- The message is an error in a specific field → `FieldError`.
- The app is performing a long foreground task the user is watching → inline `Progress`.
- More than one toast would fire at once for the same cause. Collapse them.

### Setup

Render `Toaster` once, near the root:

```tsx
// main.tsx or App.tsx
<Toaster>
  <App />
</Toaster>
```

Then call the shared manager from anywhere:

```tsx
import { toast } from "@/components/ui/toast"

toast.add({ title: "Project saved", type: "success" })
```

### Types

| `type` | Icon | Use |
| --- | --- | --- |
| `success` | Circle check | Completed action |
| `info` | Info circle | Neutral notice |
| `warning` | Triangle alert | Completed, but with a caveat |
| `error` | Octagon X (destructive) | Failed action |
| `loading` | Spinner | Work in progress; update or close it when done |

Type controls the icon and the error color only. The surface stays `popover` in every type.

### Options

| Option | Purpose |
| --- | --- |
| `title` | Required; one short sentence |
| `description` | Optional supporting line |
| `type` | One of the five types above |
| `timeout` | Auto-dismiss in ms; omit for the default |
| `actionProps` | Button props for a single inline action (`{ children: "Undo" }`) |
| `priority` | `"high"` keeps the toast until dismissed |
| `onClose` | Cleanup callback |

`toast.add()` returns an id; use `toast.update(id, …)` or `toast.close(id)` to control it.
`toast.promise()` maps a promise to loading → success/error automatically.

```tsx
const id = toast.add({ title: "Exporting…", type: "loading", timeout: 0 })

try {
  await exportProject()
  toast.update(id, { title: "Export ready", type: "success", timeout: 5000 })
} catch {
  toast.update(id, {
    title: "Export failed",
    description: "Check your connection and try again.",
    type: "error",
    timeout: 8000,
  })
}
```

### Placement and stacking

Viewport is fixed to the bottom, centered on narrow windows and right-aligned on wide ones,
max width 384 px. Toasts stack upward with a 12 px gap; the frontmost is full scale and the
rest recede. Expanding the stack (hover/focus) reveals every message. Swipe dismisses.

### Rules

- One toast per action. Do not fire "Saved" and "Sync complete" for the same click.
- Keep titles under ~40 characters; put detail in the description.
- Errors stay longer than successes (8 s vs 5 s) and errors should also be recoverable.
- Undo is the preferred action for destructive changes. Do not use a toast for a
  confirmation — confirmations are `AlertDialog`.
- Never use a toast as the only record of an error. The region that failed should also show
  an inline state if the user returns to it.
- Pause auto-dismiss while the pointer or focus is inside the toast.

### Accessibility

- The viewport is a live region; titles are announced, descriptions follow.
- Toasts are not focus traps. Keyboard users must be able to reach the action and close
  button by tabbing to the viewport.
- `ToastClose` has `aria-label="Close toast"`; the icon is `aria-hidden`.
- Do not auto-dismiss an error before a screen reader can finish reading it. Use `high`
  priority for errors that require action.

> **Sonner note:** this project uses the Base UI toast (`@base-ui/react/toast`). The
> `sonner` package is only for shadcn setups built on Radix or React Aria. Do not install
> or import it here, and do not mix two toast systems.

---

## 2.3 Progress

**Purpose.** Show completion of a known task.

**Use when** the total is known: upload bytes, processed rows, steps completed.

**Don't use when** the total is unknown → `Spinner`; the wait is instant → nothing.

### Anatomy

`Progress` · `ProgressTrack` · `ProgressIndicator` · `ProgressLabel` · `ProgressValue`.
The track is 4 px tall and `bg-muted`; the indicator is `bg-primary` and transitions width.
Label is 14 px medium; value is 14 px muted with tabular figures.

### Rules

- Show the numeric value. The bar is supporting evidence, not the only signal.
- One progress bar per task. For parallel tasks, show a list with per-task rows.
- Do not animate a fake value. If the backend cannot report progress, use `Spinner` with a
  descriptive label.
- On completion, replace the bar with the result (a check and a summary), not a full bar
  that stays forever.
- Errors mid-task keep the bar at its last value and add an `Alert` with retry.

### Accessibility

- `role="progressbar"` with `aria-valuemin`, `aria-valuemax`, `aria-valuenow`, and a name.
- Announce at coarse intervals; every percent is noise.
- `aria-busy="true"` on the region while the task runs; remove it on completion.

---

## 2.4 Skeleton

**Purpose.** Preserve layout while the first payload loads.

**Use when** the final composition is known and the wait exceeds ~300 ms.

**Don't use when** the wait is shorter (flash) or the layout is unknown (use `Spinner`).

### Rules

- Mirror the real layout: same number of rows, same heights, same radii.
- Skeletons are `aria-hidden`; the region gets `aria-busy` and a label.
- Use the built-in pulse. No shimmer gradients, no sweeping highlights.
- Do not skeletonize a control the user can already use (a toolbar stays interactive).
- For tables, render 5–8 skeleton rows, not a single block.

### Accessibility

- Announce loading once ("Loading runs"), not per skeleton.
- When content arrives, move focus only if the user triggered a navigation; otherwise leave
  focus where it was.

---

## 2.5 Spinner

**Purpose.** Indeterminate activity, especially inside buttons and small regions.

**Use when** work is happening and its duration cannot be predicted.

**Don't use when** the layout is known (`Skeleton`) or progress is measurable (`Progress`).

### Rules

- 16 px by default; size with `size-3` / `size-5`, not a new component.
- In a button: keep the label, replace the leading icon, disable the button.
- In a region: center it in the region and pair it with a short label ("Loading runs…").
- Do not stack multiple spinners for one operation.
- A spinner never announces completion; pair it with a toast or an inline result.

### Accessibility

- `role="status"` with a specific `aria-label` ("Saving changes").
- Respect reduced motion — rotation is functional and may stay, but do not add extra
  pulsing or bouncing.
- Never rely on motion alone; the accompanying text states what is happening.

---

## 3. Feedback rules

1. **Every async action has three outcomes:** success, failure, and in-progress. Design all
   three.
2. **Inline beats global for context.** Region errors stay in the region; confirmations float.
3. **No color-only severity.** Icons and verbs carry meaning; `destructive` is the only hue.
4. **Destructive changes get Undo or confirmation, not both.** Toast undo for reversible,
   `AlertDialog` for irreversible.
5. **Do not auto-dismiss errors the user must act on.**
6. **One toast per cause.** Batch or collapse duplicates.
7. **Never leave a permanent spinner.** Every loading state resolves to content, empty or
   error.
8. **No celebratory motion or confetti.** Quiet confirmation is the house style.

---

## 4. Related documents

- [Actions](./actions.md) — buttons, loading buttons, destructive flows
- [Forms](./forms.md) — field errors and validation
- [Data display](./data-display.md) — skeletons, empty states, progress in context
- [Overlays](./overlays.md) — dialogs for blocking decisions
- [Patterns](../patterns.md#4-interaction-states) — the full state matrix
