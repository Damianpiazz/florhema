# Conversational surfaces

The AI/chat primitives shipped with the component registry: messages, bubbles, scrolling,
attachments, code blocks, markers, activity traces and guided questionnaires.

> Files: `desktop/src/components/ui/{message,bubble,message-scroller,attachment,code-block,marker,trace,questionnaire}.tsx`
> Status: **installed and specified, not yet used by a screen.** Treat this document as the
> contract for building a conversational surface; the same token, spacing and focus rules apply.
> Related: [Data display](./data-display.md) · [Forms](./forms.md) · [Patterns](../patterns.md)

---

## 1. When this family is appropriate

| Need | Use | Why |
| --- | --- | --- |
| A turn-by-turn dialogue | `Message` + `Bubble` | Clear speaker separation |
| Long, scrolling history | `MessageScroller` | Anchoring, autoscroll, jump-to-end |
| Files the user attached or received | `Attachment` | States, media, actions in one unit |
| Code or a command in a message | `CodeBlock` | Copy, wrapping, line numbers |
| A timestamp or day divider | `Marker` | Low-emphasis separator |
| Agent/tool steps and their result | `Trace` | Status without a wall of text |
| A short guided sequence of questions | `Questionnaire` | One question per step, keyboard-first |

**Rule:** a conversational surface is still product UI. No avatars with gradients, no colored
message bubbles, no chat metaphors in screens that are not a conversation. `primary` and
`muted` carry the exchange; `destructive` is the only chromatic accent.

---

## 2. Component index

| Component | One-line purpose |
| --- | --- |
| [Message](#21-message) | One turn: avatar, header, content, footer |
| [Bubble](#22-bubble) | The visual body of a turn, with variants |
| [Message Scroller](#23-message-scroller) | Scroll container with anchoring and jump controls |
| [Attachment](#24-attachment) | File or media chip with upload state |
| [Code Block](#25-code-block) | Code with title, actions, copy and diff lines |
| [Marker](#26-marker) | Inline divider, notice or timestamp |
| [Trace](#27-trace) | Agent/tool activity line with status |
| [Questionnaire](#28-questionnaire) | Stepped intake form |

---

## 2.1 Message

**Purpose.** A single turn in a conversation, from one speaker.

**Use when**
- You are rendering a dialogue with distinct authors.
- A turn needs an avatar, a name/timestamp header, a body and footer actions.

**Don't use when**
- The content is a notification — use `Alert` or `Toast`.
- There is one static block of text — use `Card` or plain prose.
- You need a form — use `Field` and the form controls.

### Parts

`MessageGroup` · `Message` · `MessageAvatar` · `MessageContent` · `MessageHeader` ·
`MessageFooter`.

- `MessageGroup` stacks turns with `gap-2`.
- `Message` is a two-column flex row; `align="end"` reverses it for the current user.
- `MessageAvatar` is bottom-aligned (`self-end`) and shifts up when a footer exists.
- `MessageHeader` / `MessageFooter` are 12 px muted labels (author, time, actions).

### Variants and sizes

There is one size. `align` is `start` (default, other speakers) or `end` (the local user).
The visual weight comes from `Bubble`, not from `Message` itself.

### States

Messages are static. Hover reveals footer actions; there is no selected or pressed state.
Streaming text uses `shimmer` on the title/line, never on the whole bubble.

### Accessibility

- The author must be readable, not only an avatar: keep a name in `MessageHeader`.
- `MessageAvatar` is decorative unless it is the only identity — then give the image alt text.
- Do not announce every new turn. If the transcript is live, announce only the newest
  message in a polite region, or rely on `MessageScroller` visibility.
- Footer actions need accessible names; icon-only buttons follow the icon-button rule.

### Composition

```tsx
<MessageGroup>
  <Message>
    <MessageAvatar>
      <Avatar className="size-8"><AvatarFallback>FL</AvatarFallback></Avatar>
    </MessageAvatar>
    <MessageContent>
      <MessageHeader>Florhema · 09:41</MessageHeader>
      <Bubble variant="muted">
        <BubbleContent>I exported the three invoices.</BubbleContent>
      </Bubble>
      <MessageFooter>
        <Button variant="ghost" size="icon-xs" aria-label="Copy message">
          <CopyIcon />
        </Button>
      </MessageFooter>
    </MessageContent>
  </Message>
</MessageGroup>
```

---

## 2.2 Bubble

**Purpose.** The surface that carries a turn's content, and optionally reactions.

**Use when**
- A message needs a visual body distinct from the page.
- A short system or error notice should read as part of the dialogue.

**Don't use when**
- The content is a table, a chart or a multi-section answer — render those at message level
  with no bubble (use `variant="ghost"`).
- You want a card. `Card` is for objects, `Bubble` is for speech.

### Variants

| Variant | Surface | Use |
| --- | --- | --- |
| `default` | `primary` / `primary-foreground` | The local user's turn |
| `secondary` | `secondary` | A quieter speaker |
| `muted` | `muted` | Assistant or system turns |
| `tinted` | Primary-derived soft neutral | Emphasis without introducing a hue |
| `outline` | `background` + `border-border` | When the page is already muted |
| `ghost` | Transparent, no padding | Long answers, tables, code |
| `destructive` | `destructive/10` + `destructive` text | Failed turn or refused action |

`tinted` derives its value from `--primary` at low chroma. With the neutral palette it reads as
a soft gray, **not** a brand color. Do not reach for it expecting color.

### Anatomy

`BubbleGroup` · `Bubble` · `BubbleContent` · `BubbleReactions`.

- Max width is 80% of the column; `ghost` is full width.
- `BubbleContent` is the padded, rounded surface. It can render as a `button` or `a` for a
  clickable message (for example, a search result); it then gains hover, focus ring and a
  text-left alignment.
- `BubbleReactions` is a pill pinned to the bubble edge with a `ring-card` cutout.

### States

| State | Behavior |
| --- | --- |
| Hover | Only when the bubble content is interactive (`button`/`a`): surface darkens one step |
| Focus visible | Interactive content gets `border-ring` + `ring-3 ring-ring/50` |
| Streaming | Content grows in place; do not re-mount the bubble |
| Error | `destructive` variant plus a retry action in `MessageFooter` |
| Reactions | Selected reaction uses `bg-background` + border, not color alone |

### Accessibility

- A clickable bubble must be a real `button`/`a`; `BubbleContent` accepts `render`.
- Reaction pills need a label ("3 likes") and a pressed state, not just an emoji.
- Do not use `destructive` alone to say "failed" — include the word and a retry.

### Composition

```tsx
<Bubble align="end">
  <BubbleContent>Summarize the Q3 expenses.</BubbleContent>
</Bubble>

<Bubble variant="ghost">
  <BubbleContent>
    <p className="text-body-md">Here are the three largest categories.</p>
    <ChartContainer config={config}>{/* ... */}</ChartContainer>
  </BubbleContent>
</Bubble>
```

---

## 2.3 Message Scroller

**Purpose.** A scroll container built for transcripts: it keeps the reading position stable
when history is prepended and offers an explicit jump to the newest turn.

**Use when**
- The history can exceed the viewport.
- New turns arrive while the user is reading older content.
- You need "scroll to end" without hijacking the scrollbar.

**Don't use when**
- The content is a normal page — use `ScrollArea`.
- There is no streaming or prepending; a plain `overflow-y-auto` is enough.

### Parts and props

| Part | Purpose | Key props |
| --- | --- | --- |
| `MessageScrollerProvider` | Owns autoscroll and anchoring | `autoScroll`, `defaultScrollPosition` (`start`/`end`/`last-anchor`), `scrollEdgeThreshold`, `scrollPreviousItemPeek`, `scrollMargin` |
| `MessageScroller` | Root, full height | — |
| `MessageScrollerViewport` | The scrollable region | `preserveScrollOnPrepend` |
| `MessageScrollerContent` | Column with `gap-6` | `spacerClassName` |
| `MessageScrollerItem` | A turn, content-visibility optimized | `messageId`, `scrollAnchor` |
| `MessageScrollerButton` | Floating jump control | `direction` (`start`/`end`), `behavior`; renders as a `Button` |

Hooks: `useMessageScroller` (`scrollToEnd`, `scrollToStart`, `scrollToMessage`),
`useMessageScrollerScrollable`, `useMessageScrollerVisibility`.

- `defaultScrollPosition="end"` opens a conversation at the newest turn.
- `scrollAnchor` marks the turn that should stay fixed when older items load above it.
- The jump button self-hides (`data-active=false`) when there is nothing to scroll; the
  animation is a 200 ms translate/scale/opacity, reduced-motion aware by Tailwind defaults.
- `preserveScrollOnPrepend` is the difference between a stable read and a jump.

### States

| State | Behavior |
| --- | --- |
| At end | End button hidden |
| Scrolled up | Start/end buttons appear per direction |
| Autoscrolling | Scrollbar thumb and track turn transparent |
| Pending scroll | Viewport is invisible until the position is restored |
| Empty | Render `Empty` inside the content, not a fake message |

### Accessibility

- The viewport is a keyboard-scrollable region; keep it focusable and labeled
  (`aria-label="Conversation"`).
- The jump button has a screen-reader label ("Scroll to end") and is a real button.
- Do not set `aria-live` on the whole transcript — it re-reads history. Announce only the
  newest turn, politely.
- Respect reduced motion: the jump scroll uses `behavior` from the caller; pass `"auto"` when
  the user prefers reduced motion.

### Composition

```tsx
<MessageScrollerProvider defaultScrollPosition="end" autoScroll>
  <MessageScroller className="min-h-0 flex-1">
    <MessageScrollerViewport aria-label="Conversation">
      <MessageScrollerContent>
        {turns.map((turn) => (
          <MessageScrollerItem key={turn.id} messageId={turn.id}>
            <Message align={turn.author === "me" ? "end" : "start"}>
              {/* ... */}
            </Message>
          </MessageScrollerItem>
        ))}
      </MessageScrollerContent>
    </MessageScrollerViewport>
    <MessageScrollerButton direction="end" />
  </MessageScroller>
</MessageScrollerProvider>
```

---

## 2.4 Attachment

**Purpose.** A file, image or link shown as a compact unit with upload state and actions.

**Use when**
- The user attached something to a message or a form.
- A result includes a downloadable artifact.
- A composer needs a horizontal tray of pending files.

**Don't use when**
- The item is a record with fields — use `Item`.
- The list is navigational — use a table or list.

### Anatomy

`Attachment` · `AttachmentMedia` · `AttachmentContent` · `AttachmentTitle` ·
`AttachmentDescription` · `AttachmentActions` · `AttachmentAction` · `AttachmentTrigger` ·
`AttachmentGroup`.

- `AttachmentMedia` is a square 40 px frame; `variant="image"` fades to 60% until `done`.
- `AttachmentContent` holds title (truncated, medium) and description (12 px, muted).
- `AttachmentActions` is the visible action area; for vertical cards it floats top-right.
- `AttachmentTrigger` covers the whole chip with a real `button` (or `render` target).
- `AttachmentGroup` is a snap-scrolling horizontal tray with 12 px gaps.

### Variants and sizes

| Axis | Values | Notes |
| --- | --- | --- |
| `size` | `default`, `sm`, `xs` | 40/32/28 px media; radius 12/8/8 px |
| `orientation` | `horizontal`, `vertical` | Vertical is a 96 px card (120 px with content) |
| `state` | `idle`, `uploading`, `processing`, `error`, `done` | Drives border, shimmer and media tint |
| `AttachmentMedia variant` | `icon`, `image` | File-type icon vs thumbnail |

### States

| State | Visual |
| --- | --- |
| `idle` | Dashed border, no progress |
| `uploading` | Dashed border, title shimmers |
| `processing` | Solid border, title shimmers, media at 60% |
| `error` | `border-destructive/30`, destructive media tint and description |
| `done` | Solid border, full-opacity image |
| Hover | Only with a trigger/action: `bg-muted/50` |
| Focus | `focus-within:ring-1 ring-ring/50` on the chip |

### Accessibility

- The trigger needs a name ("Open invoice.pdf"), not just the filename as a tooltip.
- Progress must be text, not only shimmer: put "Uploading… 64%" in the description.
- Remove actions need a label that includes the filename.
- Error text uses the destructive role **and** a word ("Upload failed"), plus a retry.
- Images need alt text; decorative file icons are `aria-hidden`.

### Composition

```tsx
<AttachmentGroup>
  {files.map((file) => (
    <Attachment key={file.id} state={file.state} size="sm">
      <AttachmentMedia variant="icon"><FileTextIcon /></AttachmentMedia>
      <AttachmentContent>
        <AttachmentTitle>{file.name}</AttachmentTitle>
        <AttachmentDescription>{file.status}</AttachmentDescription>
      </AttachmentContent>
      <AttachmentActions>
        <AttachmentAction aria-label={`Remove ${file.name}`}>
          <XIcon />
        </AttachmentAction>
      </AttachmentActions>
      <AttachmentTrigger aria-label={`Open ${file.name}`} render={<button />} />
    </Attachment>
  ))}
</AttachmentGroup>
```

---

## 2.5 Code Block

**Purpose.** A code or command surface with a title bar, copy action and optional diff lines.

**Use when**
- A message or detail page shows code, JSON, a path or a shell command.
- The user must copy the exact content.
- A diff needs added/removed emphasis.

**Don't use when**
- The value is a single short token — use `Kbd` or inline `font-mono` text.
- The content is prose with one code word — use `<code>`.
- You need syntax highlighting from a library that is not installed; do not fake it.

### Anatomy

`CodeBlock` · `CodeBlockHeader` · `CodeBlockTitle` · `CodeBlockActions` ·
`CodeBlockCopyButton` · `CodeBlockContent` · `CodeBlockLine` · `CodeBlockFooter`.

- `variant` is `default` or `destructive` (failed command, invalid output).
- `size` is `default` or `sm` (12 px).
- `CodeBlockContent` accepts `wrap`, `lineNumbers` and `startLine`; it is always `dir="ltr"`
  and `tabIndex={0}` so it can be scrolled by keyboard.
- `CodeBlockLine variant` is `default`, `added`, `removed` or `highlighted`.
- `CodeBlockCopyButton` copies `value`, swaps to a check for 2 s, and announces "Copied".

### States

| State | Behavior |
| --- | --- |
| Hover / focus-within | Actions fade in (they are always visible on touch) |
| Copied | Check icon + polite live-region "Copied" |
| Focus | The action gets the button ring; the `pre` gets `ring-3 ring-ring/50` |
| Horizontal overflow | Scroll fade affordance; content keeps `min-w-max` unless `wrap` |

### Accessibility

- Keep the language out of the visual title only if the content itself identifies it; the
  title is a label, not metadata.
- The copy button has `aria-label` "Copy" / "Copied".
- Long lines must be scrollable, not clipped: the `pre` is focusable for that reason.
- Do not rely on `+`/`−` glyphs alone for diff meaning; keep the line in context.

### Composition

```tsx
<CodeBlock size="sm">
  <CodeBlockHeader>
    <CodeBlockTitle>terminal</CodeBlockTitle>
    <CodeBlockActions>
      <CodeBlockCopyButton value="pnpm build" />
    </CodeBlockActions>
  </CodeBlockHeader>
  <CodeBlockContent lineNumbers>pnpm build
pnpm test</CodeBlockContent>
</CodeBlock>
```

---

## 2.6 Marker

**Purpose.** A low-emphasis line inside a conversation: a date divider, a system notice, a
"new messages" boundary.

**Use when**
- The transcript needs a time or day separation.
- A system event should read inline but quieter than a bubble.
- A section needs a labeled separator.

**Don't use when**
- It is a status badge — use `Badge`.
- It is a full notice with actions — use `Alert`.

### Variants

| Variant | Shape | Use |
| --- | --- | --- |
| `default` | Icon + text | Timestamp, inline note |
| `separator` | Rule — text — rule | Day divider, "New" boundary |
| `border` | Bottom border | Section break above following content |

`Marker` renders a `div` by default and accepts `render` for a `time`, `p` or `span`.
`MarkerIcon` is `aria-hidden` and 16 px; `MarkerContent` carries the readable text.

### States and accessibility

Markers are static. A `time` element should carry `dateTime`; the visible text stays
human-readable ("Yesterday"). Do not use a marker as the only cue for unread content —
combine it with a count or a heading.

---

## 2.7 Trace

**Purpose.** A single agent or tool step, with a status and optional expandable detail.

**Use when**
- The surface shows what the system did before answering.
- Steps can fail and the failure needs to be visible.
- Detail is optional and should not dominate the answer.

**Don't use when**
- The list is a task list for the user — use `Item` with a checkbox.
- The content is the answer itself — use a bubble or prose.

### Parts

`Trace` · `TraceLine` · `TraceIcon` · `TraceTitle` · `TraceDescription` ·
`TraceCollapsible` · `TraceCollapsibleTrigger` · `TraceCollapsibleContent`.

- `TraceLine status` is `running` (title shimmers), `error` (destructive), or `pending`
  (60% opacity).
- `TraceDescription` is right-aligned, tabular, muted — duration, count or source.
- `TraceCollapsible` wraps `TraceCollapsibleTrigger` + `TraceCollapsibleContent`; the chevron
  rotates on expand and the panel animates height in 200 ms.
- A `TraceLine` inside a link or button becomes the click target, so keep one action per line.

### States

| State | Visual |
| --- | --- |
| `running` | Shimmer on title; spinner icon |
| `pending` | Reduced opacity |
| `error` | Destructive text and icon; detail stays available |
| Expanded | Chevron rotated, detail panel open |
| Reduced motion | Shimmer disabled (`motion-reduce:shimmer-none`) |

### Accessibility

- Status must be text: "Running", "Failed" — the color is a reinforcement.
- The trigger is a real button with `aria-expanded` from `Collapsible`; keep its label stable.
- Announce completion once, politely, not on every token of a running step.

### Composition

```tsx
<Trace>
  <TraceLine status="running">
    <TraceIcon><LoaderIcon /></TraceIcon>
    <TraceTitle>Reading 4 files</TraceTitle>
    <TraceDescription>1.2s</TraceDescription>
  </TraceLine>
  <TraceCollapsible>
    <TraceCollapsibleTrigger>
      <TraceLine status="error">
        <TraceIcon><CircleAlertIcon /></TraceIcon>
        <TraceTitle>Import failed</TraceTitle>
      </TraceLine>
    </TraceCollapsibleTrigger>
    <TraceCollapsibleContent>
      Row 12: expected a number.
    </TraceCollapsibleContent>
  </TraceCollapsible>
</Trace>
```

---

## 2.8 Questionnaire

**Purpose.** A stepped questionnaire: one question at a time, with progress, skip/back/next
and a final submit.

**Use when**
- Onboarding or intake has 3–10 short questions.
- Each question benefits from focus and a keyboard shortcut.
- The answers are a form payload, not a conversation.

**Don't use when**
- The form is 1–3 fields — use `Field` inline.
- Questions need conditional branching that the primitive cannot express; use a normal form.
- The user must review all answers at once — show a summary step or a form page.

### Anatomy and props

| Part | Purpose | Key props |
| --- | --- | --- |
| `Questionnaire` | Root `<form>` and step state | `items`, `defaultItem`, `item`, `onItemChange`, `shortcuts` (`letters`/`numbers`) |
| `QuestionnaireProgress` | "2 of 5" counter | state exposes `current`, `total`, `first`, `last` |
| `QuestionnaireItem` | One question `<fieldset>` | `name`, `required`, `multiple`, `invalid`, `onStatusChange` |
| `QuestionnaireTitle` / `Description` | Legend and help | — |
| `QuestionnaireChoices` / `Choice` | Option list | `value`, `checked`, `defaultChecked`, `disabled` |
| `QuestionnaireChoiceInput` | Visually hidden input | — |
| `QuestionnaireInput` | Free-text answer | `type` (text/email/number/date/…) |
| `QuestionnaireError` | Per-question error | shown when the item is invalid |
| `QuestionnaireActions` | Footer grid | — |
| `Previous` / `Skip` / `Next` / `Submit` | Navigation | inherit `Button` `variant`/`size` |

- `items` describes the flow (`name`, `required`, `choices`, `disabled`); `defaultItem`
  selects the starting question.
- `shortcuts="letters"` maps choices to A/B/C, `"numbers"` to 1/2/3; the hint renders in
  `QuestionnaireChoiceShortcut` only when a shortcut exists.
- A single-choice question is the default; `multiple` turns it into checkboxes.
- `required` blocks **Next** until answered; optional questions expose **Skip**.
- The footer order is Previous (left), Skip, Next/Submit (right). Submit replaces Next on the
  last item.

### States

| State | Visual |
| --- | --- |
| Unanswered | Neutral choice borders |
| Hover | `bg-muted/50` |
| Focus | Border `ring` + `ring-3 ring-ring/50` on the focused input |
| Checked | `border-primary/40`, `bg-muted`, filled indicator |
| Invalid | `border-destructive` on the choice or input; `QuestionnaireError` |
| Disabled | 50% opacity, no pointer events |
| Last step | Submit replaces Next |

### Accessibility

- The primitive renders a `fieldset`/`legend` pair; do not replace the legend with a `div`.
- The hidden input is focusable and the whole choice is its label — never attach `onClick`
  to the card without the input.
- `QuestionnaireError` is associated with the item; keep it `role="alert"` via the primitive
  and do not duplicate the message.
- Shortcuts are an enhancement, not the only path: every choice is tabbable and Enter works.
- Announce step changes politely; do not move focus silently to the next legend.

### Composition

```tsx
<Questionnaire
  items={[
    { name: "role", required: true, choices: roles.map((r) => ({ value: r })) },
    { name: "team", choices: teams.map((t) => ({ value: t })) },
    { name: "notes" },
  ]}
  shortcuts="numbers"
  onSubmit={save}
>
  <QuestionnaireProgress />
  <QuestionnaireItem name="role" required>
    <QuestionnaireTitle>What is your role?</QuestionnaireTitle>
    <QuestionnaireDescription>Used to pick a starter workspace.</QuestionnaireDescription>
    <QuestionnaireChoices>
      <QuestionnaireChoice value="design">
        <QuestionnaireChoiceInput />
        <QuestionnaireChoiceLabel>Design</QuestionnaireChoiceLabel>
        <QuestionnaireChoiceShortcut />
      </QuestionnaireChoice>
      {/* ... */}
    </QuestionnaireChoices>
    <QuestionnaireError>Pick a role to continue.</QuestionnaireError>
  </QuestionnaireItem>
  <QuestionnaireActions>
    <QuestionnairePrevious />
    <QuestionnaireSkip />
    <QuestionnaireNext />
    <QuestionnaireSubmit>Finish setup</QuestionnaireSubmit>
  </QuestionnaireActions>
</Questionnaire>
```

---

## 3. Composition recipes

### 3.1 A full turn

`Message` + `Bubble` + `MessageFooter` actions, inside a `MessageScrollerItem`.
Footer holds copy, retry and feedback; exactly one of them is primary.

### 3.2 Streaming answer with activity

`Trace` above a `Bubble variant="ghost"`. Collapse the trace once the answer starts; keep a
one-line summary ("Read 4 files · 1.2s") visible.

### 3.3 Composer with attachments

`AttachmentGroup` above an `InputGroup` with a paperclip `Button` and a send `Button`.
Uploads are `state="uploading"`, errors stay in the tray with a retry, and the send button is
disabled while any upload is in flight.

### 3.4 Code answer

`Bubble variant="ghost"` containing prose plus a `CodeBlock`. The block owns its copy action;
do not also add a "copy answer" button unless the answer is entirely code.

### 3.5 Guided intake

`Questionnaire` inside a `Dialog` **only** when the flow must block the app; otherwise use a
dedicated route with the same layout. Progress is always visible, Skip is absent on required
questions, and the last step's label describes the outcome ("Finish setup", not "Submit").

---

## 4. States and accessibility summary

| Component | Hover | Focus | Disabled | Error | Loading |
| --- | --- | --- | --- | --- | --- |
| Message | Footer actions only | On actions | — | `destructive` bubble | Shimmer on title |
| Bubble | Interactive content only | Ring on interactive content | — | `destructive` variant | Content grows in place |
| Message Scroller | — | Viewport + jump button | — | `Empty` state | Pending-scroll invisibility |
| Attachment | Chip surface | `focus-within` ring | — | `state="error"` | `uploading` / `processing` |
| Code Block | Actions fade in | Ring on `pre` and buttons | — | `destructive` variant | — |
| Marker | — | — | — | — | — |
| Trace | Text darkens in a link | Ring on trigger | — | `status="error"` | `status="running"` |
| Questionnaire | Choice surface | Ring on choice | 50% + no pointer | `invalid` + error text | — |

Non-negotiables:

1. **Status is never color alone.** Running, failed, uploading and selected all carry a word.
2. **One live region per surface.** Announce the newest turn or the finished step, never the
   whole transcript and never every token.
3. **Focus is visible and ordered.** A transcript is reachable; the composer is next; the
   jump control is not a tab trap.
4. **Reduced motion is respected.** Shimmer and jump animations degrade, not disappear into
   an invisible state.

---

## 5. Do and don't

| Do | Don't |
| --- | --- |
| Keep the assistant on `muted`, the user on `default` | Invent a brand bubble color |
| Use `ghost` for tables, charts and code | Cram a table into a 80%-width bubble |
| Show upload progress as text and shape | Rely on shimmer alone |
| Keep a trace summary after collapse | Leave a wall of completed steps expanded |
| Use `Marker` for the day divider | Use a bubble to say "Today" |
| Make every choice a real radio/checkbox | Build clickable divs with `onClick` |
| Announce one completion, politely | Put `aria-live` on the message list |
| Label the jump button for screen readers | Show an icon-only control with no name |
