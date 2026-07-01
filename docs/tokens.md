# Color Tokens & CSS Custom Properties

## Source of truth

All color tokens come from the kit's compiled stylesheet, imported as:

```css
@import '@make-kits/epl-ui-internal-brand-refresh-3-31-25/style.css';
```

**Never** hard-code a color that can be expressed with one of the tokens below.

---

## Core palette

| Token | Value | Tailwind class | Use |
|-------|-------|----------------|-----|
| `--foreground` | `#262626` | `text-foreground` | Primary text, borders, icon fill |
| `--background` | `#ffffff` | `bg-background` | Card / panel / page background |
| `--primary` | `#030213` | `bg-primary` | CTA button fill (near-black) |
| `--primary-foreground` | `#ffffff` | `text-primary-foreground` | Text on primary buttons |
| `--muted` | `#ececf0` | `bg-muted` | Disabled / inactive surfaces |
| `--muted-foreground` | `#717182` | `text-muted-foreground` | Placeholder, secondary labels |
| `--border` | `rgba(0,0,0,0.10)` | `border-border` | Subtle dividers |
| `--card` | `#ffffff` | `bg-card` | Card backgrounds |
| `--card-foreground` | `#262626` | `text-card-foreground` | Text inside cards |

---

## Extended semantic tokens

| Token | Usage |
|-------|-------|
| `--secondary` | Hover / pressed state for secondary surfaces |
| `--secondary-foreground` | Text on secondary surfaces |
| `--accent` | `#e9ebef` — hover backgrounds, highlight rows |
| `--accent-foreground` | Text on accent backgrounds |
| `--destructive` | `#d4183d` — error states, destructive actions |
| `--destructive-foreground` | `#ffffff` |
| `--input-background` | `#f3f3f5` — text field fill |
| `--ring` | Focus ring color |

---

## Color usage rules

### 1. Foreground / text

| Context | Token / value |
|---------|--------------|
| Primary text on white | `var(--foreground)` → `#262626` |
| Secondary / muted text | `var(--muted-foreground)` → `#717182` |
| Text on dark (`#262626`) surface | `#ffffff` directly |
| Expiry dates, metadata | `var(--foreground)` at `opacity-70` |

### 2. Backgrounds

| Surface | Token |
|---------|-------|
| Page canvas | `#cdcdcd` (not tokenized — page-level only) |
| Card | `var(--background)` / `var(--card)` |
| Tag / badge | `#262626` directly (brand moment, always near-black) |
| Points banner | `#262626` directly |
| Image placeholder | `linear-gradient(135deg, #d4c8b8, #c0b4a4)` |

### 3. Borders

| Use | Value |
|-----|-------|
| Card border | `1px solid #262626` |
| Subtle container | `1px solid rgba(38,38,38,0.12)` |
| Divider | `var(--border)` → `rgba(0,0,0,0.10)` |

### 4. Opacity modifiers

Prefer `opacity-*` Tailwind classes over introducing new color values:

| Purpose | Modifier |
|---------|----------|
| Inactive tab text | `opacity-40` |
| Section divider line | `opacity-20` |
| Divider label text | `opacity-50` |
| Status bar icons | `opacity-50` |
| Expiry / metadata text | `opacity-70` |

---

## What NOT to do

```tsx
// ❌ Raw hex — bypasses token system
<p style={{ color: "#262626" }}>Title</p>

// ✅ CSS custom property via Tailwind
<p className="text-foreground">Title</p>

// ❌ Introduces a color not in the palette
<div className="bg-blue-500">Tag</div>

// ✅ Kit brand color for all tags
<div style={{ backgroundColor: "#262626" }}>Tag</div>

// ❌ Colored shadow
<div style={{ boxShadow: "0 4px 12px rgba(100, 50, 200, 0.3)" }}>Card</div>

// ✅ Near-black shadow only
<div style={{ boxShadow: "0 2px 1.5px rgba(0,0,0,0.10)" }}>Tag</div>
```

---

## Two-CSS-variable-system trap

The project has **two** token sources. Keep them separate:

| Source | File | Token examples | Use for |
|--------|------|----------------|---------|
| Kit tokens | `@make-kits/.../style.css` | `--foreground`, `--card`, `--border` | All visual UI elements |
| Template tokens | `src/styles/theme.css` | `--sidebar-*`, `--chart-*`, `--ring` | Tailwind compilation only |

**Inside any UI component, use kit tokens.** Template tokens exist only to keep `bg-background` and `border-border` Tailwind classes compiling. Do not reference `--sidebar-foreground` or `--chart-1` inside component styles.
