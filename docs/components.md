# Component Patterns

The kit ships **CSS type classes only** — no pre-built React components. Every component below is a pattern to build from HTML primitives + kit classes + the color palette.

---

## Tag / Badge

Used for: offer type labels (FREE ITEM, BOGO, DISCOUNT, OFFER), reward labels (REWARD [N] PTS).

```tsx
<span
  className="inline-flex items-center gap-[3px] px-[4px] py-[2px] rounded-[2px]"
  style={{ backgroundColor: "#262626", boxShadow: "0px 2px 1.5px rgba(0,0,0,0.10)" }}
>
  {/* Optional 12px icon (FlameIcon, ClockIcon, etc.) */}
  <span className="other-tags-small text-white uppercase tracking-[0.03em]">
    LABEL
  </span>
</span>
```

**Rules:**
- Background is always `#262626`. Never use colored tag backgrounds.
- Text is always `.other-tags-small` + `uppercase`.
- Include the kit's SVG icon (flame for Reward, clock for Offer) before the text. Reference paths from `svg-*.ts` files.
- Drop shadow `0px 2px 1.5px rgba(0,0,0,0.10)` is required on all tags.

---

## Deal / Reward Card

The primary list item. Used in both Offers and Rewards tabs.

```tsx
<div
  className="w-full bg-white flex items-stretch gap-[10px] p-[10px]"
  style={{ border: "1px solid #262626" }}
>
  {/* Product image — 64×64, rounded-[2px] */}
  <div className="w-16 h-16 shrink-0 rounded-[2px] bg-[#c7c7c7]" />

  {/* Content column */}
  <div className="flex-1 min-w-0 flex flex-col gap-[5px] pt-[1px]">
    <Tag variant="discount" />
    <p className="mobile-h5 text-[#262626] leading-[19px]">Card title here</p>
    {/* Expiry — only for Offers, not Rewards */}
    <p className="mobile-p1-regular text-[#262626] opacity-70">Expires 06/25</p>
  </div>

  {/* Right rail */}
  <div className="flex flex-col items-end justify-between shrink-0 pl-[4px]">
    <DashedCircle />
    <button className="other-navigation-small text-[#262626] underline bg-transparent border-none p-0 cursor-pointer">
      View details
    </button>
  </div>
</div>
```

**Card variants:**

| Type | Tag | Expiry row | Points |
|------|-----|------------|--------|
| Free Item | FREE ITEM | ✅ | — |
| BOGO | BOGO | ✅ | — |
| Discount | DISCOUNT | ✅ | — |
| Offer (generic) | OFFER + clock icon | ✅ | — |
| Reward | REWARD [N] PTS + flame icon | ❌ (spacer div) | ✅ in tag |

**Rules:**
- Always `p-[10px]` internal padding.
- Border is `1px solid #262626` — full perimeter, no rounding.
- Right-rail width: `shrink-0`, no explicit width — let content dictate.
- When no expiry, add `<div className="h-[12px]" />` to maintain consistent right-rail height.

---

## Dashed Selection Circle

The "add to wallet" affordance — a 20×20px dashed circle top-right of each card.

**Unchecked:**
```tsx
<div
  className="w-5 h-5 rounded-full shrink-0 transition-colors"
  style={{ border: "2px dashed #262626" }}
/>
```

**Checked:**
```tsx
<div
  className="w-5 h-5 rounded-full shrink-0 flex items-center justify-center"
  style={{ border: "2px dashed #262626", backgroundColor: "#262626" }}
>
  <svg width="10" height="8" viewBox="0 0 10 8" fill="none">
    <path d="M1 4L3.5 6.5L9 1" stroke="white" strokeWidth="1.5"
          strokeLinecap="round" strokeLinejoin="round" />
  </svg>
</div>
```

---

## Tab Bar

Used to switch between Offers and Rewards views.

```tsx
<div className="flex border-b border-[#262626]">
  {["Offers", "Rewards"].map((tab) => {
    const isActive = activeTab === tab.toLowerCase();
    return (
      <button key={tab} className="flex-1 py-[11px] relative">
        <span className={`other-button-text-small uppercase tracking-[0.05em]
          ${isActive ? "text-[#262626]" : "text-[#262626] opacity-40"}`}>
          {tab}
        </span>
        {isActive && (
          <span className="absolute bottom-0 left-0 right-0 h-[3px] bg-[#262626]" />
        )}
      </button>
    );
  })}
</div>
```

**Rules:**
- Active tab: full opacity + 3px bottom underline in `#262626`.
- Inactive tab: `opacity-40`, no underline.
- Type class: `.other-button-text-small` + `uppercase`.
- The bar itself has `border-b border-[#262626]` (not `border-border`).

---

## Section Divider Label

Used to visually separate sub-groups within a tab (e.g. "Redeemable" within Rewards).

```tsx
<div className="flex items-center gap-[10px]">
  <div className="flex-1 h-px bg-[#262626] opacity-20" />
  <span className="other-tags text-[#262626] opacity-50 uppercase tracking-[0.08em]">
    Section Name
  </span>
  <div className="flex-1 h-px bg-[#262626] opacity-20" />
</div>
```

---

## Points Banner

A full-width dark banner showing the user's available loyalty points.

```tsx
<div
  className="flex items-center justify-between px-[14px] py-[10px] rounded-[4px]"
  style={{ backgroundColor: "#262626" }}
>
  <div className="flex flex-col gap-[2px]">
    <span className="other-tags-small text-white opacity-60 uppercase tracking-[0.06em]">
      Available Points
    </span>
    <span className="mobile-h4 text-white leading-[24px]">4,250 pts</span>
  </div>
  <div className="flex flex-col items-end gap-[2px]">
    <span className="other-tags-small text-white opacity-60 uppercase tracking-[0.06em]">
      Expires
    </span>
    <span className="mobile-h6-regular text-white opacity-90">Dec 31, 2025</span>
  </div>
</div>
```

**Rules:**
- Background always `#262626`.
- All text `text-white`.
- Supporting labels use `opacity-60`.
- Value text (points number, date) uses `opacity-90` or full opacity.

---

## App Header

The top navigation bar for the mobile app shell.

```tsx
<div
  className="flex items-center justify-between px-[16px] py-[14px]"
  style={{ borderBottom: "1px solid rgba(38,38,38,0.12)" }}
>
  {/* Back button placeholder (or actual back arrow) */}
  <button className="w-6 h-6 flex items-center justify-center">
    {/* lucide-react ArrowLeft, 20px, stroke #262626 */}
  </button>

  <h1 className="mobile-h5 text-[#262626] tracking-[0.02em]">Page Title</h1>

  {/* Action icon (info, settings, etc.) */}
  <button className="w-6 h-6 flex items-center justify-center">
    {/* lucide-react Info, 20px, stroke #262626 */}
  </button>
</div>
```

**Rules:**
- Title uses `.mobile-h5` — **not** `.mobile-h4` or `.other-navigation`.
- Border is `rgba(38,38,38,0.12)` (subtle), not full `#262626`.
- Left and right slots are 24px × 24px icon buttons for alignment.

---

## Bottom Navigation Bar

Three-item fixed bottom nav: Home, Deals (active), Account.

```tsx
<div className="flex items-center border-t" style={{ borderColor: "rgba(38,38,38,0.12)" }}>
  {items.map(({ label, active }) => (
    <button key={label} className="flex-1 flex flex-col items-center gap-[3px] py-[10px]">
      {/* SVG icon, 22×22, stroke-width 1.6 */}
      <span className={`other-tags-small uppercase tracking-[0.04em]
        ${active ? "text-[#262626]" : "text-[#262626] opacity-35"}`}>
        {label}
      </span>
      {active && <span className="w-1 h-1 rounded-full bg-[#262626]" />}
    </button>
  ))}
</div>
```

**Rules:**
- Type class: `.other-tags-small` + `uppercase`.
- Active state: full opacity + 4px dot indicator below label.
- Inactive state: `opacity-35`.
- Icons are 22×22px inline SVG with `strokeWidth="1.6"`.

---

## Primary Button

```tsx
<button
  className="other-button-text bg-[#262626] text-white px-[16px] py-[10px] uppercase tracking-[0.04em] w-full"
>
  Button Label
</button>
```

- **No border-radius** — sharp corners are the brand standard.
- Use `.other-button-text` (16px Bold) for standard size, `.other-button-text-small` (14px Bold) for compact.
- Full-width (`w-full`) by default in mobile contexts.

---

## Icon usage

| Glyph | Source | Size | Use |
|-------|--------|------|-----|
| Flame | `svg-*.ts` path data | 8×11px | Reward tag icon |
| Clock | `svg-*.ts` path data | 9×9px | Offer tag icon |
| Back arrow | `lucide-react` ArrowLeft | 20px | App header back |
| Info | `lucide-react` Info | 20px | App header action |
| Signal / Battery | Inline SVG | 15–22px | Status bar only |

Always import named icons from `lucide-react`. Never use the library's default export. Verify every icon name before use — `Edit` ≠ `Edit2` ≠ `Pencil`.
