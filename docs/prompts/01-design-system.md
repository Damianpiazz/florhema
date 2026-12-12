# Create a Complete Professional Design System - Florhema

Act as a Senior Product Designer, Design Systems Architect, and UI/UX Specialist.

Create a complete, production-quality Design System for a modern desktop application named **Florhema**.

The design system must be inspired by the official shadcn/ui design language, following its conventions, semantic color tokens, component patterns, accessibility standards, and design principles.

The target implementation stack is:

- React
- TypeScript
- Tauri 2
- Tailwind CSS v4
- shadcn/ui
- Base UI
- Nova preset
- Lucide Icons

This is a desktop-first application. The design system must prioritize desktop usability while remaining responsive and adaptable.

Do not create a marketing website. Create a reusable product UI design system and component library.

---

# 1. Design Philosophy

Create a design language that is:

- Minimalist and professional.
- Clean, modern, and functional.
- Consistent across all screens and components.
- Accessible and easy to understand.
- Neutral and understated.
- Suitable for a professional desktop productivity application.

Follow shadcn/ui principles:

- Semantic design tokens instead of hardcoded colors.
- Consistent spacing and sizing scales.
- Predictable component behavior.
- Clear visual hierarchy.
- Accessible contrast.
- Subtle borders and shadows.
- Consistent interaction states.
- Reusable component patterns.

Avoid unnecessary gradients, excessive shadows, decorative elements, and inconsistent border radii.

Use a neutral grayscale foundation, matching the default shadcn/ui color system.

# 2. Color System

Use the default shadcn/ui neutral color palette.

Do not introduce a custom brand color.

Create a complete semantic color token system.

## Required semantic tokens

- background
- foreground
- card
- card-foreground
- popover
- popover-foreground
- primary
- primary-foreground
- secondary
- secondary-foreground
- muted
- muted-foreground
- accent
- accent-foreground
- destructive
- destructive-foreground
- border
- input
- ring

Also define:

- chart-1
- chart-2
- chart-3
- chart-4
- chart-5

And all sidebar tokens:

- sidebar
- sidebar-foreground
- sidebar-primary
- sidebar-primary-foreground
- sidebar-accent
- sidebar-accent-foreground
- sidebar-border
- sidebar-ring

Use the default shadcn neutral palette values and conventions.

Create both Light Mode and Dark Mode.

Light and dark themes must preserve the same semantic meaning. Components must never depend directly on a specific hexadecimal color.

Show the complete palette with:

- Token name.
- Color swatch.
- HEX value.
- Semantic purpose.
- Light and dark variants.

Include accessible foreground/background combinations and ensure WCAG AA contrast for normal text whenever applicable.

# 3. Typography System

Use **Inter** as the primary sans-serif typeface.

Use a consistent typographic scale.

Define the following typography tokens:

## Display

- display-xl
- display-lg
- display-md

## Headings

- heading-xl
- heading-lg
- heading-md
- heading-sm

## Body

- body-lg
- body-md
- body-sm

## Labels

- label-lg
- label-md
- label-sm

## Supporting text

- caption
- overline
- helper-text

## Monospace

Use JetBrains Mono for code, IDs, technical values, and keyboard shortcuts.

For every typography token define:

- Font family.
- Font size.
- Font weight.
- Line height.
- Letter spacing.
- Typical usage.

Use a restrained typographic hierarchy.

Avoid excessive font weights and unnecessary uppercase text.

# 4. Spacing System

Use a consistent spacing scale based on a 4px base unit.

Define these tokens:

- space-0: 0px
- space-1: 4px
- space-2: 8px
- space-3: 12px
- space-4: 16px
- space-5: 20px
- space-6: 24px
- space-8: 32px
- space-10: 40px
- space-12: 48px
- space-16: 64px
- space-20: 80px
- space-24: 96px

Document when to use each spacing value.

Define semantic spacing rules for:

- Component internal padding.
- Form field spacing.
- Button groups.
- Card content.
- Section spacing.
- Page margins.
- Sidebar navigation.
- Dialog content.
- Tables and lists.

Maintain consistent visual rhythm.

# 5. Border Radius System

Create a unified radius scale:

- radius-none: 0px
- radius-sm: 4px
- radius-md: 6px
- radius-lg: 8px
- radius-xl: 12px
- radius-2xl: 16px
- radius-full: 9999px

Define the recommended usage:

- Small decorative elements: radius-sm.
- Menu items and compact controls: radius-md.
- Buttons, inputs, and selects: radius-lg.
- Cards and dialogs: radius-xl.
- Large containers: radius-2xl.
- Pills and badges: radius-full.

Use consistent radii throughout the system.

# 6. Borders, Shadows and Elevation

Define border tokens:

- border-default
- border-subtle
- border-strong
- border-focus

Use subtle borders as the primary method of visual separation.

Define elevation levels:

- elevation-0: flat surfaces.
- elevation-1: subtle cards.
- elevation-2: dropdowns and popovers.
- elevation-3: dialogs and floating panels.

Avoid heavy shadows.

# 7. Icon System

Use Lucide Icons.

Define standard icon sizes:

- 12px: compact metadata.
- 14px: compact controls.
- 16px: standard buttons and inputs.
- 20px: navigation and common actions.
- 24px: prominent empty states and visual indicators.

Use consistent stroke weight and alignment.

Do not mix icon libraries.

# 8. Component Library

Create a comprehensive component library following shadcn/ui conventions and Base UI behavior.

Organize components into the following categories.

## A. Actions

- Button
- Button Group
- Toggle
- Toggle Group
- Dropdown Menu
- Context Menu

Button variants:

- Default / Primary
- Secondary
- Destructive
- Outline
- Ghost
- Link

Button sizes:

- Extra Small
- Small
- Default
- Large
- Icon
- Icon Small
- Icon Large

Show states:

- Default
- Hover
- Focus
- Active
- Disabled
- Loading

## B. Form Controls

- Input
- Textarea
- Input Group
- Input OTP
- Select
- Native Select
- Checkbox
- Radio Group
- Switch
- Slider
- Combobox
- Label
- Field
- Fieldset
- Form Description
- Form Message

Show:

- Default state.
- Focus state.
- Invalid state.
- Disabled state.
- Read-only state.
- Required state.
- Helper text.
- Error message.

Use Field and Label consistently to structure forms.

## C. Navigation

- Sidebar
- Navigation Menu
- Tabs
- Breadcrumb
- Pagination
- Menubar
- Command
- Command Dialog

Design navigation specifically for desktop applications.

Include:

- Expanded sidebar.
- Collapsed sidebar.
- Active navigation item.
- Hover navigation item.
- Nested navigation.
- Navigation groups.
- Keyboard navigation indicators.

## D. Data Display

- Card
- Table
- Data Table
- Badge
- Avatar
- Avatar Group
- Separator
- Skeleton
- Progress
- Spinner
- Kbd
- Empty State
- Item
- Scroll Area
- Aspect Ratio

Data tables must include:

- Column headers.
- Sorting indicators.
- Selection checkboxes.
- Row actions.
- Hover states.
- Empty state.
- Loading state.
- Pagination.
- Responsive behavior.

## E. Feedback

- Alert
- Alert Dialog
- Toast
- Sonner
- Progress
- Skeleton
- Spinner

Include:

- Success.
- Information.
- Warning.
- Destructive.
- Loading.

Use feedback components according to the importance and urgency of the message.

## F. Overlays

- Dialog
- Alert Dialog
- Sheet
- Drawer
- Popover
- Tooltip
- Hover Card
- Dropdown Menu
- Context Menu

Define appropriate sizes, spacing, backdrops, shadows, focus behavior, and dismissal behavior.

## G. Layout

- Accordion
- Collapsible
- Resizable Panels
- Separator
- Scroll Area
- Card
- Aspect Ratio

Create reusable layout patterns for desktop screens.

## H. Advanced Components

- Calendar
- Date Picker
- Carousel
- Chart
- Command Palette
- Input OTP

Use charts with a restrained visual style and semantic chart colors.

# 9. Component Usage Guidelines

For every component, document:

1. Component name.
2. Purpose.
3. When to use it.
4. When NOT to use it.
5. Available variants.
6. Available sizes.
7. Interaction states.
8. Accessibility considerations.
9. Related components.
10. Recommended composition patterns.

Include practical examples of component combinations.

Examples:

- Button + Dialog.
- Input + Field + Label + Field Description.
- Select + Field.
- Table + Pagination.
- Sidebar + Navigation Menu.
- Dropdown Menu + Button.
- Alert Dialog + Destructive Button.
- Tooltip + Icon Button.

Establish clear rules about which component should be used in each situation.

# 10. Application Layout Patterns

Create reusable desktop application layouts:

## Main Application Shell

- Sidebar.
- Top navigation / Header.
- Main content area.
- Optional contextual panel.
- Responsive layout behavior.

## Page Header

- Breadcrumb.
- Page title.
- Description.
- Primary action.
- Secondary actions.

## List Page

- Page header.
- Search input.
- Filters.
- Toolbar.
- Data table.
- Pagination.

## Detail Page

- Breadcrumb.
- Header.
- Information cards.
- Tabs.
- Related data.

## Form Page

- Page header.
- Form sections.
- Field groups.
- Validation messages.
- Save and cancel actions.

## Dashboard

- Page title.
- Metric cards.
- Charts.
- Activity list.
- Filters.

# 11. Interaction and Accessibility

Follow accessible interaction patterns.

Include:

- Visible focus indicators.
- Keyboard navigation.
- Correct disabled states.
- Clear hover and active states.
- Accessible color contrast.
- Consistent focus rings.
- Appropriate tooltip behavior.
- Clear validation feedback.

Do not rely on color alone to communicate status.

# 12. Design System Documentation

Organize the document into clear sections:

1. Overview.
2. Design Principles.
3. Color Tokens.
4. Typography.
5. Spacing.
6. Border Radius.
7. Borders.
8. Shadows and Elevation.
9. Icons.
10. Components.
11. Component Usage Guidelines.
12. Application Layout Patterns.
13. Interaction States.
14. Accessibility.
15. Do's and Don'ts.

Include a visual token reference and component showcase.

# 13. Final Quality Requirements

The final result must be:

- Visually consistent.
- Professionally structured.
- Reusable.
- Scalable.
- Suitable for a real desktop application.
- Compatible with shadcn/ui conventions.
- Compatible with Base UI.
- Compatible with Tailwind CSS v4.
- Ready to be translated into React components.

Do not invent unnecessary components when an official shadcn/ui component already solves the problem.

Do not create arbitrary colors, radii, spacing, or typography values outside the defined scales.

Use semantic tokens everywhere.

Prioritize consistency, accessibility, simplicity, and maintainability.

The result should look and behave like a carefully designed professional product UI kit, not a generic UI component collection.
