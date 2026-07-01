# EPL Design System

**EPL | UI Internal (Brand Refresh 3.31.25)** — a headless, token-driven design
system generated from [Base-BNTS-DS](https://github.com/adityasivakumar-DS/Base-BNTS-DS).

Brand values live here; the architecture (three-tier tokens → headless components)
is inherited from the base. Components read CSS variables only — never hardcoded
values — so re-theming is a token edit + rebuild.

## What this repo is

| What | Where |
|------|-------|
| **Core tokens** — raw primitives (hex, px, weights) | `tokens/core/` |
| **Semantic tokens** — shadcn-compatible color contract + EPL intent roles | `tokens/semantic/` |
| **Base tokens** — component-role values the components consume | `tokens/base/` |
| **Headless components** — CSS that reads only semantic/base vars | `components/` |
| **Built CSS** — generated entry + layers | `build/` |
| **Authored spec** — the human brand docs this system encodes | `docs/` |
| **Live demo** — the Offers / Rewards screen | `demo/index.html` |

## Three-tier token structure

```
core                →  semantic                  →  base
──────────────────     ────────────────────────     ─────────────────────────
#262626                 --foreground / brand.ink     tag.bg, card.border
1px / solid             border.card                  card.border, tab.bar-border
2px                     radius.pill                  tag.radius
```

**Core** holds raw values. **Semantic** maps intent — and crucially emits the
**shadcn variable contract** (`--foreground`, `--card`, `--destructive`,
`--border`, `--input-background`, `--chart-*`, `--sidebar-*`, …) unprefixed so
Tailwind utilities like `bg-background` / `text-foreground` / `border-border`
compile against it. EPL-specific intent roles (`--epl-brand-ink`,
`--epl-border-card`, `--epl-radius-pill`, …) are prefixed. **Base** maps
component roles (`--epl-tag-bg`, `--epl-card-border`) to semantic — these are
what components consume.

## Quick start

```bash
npm run build          # -> build/css/{core,semantic,base,type}.css + build/style.css + build/json/tokens.json
open demo/index.html   # renders the Offers/Rewards screen from the built CSS
```

The build is a zero-dependency Node script (`scripts/build.mjs`) so it runs
offline. Token files are authored in DTCG / Style-Dictionary format (`$value` +
`{alias}`), so you can drop in `style-dictionary` later without editing sources.

## Using the tokens

```css
/* Single import — the whole system */
@import '@make-kits/epl-ui-internal-brand-refresh-3-31-25/style.css';
```

Then compose from headless component classes + the type utility classes
(`.mobile-h5`, `.other-tags-small`, `.other-button-text`, …):

```html
<span class="epl-tag"><span class="epl-tag__label other-tags-small">Free Item</span></span>

<article class="epl-card">…</article>
```

### In a Tailwind / shadcn app

Because the semantic layer emits the shadcn contract, wire it up as in
[`docs/setup.md`](docs/setup.md): import `style.css` at the top of
`src/styles/index.css`, remove the template `theme.css`, and map the variables
in `@theme inline` (see `docs/setup.md` for the full block). Then
`bg-background`, `text-foreground`, `border-border`, `text-destructive` etc.
all resolve to EPL values.

## Components

| Component | Class | Status |
|-----------|-------|--------|
| Tag / Badge | `.epl-tag` | ✅ |
| Deal / Reward Card | `.epl-card` | ✅ |
| Dashed Selection Circle | `.epl-select` | ✅ |
| Tab Bar | `.epl-tabs` / `.epl-tab` | ✅ |
| Section Divider Label | `.epl-divider` | ✅ |
| Points Banner | `.epl-banner` | ✅ |
| App Header | `.epl-header` | ✅ |
| Bottom Navigation | `.epl-bottomnav` | ✅ |
| Primary Button | `.epl-button` | ✅ |

## Brand principles (encoded in tokens)

- **Sharp corners.** Cards, buttons, and panels are `radius.card` = `0`. Only
  pills (2px) and circular targets (50%) round.
- **Near-black brand moment.** Tags, the points banner, and card borders use
  `--epl-brand-ink` (`#262626`) directly — the one deliberate brand color.
- **Borders, not shadows.** Cards are shadow-free; a 1px `#262626` border
  provides definition. Shadow is reserved for tags and the preview frame.
- **4px spacing base.** All spacing is a multiple of 4; odd-pixel values are
  disallowed unless a Figma frame specifies them.
- **Warm image placeholders.** Missing product images use the
  `--epl-placeholder-gradient` + `--epl-placeholder-hatch` treatment, not flat gray.

## Governance

- **Code is canonical.** Figma reads from these tokens, not the reverse.
- **Base changes need PR + review.** Never edit `build/` by hand — it is generated.
- **This brand lives in its own repo.** Never edit the base system to change EPL.

## Note on `#262626` vs `#030213`

The authored spec uses `#262626` (brand ink) for tags, banners, card borders
**and** the primary button, while listing `--primary` = `#030213` as the CTA
token. This system keeps both: `--primary` = `#030213` (available as the shadcn
CTA token) and `--epl-button-primary-bg` = `#262626` (what the button pattern in
`docs/components.md` actually renders). Reconcile with design if a single value
is intended.
