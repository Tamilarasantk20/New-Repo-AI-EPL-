# Layout, Spacing & Visual Style

## Spacing system

Base unit: **4px**. All spacing is a multiple of 4.

| px | Tailwind class | Use |
|----|---------------|-----|
| 2 | `p-[2px]` / `gap-[2px]` | Tag vertical padding |
| 4 | `p-[4px]` / `gap-[4px]` | Tag horizontal padding, icon-to-text gap |
| 6 | `gap-[6px]` | Intra-card content stacking (tag → title → expiry) |
| 8 | `gap-[8px]` / `p-[8px]` | Small component internal padding |
| 10 | `gap-[10px]` / `p-[10px]` | **Card internal padding; gap between stacked cards** |
| 12 | `gap-[12px]` | Section content gap, banner padding |
| 14 | `px-[14px]` | Banner horizontal padding |
| 16 | `px-[16px]` | **Page horizontal margin** |
| 24 | `gap-[24px]` / `py-[24px]` | Inter-section spacing, page vertical padding |
| 32 | `py-[32px]` | Page top/bottom padding |

**Never use odd-pixel values** (5, 7, 9, 15, etc.) unless directly specified in a Figma frame.

---

## Border radius

| Element | Value | Class |
|---------|-------|-------|
| Tag badges / pills | 2px | `rounded-[2px]` |
| Cards and panels | 0px | `rounded-none` |
| Image thumbnails | 2px | `rounded-[2px]` |
| Bottom nav, modal sheet | 0–4px | `rounded-none` or `rounded-[4px]` |
| Circular targets (dashed circle, avatars) | 50% | `rounded-full` |

Cards are **sharp-cornered** — this is a brand principle, not a default. Do not add rounding to cards.

---

## Borders

| Use | Value |
|-----|-------|
| Card border | `1px solid #262626` |
| Active tab underline | `3px solid #262626` |
| Subtle container | `1px solid rgba(38,38,38,0.12)` |
| Section divider | `1px solid rgba(38,38,38,0.20)` |
| Dashed selection circle | `2px dashed #262626`, `rounded-full`, 20×20px |

---

## Elevation / Shadow

| Level | CSS value | Use |
|-------|-----------|-----|
| Tag shadow | `0 2px 1.5px rgba(0,0,0,0.10)` | Badge/pill |
| App frame shadow | `0 8px 40px rgba(0,0,0,0.18)` | Preview shells |
| None | — | All cards are shadow-free; borders provide definition |

---

## Layout patterns

### Mobile canvas (375px)

```
root: min-h-screen bg-[#cdcdcd] flex justify-center py-[32px] px-[16px]
  └─ container: w-full max-w-[375px] flex flex-col gap-[24px]
       ├─ Section A: flex flex-col gap-[10px]
       │    ├─ DealCard
       │    ├─ DealCard
       │    └─ ...
       └─ Section B: flex flex-col gap-[10px]
            └─ ...
```

### Card internal layout

```
card: flex items-stretch gap-[10px] p-[10px] bg-white border border-[#262626]
  ├─ ProductImage: w-16 h-16 shrink-0 rounded-[2px]
  ├─ ContentColumn: flex-1 min-w-0 flex flex-col gap-[5px]
  │    ├─ Tag (badge)
  │    ├─ Title (.mobile-h5)
  │    └─ Expiry (.mobile-p1-regular) or spacer
  └─ RightRail: flex flex-col items-end justify-between shrink-0
       ├─ DashedCircle (top)
       └─ "View details" link (bottom, .other-navigation-small)
```

### Page chrome (mobile app shell)

- **Status bar:** 12px top padding, `other-tags-small` for time, icon row on right
- **App header:** `px-[16px] py-[14px]` with centered `.mobile-h5` title and info icon
- **Tab bar:** `flex border-b border-[#262626]` with `other-button-text-small uppercase`
- **Bottom nav:** 3 items, `other-tags-small uppercase`, 4px dot indicator on active tab
- **Home indicator:** centered 120×4px `rounded-full bg-[#262626] opacity-20`

---

## Responsive behavior

| Breakpoint | Behavior |
|-----------|----------|
| 0–375px | Full-width cards, single column, `px-[16px]` |
| 376px–767px | Center 375px column in canvas |
| 768px+ | Optional two-column card grid with `gap-[16px]` |

Always design mobile-first. The 375px column is the primary design surface.

---

## Image placeholder treatment

When product images are not available, use a **subtle warm gradient** rather than flat gray:

```tsx
background: `linear-gradient(135deg, #d4c8b8 0%, #c0b4a4 100%)`
```

Vary the hue slightly per card to differentiate items. Always pair with a subtle diagonal hatch overlay at `opacity-20` for texture:

```css
background-image: repeating-linear-gradient(
  45deg,
  rgba(0,0,0,0.10) 0px,
  rgba(0,0,0,0.10) 1px,
  transparent 1px,
  transparent 8px
);
```
