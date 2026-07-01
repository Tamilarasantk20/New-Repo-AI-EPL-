# Design System

This project uses the following design system packages. Please read them before anything else.

**MUST READ IN FULL**

- [EplUiInternalBrandRefresh33125 Guidelines](../src/EplUiInternalBrandRefresh33125/guidelines/Guidelines.md) - EPL | UI Internal (Brand Refresh 3.31.25) guidelines

## Before applying styles

Before hardcoding a color, spacing, radius, font-size, or any other style
value, check the kit's stylesheet (imported per `setup.md`) for a CSS
custom property that fits — e.g. `--primary-button`, `--text-default`,
`--spacer-md`. Use the property via `var(--name)` (or the matching
Tailwind utility, if the kit defines one) rather than a raw hex / px /
rem value. Hardcoded values bypass the kit's theming and break dark mode,
re-skinning, and any future token changes.
