# Forms

Components that **collect input**. Forms are where a desktop app earns or loses trust:
labels must be unambiguous, errors must be specific, and every control must be reachable
and operable from the keyboard.

> Files: `desktop/src/components/ui/{input,textarea,input-group,input-otp,select,native-select,checkbox,radio-group,switch,slider,combobox,label,field}.tsx`
> Tokens: [Foundations](../foundations.md) · Patterns: [Form layout](../patterns.md#36-form-layout)

---

## 1. Form model

Every field is built from the same five parts. Skipping a part is how forms become
ambiguous.

```text
FieldSet / FieldLegend            ← group and its question
└─ Field                          ← one control + its label, help and error
   ├─ FieldLabel   (+ required)   ← what is being asked
   ├─ control      (Input, Select, Checkbox…)
   ├─ FieldDescription            ← how to answer, format, constraints
   └─ FieldError                  ← what went wrong, announced with role="alert"
```

| Rule | Detail |
| --- | --- |
| Label everything | A placeholder is **not** a label. Use `FieldLabel` with `htmlFor`. |
| Helper before error | `FieldDescription` explains format *before* submission; `FieldError` replaces it after failure. |
| Error text is specific | "Use at least 8 characters", not "Invalid input". |
| Invalid is announced twice | `aria-invalid` on the control, `data-invalid` on the `Field`. Never color-only. |
| Required is visible | Mark with a `*` plus visually hidden "required", or state "All fields are required" once. |
| One column | Desktop forms are single-column. Two columns are only for short paired values (city / postal code). |
| Width follows content | Inputs default to full width of their field; never invent fixed pixel widths. |

### Validation contract

```tsx
<Field data-invalid={hasError}>
  <FieldLabel htmlFor="email">Email</FieldLabel>
  <Input
    id="email"
    type="email"
    aria-invalid={hasError}
    aria-describedby={hasError ? "email-error" : "email-help"}
  />
  {hasError ? (
    <FieldError id="email-error">Enter a valid email address.</FieldError>
  ) : (
    <FieldDescription id="email-help">We only use this for notifications.</FieldDescription>
  )}
</Field>
```

- `data-invalid="true"` on `Field` turns the label and description destructive.
- `aria-invalid` on the control turns the border and focus ring destructive.
- `FieldError` renders `role="alert"`, so it is announced when it appears.
- Validate on blur and on submit. Do not show errors while the user is still typing the
  first attempt (except for strength meters, which are advisory, not errors).

---

## 2. Component index

| Component | One-line purpose |
| --- | --- |
| [Input](#21-input) | Single-line text, numbers, dates, files |
| [Textarea](#22-textarea) | Multi-line text |
| [Input Group](#23-input-group) | Input with attached icons, text, buttons or blocks |
| [Input OTP](#24-input-otp) | One-time codes |
| [Select](#25-select) | Choose one (or several) from a known list |
| [Native Select](#26-native-select) | OS-native select for long or platform-specific lists |
| [Checkbox](#27-checkbox) | Independent boolean, or a multi-select list |
| [Radio Group](#28-radio-group) | Exactly one of a small set |
| [Switch](#29-switch) | Immediate on/off setting |
| [Slider](#210-slider) | Approximate numeric value or range |
| [Combobox](#211-combobox) | Searchable single or multi select |
| [Label](#212-label) | Accessible name for a control |
| [Field](#213-field) | The field wrapper: label, help, error, orientation |
| [Field Set](#214-field-set-and-legend) | Group of related fields with a legend |

---

## 2.1 Input

**Purpose.** The default single-line control for text, numbers, dates, search and files.

**Use when** the value is free-form or typed. For a fixed set of options, use `Select`.

**Don't use when**
- The list is known → `Select` / `Combobox`.
- The answer is long-form → `Textarea`.
- The input needs a unit or action inside it → `InputGroup`.

### Geometry

| Property | Value |
| --- | --- |
| Height | 32 px (`h-8`) |
| Radius | `rounded-lg` (8 px) |
| Padding | `px-2.5` |
| Text | 16 px below `md`, 14 px at `md`+ (prevents iOS zoom) |
| Border | `border-input`, 1 px |
| Placeholder | `text-muted-foreground` |

### States

| State | Visual |
| --- | --- |
| Default | `border-input`, transparent background (dark: `input/30`) |
| Hover | No background change; border stays |
| Focus-visible | `border-ring` + `ring-3` in `ring-ring/50` |
| Filled | Same as default — the value itself is the state |
| Disabled | 50% opacity, `bg-input/50`, not focusable, `cursor-not-allowed` |
| Read-only | Editable-looking is a trap. Use native `readOnly` and add a short description ("Managed by your organization"); do not reduce contrast, because the value is still meaningful |
| Invalid | `aria-invalid` → destructive border + destructive ring |
| File | `file:` pseudo styles produce a 24 px inline file button |

There is **no** loading state on an input. If a value is being fetched, disable the field
and show a `Spinner` in an `InputGroupAddon`.

### Accessibility

- Always pair with a `Label`/`FieldLabel` via `id` + `htmlFor`.
- Use the correct `type` (`email`, `url`, `number`, `search`, `password`) and `inputMode`.
- `aria-describedby` points to helper **or** error text, never both at once.
- `autoComplete` is mandatory on identity, address and payment fields.
- Prefix/suffix units belong in `InputGroupText`, not in the placeholder.
- Do not disable paste. Do not block typing to "format" a phone number.

### Related

`Textarea` · `InputGroup` · `Field` · `Select` · `InputOTP`.

### Composition

```tsx
<Field>
  <FieldLabel htmlFor="project-name">Project name</FieldLabel>
  <Input id="project-name" placeholder="Q4 launch" autoComplete="off" />
  <FieldDescription>Shown in the sidebar and in exports.</FieldDescription>
</Field>
```

---

## 2.2 Textarea

**Purpose.** Multi-line text: notes, descriptions, JSON payloads, comments.

**Use when** the expected answer exceeds ~80 characters or contains line breaks.

**Don't use when** the answer is a single value → `Input`.

### Geometry and behavior

| Property | Value |
| --- | --- |
| Min height | 64 px (`min-h-16`) |
| Padding | `px-2.5 py-2` |
| Radius | `rounded-lg` |
| Resize | Grows with content (`field-sizing-content`); user resize is not exposed by default |

### States

Same as `Input`: default, focus-visible, disabled, invalid. Add a character counter as
`FieldDescription` when a limit exists; announce the remaining count politely rather than
with an alert on every keystroke.

### Accessibility

- `rows` is only a starting hint; the field grows with content.
- Do not use a textarea for formatted rich text — that is a different component and out of
  scope for this system.
- `Enter` inserts a newline. Never bind `Enter` to submit inside a textarea.

### Composition

```tsx
<Field>
  <FieldLabel htmlFor="notes">Notes</FieldLabel>
  <Textarea id="notes" placeholder="Add context for your team…" />
  <FieldDescription>Markdown is not rendered. Max 2,000 characters.</FieldDescription>
</Field>
```

---

## 2.3 Input Group

**Purpose.** Wrap an input so icons, units, keyboard hints, or buttons live **inside** the
control's border instead of floating beside it.

**Use when**
- A search field needs a leading icon and a trailing clear button.
- A number needs a unit ("GB", "%") or a currency prefix.
- A value is copied or revealed with a trailing action.
- A short block of text or a shortcut hint belongs inside the field.

**Don't use when** the extra element is a separate field or a page-level action.

### Parts

| Part | Purpose |
| --- | --- |
| `InputGroup` | The bordered container; owns focus, invalid and disabled rings |
| `InputGroupInput` | Borderless input inside the group |
| `InputGroupTextarea` | Borderless textarea inside the group |
| `InputGroupAddon` | Positions content: `inline-start`, `inline-end`, `block-start`, `block-end` |
| `InputGroupButton` | Compact button inside the group (`xs` default, `sm`, `icon-xs`, `icon-sm`) |
| `InputGroupText` | Non-interactive text or icon |

Addons are click-to-focus: clicking the addon focuses the input unless the click landed on
a button.

### States

The group owns the ring. Focus anywhere inside produces a single focus ring on the
container; `aria-invalid` on the control produces one destructive ring. Disabled styling
only applies when the group itself is disabled (`data-disabled`), so a disabled *button*
inside a group does not gray out the input.

### Accessibility

- The input still needs a label; the icon is decoration.
- `InputGroupButton` requires `aria-label` when icon-only.
- A leading icon must not be the only cue for the field's meaning.
- Do not put interactive content in a `block-start` addon and expect click-to-focus to work
  on the whole block — it is a layout region, not a label.

### Composition

```tsx
<Field>
  <FieldLabel htmlFor="search">Search projects</FieldLabel>
  <InputGroup>
    <InputGroupAddon>
      <SearchIcon />
    </InputGroupAddon>
    <InputGroupInput id="search" placeholder="Name, owner, or ID…" />
    <InputGroupAddon align="inline-end">
      <Kbd>⌘K</Kbd>
    </InputGroupAddon>
  </InputGroup>
</Field>

<InputGroup>
  <InputGroupText>$</InputGroupText>
  <InputGroupInput inputMode="decimal" aria-label="Amount" />
  <InputGroupText>USD</InputGroupText>
</InputGroup>
```

---

## 2.4 Input OTP

**Purpose.** A fixed-length one-time code, entered one character per slot.

**Use when** the code length is known (4–8 characters) and verifying a device, invite or
second factor.

**Don't use when** the code is variable length or alphanumeric with separators that matter
more than slot count — use a normal `Input` with `inputMode`.

### API

| Part | Purpose |
| --- | --- |
| `InputOTP` | Root; accepts `maxLength`, `pattern`, `value`, `onChange`, `disabled` |
| `InputOTPGroup` | Visual group of slots |
| `InputOTPSlot` | One slot; `index` is required |
| `InputOTPSeparator` | Visual separator between groups |

Set `maxLength` equal to the number of slots. `pattern` restricts accepted characters
(for example `^\d+$`). Slot height and width are 32 px; groups use the same 8 px radius as
inputs.

### States

| State | Visual |
| --- | --- |
| Empty | Muted placeholder characters |
| Active slot | `border-ring` + `ring-3`, caret blinks |
| Filled | Foreground character |
| Disabled | 50% opacity on the container |
| Invalid | Destructive border/ring on the group and active slot |
| Complete | No special styling; submit explicitly or auto-submit with a visible hint |

### Accessibility

- The control is a single text input under the hood — do not remove its label.
- Announce the expected length in the label or description ("6-digit code").
- Do not auto-submit without telling the user; if you do, show a `Spinner` and keep the
  code visible until the result returns.
- Support paste of the whole code.

### Composition

```tsx
<Field>
  <FieldLabel htmlFor="otp">Verification code</FieldLabel>
  <InputOTP id="otp" maxLength={6} pattern="^\d+$">
    <InputOTPGroup>
      <InputOTPSlot index={0} />
      <InputOTPSlot index={1} />
      <InputOTPSlot index={2} />
    </InputOTPGroup>
    <InputOTPSeparator />
    <InputOTPGroup>
      <InputOTPSlot index={3} />
      <InputOTPSlot index={4} />
      <InputOTPSlot index={5} />
    </InputOTPGroup>
  </InputOTP>
  <FieldDescription>Enter the 6-digit code we sent to your email.</FieldDescription>
</Field>
```

---

## 2.5 Select

**Purpose.** Pick one option (or several) from a known list, with a styled popup that
matches the app.

**Use when**
- Options are known and stable.
- The list is between ~5 and ~50 items.
- You need grouping, icons, or a controlled popup width.

**Don't use when**
- Fewer than ~5 options and all fit inline — `RadioGroup` is faster to scan.
- More than ~50 options or the user must search — `Combobox`.
- The list is platform-native and very long — `NativeSelect`.

### API

```tsx
<Select items={items} defaultValue="open">
  <SelectTrigger className="w-full" aria-label="Status">
    <SelectValue />
  </SelectTrigger>
  <SelectContent>
    <SelectItem value="open">Open</SelectItem>
    <SelectItem value="closed">Closed</SelectItem>
  </SelectContent>
</Select>
```

- Pass `items` (a record or array) to the root when the trigger should render the selected
  **label** rather than the raw value.
- `SelectValue` renders the current selection inside the trigger.
- `size` on `SelectTrigger`: `sm` (28 px) or `default` (32 px).
- Trigger is `w-fit` by default — add `w-full` inside a form field.
- `SelectContent` uses `alignItemWithTrigger` by default; it aligns the selected item over
  the trigger. Set it to `false` for a conventional dropdown.

### States

| State | Visual |
| --- | --- |
| Default | Bordered trigger, chevron in `muted-foreground` |
| Placeholder | `data-placeholder` → muted text |
| Focus-visible | `border-ring` + `ring-3` |
| Open | Popup surface with `shadow-md`, scroll arrows when overflowing |
| Item highlight | `bg-accent` on pointer and keyboard |
| Item selected | Check indicator at the right |
| Disabled | 50% opacity, not operable |
| Invalid | Destructive border + ring via `aria-invalid` |

### Accessibility

- The trigger is a real combobox button: `Enter`/`Space`/`ArrowDown` open it, arrows move,
  typeahead jumps, `Escape` closes.
- Give the trigger an accessible name. A visible `FieldLabel` is preferred; otherwise
  `aria-label`.
- The placeholder must not substitute for the label.
- Grouped options use `SelectGroup` + `SelectLabel`; labels are not selectable.

### Composition

```tsx
<Field>
  <FieldLabel htmlFor="role">Role</FieldLabel>
  <Select items={roles} defaultValue="member">
    <SelectTrigger id="role" className="w-full">
      <SelectValue />
    </SelectTrigger>
    <SelectContent>
      <SelectGroup>
        <SelectLabel>Members</SelectLabel>
        {roles.map((role) => (
          <SelectItem key={role.value} value={role.value}>{role.label}</SelectItem>
        ))}
      </SelectGroup>
    </SelectContent>
  </Select>
  <FieldDescription>Roles control what this person can edit.</FieldDescription>
</Field>
```

---

## 2.6 Native Select

**Purpose.** A thin wrapper around the platform `<select>` for cases where the native
control is the better tool.

**Use when**
- The list is very long (time zones, countries, fonts).
- The platform picker is expected (mobile, accessibility tooling).
- You are inside a `ButtonGroup` or a compact toolbar and need the smallest possible DOM.

**Don't use when** the popup must follow Florhema's visual language — use `Select`.

### Geometry

| Size | Height | Notes |
| --- | --- | --- |
| `default` | 32 px | Standard field |
| `sm` | 28 px | Toolbars, inline filters |

Ships `NativeSelectOption` and `NativeSelectOptGroup`. Options render with the OS canvas
colors by design; do not attempt to restyle the popup.

### States and accessibility

Default, focus-visible, disabled and invalid (`aria-invalid`) match `Input`. It is a real
`<select>`: labels, keyboard behavior and screen reader support come from the platform.
The chevron is decorative (`aria-hidden`). Always provide a label — the first option must
not be the label.

---

## 2.7 Checkbox

**Purpose.** An independent boolean, or a multi-select list of independent options.

**Use when**
- The choices are not mutually exclusive.
- A single opt-in needs to be explicit ("I understand this cannot be undone").
- A table row needs selection.

**Don't use when**
- Only one of the options may be true → `RadioGroup`.
- The change takes effect immediately → `Switch`.

### Geometry and states

| Property | Value |
| --- | --- |
| Size | 16 × 16 px, 4 px radius |
| Hit area | Extended by 12 px horizontally and 8 px vertically via a pseudo-element |
| Unchecked | `border-input`, transparent (dark: `input/30`) |
| Checked | `bg-primary`, `text-primary-foreground`, check icon 14 px |
| Indeterminate | Supported by the primitive; used for "select all" |
| Focus-visible | `border-ring` + `ring-3` |
| Disabled | 50% opacity, `cursor-not-allowed` |
| Invalid | Destructive border + ring; checked invalid keeps the primary fill |

A label wrapping the checkbox makes the whole row clickable. For label + description, use
`Field orientation="horizontal"` with `FieldContent`.

### Accessibility

- Native checkbox semantics; `checked`, `defaultChecked`, `onCheckedChange`.
- The visible label is the accessible name. No label → `aria-label`.
- Never use a checkbox for an action that happens instantly; that is a button.
- Tri-state "select all" must expose `indeterminate` and announce "mixed".

### Composition

```tsx
<Field orientation="horizontal">
  <Checkbox id="remember" defaultChecked />
  <FieldContent>
    <FieldLabel htmlFor="remember">Remember this device</FieldLabel>
    <FieldDescription>Skips the code for 30 days.</FieldDescription>
  </FieldContent>
</Field>
```

---

## 2.8 Radio Group

**Purpose.** Exactly one choice from a small, visible set.

**Use when** 2–5 options fit on screen and comparing them matters.

**Don't use when** the list is long → `Select`; the choice is a mode that toggles →
`Switch`; multiple answers are valid → `Checkbox`.

### Geometry and states

16 px circle, 8 px inner dot when checked. Unchecked uses `border-input`; checked uses
`bg-primary` with a `primary-foreground` dot. Focus, disabled and invalid mirror
`Checkbox`. The group is a `grid` with `gap-2`.

### Accessibility

- `RadioGroup` owns roving focus: arrows move and select within the group, `Tab` leaves it.
- The group needs a name from `FieldSet` + `FieldLegend` or `aria-labelledby`.
- Every item needs a visible label.
- Default to a sensible preselection when "none" is not a real state; otherwise add an
  explicit "None" option.

### Composition

```tsx
<FieldSet>
  <FieldLegend variant="label">Visibility</FieldLegend>
  <RadioGroup defaultValue="team">
    <Field orientation="horizontal">
      <RadioGroupItem value="private" id="visibility-private" />
      <FieldLabel htmlFor="visibility-private">Private</FieldLabel>
    </Field>
    <Field orientation="horizontal">
      <RadioGroupItem value="team" id="visibility-team" />
      <FieldLabel htmlFor="visibility-team">Team</FieldLabel>
    </Field>
  </RadioGroup>
</FieldSet>
```

---

## 2.9 Switch

**Purpose.** An immediate on/off setting. The change applies as soon as it is flipped.

**Use when**
- The setting takes effect instantly and can be undone by flipping back.
- The label reads as a state ("Enable notifications", "Dark mode").

**Don't use when**
- The change needs a Save button → `Checkbox`.
- The choice is between two named alternatives → `RadioGroup` or `Tabs`.

### Geometry and states

| Size | Track | Thumb |
| --- | --- | --- |
| `default` | 32 × 18.4 px | 16 px |
| `sm` | 24 × 14 px | 12 px |

Checked track is `bg-primary`; unchecked is `bg-input`. The thumb is a `background` disc
with a subtle ring. Focus, disabled and invalid follow the standard state model. The hit
area extends 12 px horizontally and 8 px vertically.

### Accessibility

- Role `switch` with `aria-checked`; label wraps or is linked with `htmlFor`.
- Do not use color alone — the thumb position carries the state.
- Announce the result of the change ("Notifications enabled") with a toast only when the
  effect is not visible on screen.
- Keep the label stable; do not rewrite it to "Disable notifications" when on.

---

## 2.10 Slider

**Purpose.** Pick an approximate number or a range when exact typing is unnecessary.

**Use when**
- The value is relative (volume, zoom, opacity, threshold).
- A range needs two thumbs (price min/max).

**Don't use when** the exact value matters (prices, IDs, quantities) → `Input` with a unit.

### API and geometry

- Pass a number for one thumb, an array for a range (`defaultValue={[20, 80]}`).
- `min`, `max`, `step`; `orientation="vertical"` for vertical sliders.
- Track is 4 px tall (horizontal) or wide (vertical), `rounded-full`, `bg-muted`; the
  selected range is `bg-primary`; thumbs are 12 px discs.
- The thumb is white with a `ring` border in both themes so it reads against track and
  background. Do not restyle it per theme.

### States

| State | Visual |
| --- | --- |
| Default | Track + filled range + thumb |
| Hover | Thumb gains a 3 px ring |
| Focus-visible | Thumb ring |
| Active/drag | Thumb ring stays; value updates continuously |
| Disabled | 50% opacity, no pointer events |

### Accessibility

- Each thumb is a slider with `aria-valuemin`, `aria-valuemax`, `aria-valuenow`.
- Arrow keys step by `step`; `Home`/`End` jump to bounds; `PageUp`/`PageDown` use a larger
  step where supported.
- Always show the current value as text next to the slider (`ProgressValue` styling or a
  `FieldDescription`) — a slider alone cannot be read precisely.
- Range sliders must not cross thumbs; enforce `minStepsBetweenValues`.

### Composition

```tsx
<Field>
  <div className="flex items-center justify-between">
    <FieldLabel htmlFor="zoom">Zoom</FieldLabel>
    <span className="text-caption text-muted-foreground tabular-nums">{zoom}%</span>
  </div>
  <Slider id="zoom" min={50} max={200} step={10} defaultValue={[100]} />
</Field>
```

---

## 2.11 Combobox

**Purpose.** A searchable select. The user types to filter, then picks from the list.

**Use when**
- There are too many options to scan (people, projects, tags, countries).
- The user knows part of the value and wants to filter.
- Multiple values must be selected as removable chips.

**Don't use when**
- Fewer than ~10 static options → `Select`.
- The value is free text with no fixed list → `Input` with suggestions is still a combobox,
  but do not fake it with a `Select`.
- The list is remote but tiny and stable → `Select`.

### Parts

| Part | Purpose |
| --- | --- |
| `Combobox` | Root; `items`, `value`, `onValueChange`, `multiple` |
| `ComboboxInput` | Text input with optional trigger and clear; `showTrigger`, `showClear` |
| `ComboboxContent` | Popup surface, sized to the anchor |
| `ComboboxList` | Scrollable list, max ~288 px tall |
| `ComboboxItem` | One option; check indicator when selected |
| `ComboboxEmpty` | Shown when filtering yields nothing |
| `ComboboxGroup` / `ComboboxLabel` | Grouping |
| `ComboboxCollection` | Renders grouped items |
| `ComboboxChips` / `ComboboxChip` / `ComboboxChipsInput` | Multi-select chip input |
| `useComboboxAnchor` | Anchor for chip layouts |

### States

| State | Visual |
| --- | --- |
| Default | Input group with chevron |
| Typing | Filtered list; empty state if no match |
| Open | Popup aligned to the input, `shadow-md` |
| Highlighted | `data-highlighted` → `bg-accent` |
| Selected | Check indicator; input shows the label |
| Clearable | Trailing clear button replaces the chevron when a value exists |
| Disabled | 50% opacity on the input group |
| Invalid | Destructive ring on the input group |

### Accessibility

- The input is a combobox: `aria-expanded`, `aria-controls`, `aria-activedescendant` are
  managed by the primitive.
- Arrow keys move the highlight, `Enter` selects, `Escape` closes, typing filters.
- Announce the result count when it changes ("3 results").
- For multi-select, chips are removable with `Backspace` when the input is empty and each
  chip's remove button has an accessible name.
- The empty state must suggest a next step ("No projects match. Clear the filter.").

### Composition

```tsx
<Field>
  <FieldLabel htmlFor="assignee">Assignee</FieldLabel>
  <Combobox items={people} defaultValue={null}>
    <ComboboxInput id="assignee" placeholder="Search people…" showClear />
    <ComboboxContent>
      <ComboboxEmpty>No people found.</ComboboxEmpty>
      <ComboboxList>
        {people.map((person) => (
          <ComboboxItem key={person.value} value={person.value}>
            {person.label}
          </ComboboxItem>
        ))}
      </ComboboxList>
    </ComboboxContent>
  </Combobox>
</Field>
```

> Keep `ComboboxEmpty` inside `ComboboxContent` so it can observe the filtered list.

---

## 2.12 Label

**Purpose.** The visible, clickable name of a control.

**Use when** every time a control needs a name. It is the default label primitive.

**Don't use when** the text is a heading for a group — use `FieldLegend`.

### Behavior and states

A `<label>` with 14 px medium text. Clicking it focuses or toggles its control. It dims to
50% when an ancestor `Field` is disabled (`data-disabled`) or when the control itself is
disabled (`peer-disabled`). It supports a trailing hint inline.

### Accessibility

- Always associate with `htmlFor` / `id`, or wrap the control.
- Do not use `Label` as a substitute for a heading.
- Keep labels short and noun-based; put instructions in `FieldDescription`.
- Never hide a label with `display: none` — use `sr-only` if the design truly needs it.

---

## 2.13 Field

**Purpose.** The layout and state container for one control.

**Use when** building any form field. It gives consistent spacing, orientation, and the
invalid/disabled cascade.

### API

| Part | Purpose |
| --- | --- |
| `Field` | `orientation`: `vertical` (default), `horizontal`, `responsive` |
| `FieldLabel` | Label with peer/group state handling; may wrap the control for choice cards |
| `FieldTitle` | Label-styled non-label text (for composed controls) |
| `FieldDescription` | Helper text, muted, 14 px |
| `FieldError` | Error text, destructive, `role="alert"`; accepts `errors` array and dedupes |
| `FieldContent` | Stacks label + description beside a control in horizontal layouts |
| `FieldGroup` | Vertical stack of fields with 20 px gaps |
| `FieldSeparator` | Divider, optionally with centered text |
| `FieldSet` / `FieldLegend` | Semantic group and its legend |

### Orientation

| Orientation | Use |
| --- | --- |
| `vertical` | Default. Label above control. Best for forms. |
| `horizontal` | Control left, content right (checkbox, switch, radio). |
| `responsive` | Vertical until the field group container is `@md`, then horizontal. |

### States

`data-invalid="true"` colors the label and description destructive and is the single
source of truth for field-level error styling. `data-disabled="true"` dims labels and
descriptions. `FieldError` disappears entirely when there is no message — it does not
reserve space.

### Accessibility

- `Field` is a `role="group"`; `FieldSet` is a real `<fieldset>` with a `<legend>`.
- `FieldError` already announces itself; do not add `aria-live` around it.
- `errors` accepts `Array<{ message?: string }>` (for example from a form library) and
  renders a bulleted list when there are multiple unique messages.
- Helper and error text need `id`s referenced by `aria-describedby` on the control.

### Composition

```tsx
<FieldGroup>
  <FieldSet>
    <FieldLegend>Profile</FieldLegend>
    <FieldDescription>This information appears on your shared links.</FieldDescription>
    <FieldGroup>
      <Field>
        <FieldLabel htmlFor="name">Display name</FieldLabel>
        <Input id="name" />
      </Field>
      <Field data-invalid={!!errors.email}>
        <FieldLabel htmlFor="email">Email</FieldLabel>
        <Input id="email" type="email" aria-invalid={!!errors.email} />
        <FieldError errors={errors.email} />
      </Field>
    </FieldGroup>
  </FieldSet>
</FieldGroup>
```

---

## 2.14 Field Set and Legend

**Purpose.** Group related fields under one question, and expose that grouping to
assistive technology.

**Use when**
- Several controls answer one question (address, notification preferences).
- A `RadioGroup` or checkbox list needs a shared name.
- A form has clear sections that deserve a heading.

**Don't use when** the grouping is purely visual — use spacing and a `heading-sm`.

### API and behavior

`FieldSet` renders a real `<fieldset>` with `gap-4`; `FieldLegend` renders a `<legend>` with
`variant="legend"` (16 px) or `variant="label"` (14 px). Using a real fieldset matters:
screen readers announce the legend with each control inside it. Do not recreate it with a
`div` and a `p`.

### Accessibility

- One legend per set, written as a question or noun phrase ("Notification channels").
- Do not nest fieldsets more than two levels deep.
- Disabled fieldsets disable every control inside; prefer disabling individual fields so
  users can still read the values.

---

## 3. Rules for this category

1. **Label above, description below, error in place of description.** No placeholder labels.
2. **32 px is the default control height.** Do not mix 28 px and 32 px in the same column.
3. **Invalid needs both markers:** `data-invalid` on the field and `aria-invalid` on the control.
4. **Never validate on the first keystroke.** Blur and submit are the triggers.
5. **Read-only is not disabled.** Read-only keeps contrast and focusability; disabled does not.
6. **One column.** Use `FieldGroup` for rhythm, not a grid of unrelated inputs.
7. **Units live in the field.** `InputGroupText` inside the input, not in the label.
8. **Every control is keyboard-complete.** Tab reaches it, arrows move within groups,
   `Escape` closes popups, and focus returns to the trigger.
9. **No custom control colors.** Invalid, disabled, focus and checked states come from the
   component variants.

---

## 4. Related documents

- [Actions](./actions.md) — submit and cancel buttons, destructive confirmation
- [Navigation](./navigation.md) — command palette as a form entry point
- [Feedback](./feedback.md) — inline alerts, toasts for save results
- [Patterns](../patterns.md#36-form-layout) — full form layout and recipes
- [Foundations](../foundations.md) — spacing, type scale, focus ring
