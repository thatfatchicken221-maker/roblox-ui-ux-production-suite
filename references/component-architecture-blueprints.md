# Component Architecture Blueprints

Use these patterns to keep UI systems scalable without forcing every experience into the same folder layout.

## Screen-level separation

~~~text
GameUI (ScreenGui)
├── Screens
│   ├── MainMenu
│   ├── Inventory
│   └── Settings
├── SharedComponents
│   ├── Buttons
│   ├── Cards
│   ├── Modal
│   └── StatusToast
└── UIController (LocalScript)
~~~

Suggested responsibilities:
- Screen: composition and the elements belonging to one task.
- Component: one reusable visual/interaction unit.
- Controller: connect component events and coordinate screen state.
- Theme: central colours, spacing, typography, radii, and motion.
- Data adapter: converts trusted project data into display models.

Inspect the existing project first. Do not rename or move existing systems without a reason.

## Component contract template

For every reusable component, document:
- Name and purpose.
- Required class and parent.
- Required child objects.
- Configurable properties.
- Events/callbacks.
- Supported states.
- Responsive behaviour.
- Lifetime owner and cleanup method.
- Dependencies and assumptions.

## Example: card composition contract

~~~text
ItemCard (Frame)
├── SelectButton (TextButton or ImageButton)
│   ├── Icon (ImageLabel)
│   ├── ItemName (TextLabel)
│   ├── StateBadge (TextLabel)
│   └── SelectionStroke (UIStroke)
└── CountLabel (TextLabel)
~~~

The card emits a selection intent with a stable item ID. It should not decide whether the item is owned, grant it, or perform a purchase. Those decisions belong to authoritative game data and server logic.

## When to use modules

Use a ModuleScript when multiple screens need the same behaviour or visual component. Keep one-off layout code local when extracting it would add more complexity than reuse. Avoid circular module dependencies.

## Review questions

Can this component be reused with different content? Is its contract clear? Does it own its events? Can it be destroyed safely? Can its state be tested independently? Does it contain server authority that should not be in a client component?
