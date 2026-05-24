# Design System — Tea & Coffee Landing
## Reference: alfabank.ru

---

## Brand Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `brand-red` | `#EF3124` | Primary CTA, accent, active states |
| `brand-dark` | `#0B1F35` | Hero backgrounds, dark sections |
| `brand-navy` | `#0F1937` | Navigation, footer background |
| `white` | `#FFFFFF` | Cards, light sections, text on dark |
| `platinum` | `#D1D5D8` | Dividers, borders, platinum highlights |
| `bg-light` | `#F3F4F5` | Page background, alternating sections |

### Text Colors
| Token | Value | Usage |
|-------|-------|-------|
| `text-primary` | `#233549` | Main body text (90% of dark navy) |
| `text-secondary` | `#6D7986` | Subtext, captions (60% alpha) |
| `text-tertiary` | `#B5BBC2` | Placeholders, disabled (30% alpha) |

### Semantic Colors
| Token | Hex | Usage |
|-------|-----|-------|
| `color-success` | `#5FA50D` | Positive states, confirmations |
| `color-error` | `#F03226` | Errors, warnings |
| `color-overlay` | `rgba(15, 25, 55, 0.7)` | Modal overlays |

---

## Typography

**Heading font:** `Styrene A`, `Styrene B` → fallback: `Inter`, `system-ui`, sans-serif  
**Body font:** `system-ui`, `-apple-system`, `Segoe UI`, `Roboto`, `Helvetica Neue`, sans-serif

### Type Scale
| Role | Size | Weight | Line-height |
|------|------|--------|-------------|
| `display` | 64px / 4rem | 700 | 1.1 |
| `h1` | 48px / 3rem | 700 | 1.15 |
| `h2` | 36px / 2.25rem | 700 | 1.2 |
| `h3` | 28px / 1.75rem | 600 | 1.25 |
| `h4` | 24px / 1.5rem | 600 | 1.3 |
| `body-lg` | 18px / 1.125rem | 400 | 1.6 |
| `body` | 16px / 1rem | 400 | 1.6 |
| `body-sm` | 14px / 0.875rem | 400 | 1.5 |
| `caption` | 12px / 0.75rem | 400 | 1.4 |

---

## Spacing Scale

Base unit: `4px`

| Token | Value | Tailwind |
|-------|-------|---------|
| `space-1` | 4px | `p-1` |
| `space-2` | 8px | `p-2` |
| `space-3` | 12px | `p-3` |
| `space-4` | 16px | `p-4` |
| `space-6` | 24px | `p-6` |
| `space-8` | 32px | `p-8` |
| `space-10` | 40px | `p-10` |
| `space-12` | 48px | `p-12` |
| `space-18` | 72px | `p-18` |
| `space-26` | 104px | `p-26` |
| `space-32` | 128px | `p-32` |

---

## Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| `radius-sm` | 4px | Tags, chips |
| `radius-md` | 8px | Buttons, inputs |
| `radius-lg` | 12px | Cards |
| `radius-xl` | 16px | Large cards, promo blocks |
| `radius-2xl` | 24px | Hero sections, rounded containers |
| `radius-full` | 9999px | Pills, badges |

---

## Shadows

```css
--shadow-card: 0 2px 12px rgba(11, 31, 53, 0.08);
--shadow-card-hover: 0 8px 32px rgba(11, 31, 53, 0.16);
--shadow-modal: 0 16px 64px rgba(11, 31, 53, 0.24);
```

---

## Component Patterns

### Buttons
- **Primary:** bg `#EF3124`, white text, radius-md, `px-6 py-3`, font-weight 600
- **Secondary:** bg transparent, border `#EF3124`, red text, same sizing
- **Ghost:** bg transparent, dark text, underline on hover
- **Pill:** radius-full, compact padding

### Cards
- bg `#FFFFFF`, radius-xl, shadow-card
- Hover: shadow-card-hover, subtle translateY(-2px) transition
- Padding: 24–32px

### Navigation
- Dark navy `#0B1F35` or white background
- Height: 64px
- Logo left, links center/right, CTA button

### Hero Section
- Dark background (`#0B1F35` gradient)
- White headline (display/h1 size)
- Red accent CTA button
- Subtle grain/overlay texture optional

### Section Layout
- Max-width: 1280px, centered
- Section padding: 80–120px vertical
- Alternating: dark → light → dark

---

## CSS Custom Properties

```css
:root {
  /* Colors */
  --color-brand: #EF3124;
  --color-dark: #0B1F35;
  --color-navy: #0F1937;
  --color-white: #FFFFFF;
  --color-platinum: #D1D5D8;
  --color-bg: #F3F4F5;

  /* Text */
  --color-text: #233549;
  --color-text-secondary: #6D7986;
  --color-text-tertiary: #B5BBC2;

  /* Semantic */
  --color-success: #5FA50D;
  --color-error: #F03226;

  /* Typography */
  --font-heading: 'Inter', system-ui, sans-serif;
  --font-body: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;

  /* Radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-2xl: 24px;

  /* Shadows */
  --shadow-card: 0 2px 12px rgba(11, 31, 53, 0.08);
  --shadow-card-hover: 0 8px 32px rgba(11, 31, 53, 0.16);
  --shadow-modal: 0 16px 64px rgba(11, 31, 53, 0.24);
}
```

---

## Visual Principles (от alfabank.ru)

1. **Контраст и ясность** — тёмный фон + белый текст в ключевых блоках
2. **Красный как action-сигнал** — только для CTA и важных акцентов, не для декора
3. **Крупная типографика** — заголовки занимают пространство, не прячутся
4. **Чистые карточки** — минимум декора, данные на первом плане
5. **Переходы секций** — резкий контраст между dark/light секциями
6. **Плавные hover-эффекты** — transition 0.2s ease, без резких скачков
