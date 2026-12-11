# CSS conventions

## Components

- When several domain concepts share a shape, give the shape its own component
  class and name it for the shape, such as `frame`.
- Use a part class for a piece or section that belongs to one component, such
  as a frame's header.
- Put a variant class beside the component or part class it varies, such as
  `button button--danger`.
- When an element has two roles, give it the component or part class for each,
  such as `frame-item setting-item`.
- Let a containing component set only the position and size of the components
  inside it.

## Naming

- Name a component class in lowercase words separated by dashes, such as
  `date-picker`.
- Name a part class for its component class, followed by a single dash and the
  part, such as `frame-header`.
- Name a variant class for its component or part class, followed by a double
  dash and the variant, such as `date-picker--compact`.

## Selectors

- Style through classes, not IDs.
- Style a state through the attribute or pseudo-class that describes it, such
  as `[aria-current]` or `:disabled`. Use a variant class for a state that has
  neither, such as `frame-item--dragging`.
- Nest variants and states inside the rule they change, with `&`.

## Declarations

- Take colors, spacing, type sizes, radii, and line widths from theme
  variables.
- Use logical properties, such as `padding-inline`, not physical ones, such as
  `padding-left`.
- Separate a rule's declarations into paragraphs with blank lines, in the order
  layout, border, text, and color.
- Order layout declarations as position, place in the parent, display and
  arrangement of children (including `gap`), size, margin, padding, and
  overflow.
- Put `cursor` and other interaction properties with text, and `opacity` with
  color.
- Put `background-color` before `color`.
- Put nested rules after the declarations, with states before variants, and a
  blank line before each.

## Responsive layout

- Use a container query for a layout that depends on its component's width, and
  a media query for a fact about the device.
- Keep a control that appears on hover visible on touch screens.

## Comments

- Comment only browser and layout workarounds.
