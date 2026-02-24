# Job Notification App — Design System

A premium, production-ready design system for a serious B2C SaaS product. **Not flashy. Not playful. Intentional.**

---

## 📋 What's Included

```
├── css/
│   ├── tokens.css              # Design tokens (colors, fonts, spacing)
│   ├── base.css                # HTML reset, typography, focus states
│   ├── design-system.css       # Main import hub (imports all CSS)
│   ├── layout.css              # Global page structure and layout
│   ├── components.css          # UI components (buttons, forms, cards, etc.)
│   └── errors-empty.css        # Error, success, warning, loading, empty states
│
├── index.html                  # Layout template with top bar, workspace, footer
├── components.html             # Full component library showcase
├── DESIGN_SYSTEM.md            # Complete design system documentation
└── README.md                   # This file
```

---

## 🚀 Quick Start

### 1. Use the Design System

**Link the design system CSS in your HTML:**

```html
<head>
  <link rel="stylesheet" href="css/design-system.css" />
</head>
```

This single import includes all tokens, base styles, layout, components, and states.

### 2. Use a Template

Use [index.html](index.html) as a starting point. It includes:
- **Top Bar** with app name, progress, and status badge
- **Context Header** with page title and description
- **Main Content** (70% workspace + 30% panel)
- **Proof Footer** with checklist

### 3. Build Your Layout

Copy the HTML structure and customize:

```html
<div class="app-root">
  <header class="top-bar">
    <span class="top-bar__brand">Job Notification App</span>
    <span class="top-bar__progress">Step X / Y</span>
    <span class="badge badge--in-progress top-bar__status">In Progress</span>
  </header>

  <section class="context-header">
    <h1>Page Title</h1>
    <p class="subtext">One-line description or purpose.</p>
  </section>

  <main class="main-content">
    <div class="primary-workspace">
      <!-- Your main content: cards, forms, etc. -->
    </div>
    <aside class="secondary-panel">
      <!-- Explanation, prompts, actions -->
    </aside>
  </main>

  <footer class="proof-footer">
    <!-- Checklist -->
  </footer>
</div>
```

---

## 🎨 Design Principles

### Core Rules

1. **Calm**: No noise, motion, or unnecessary effects
2. **Intentional**: Every pixel has purpose
3. **Coherent**: Consistent patterns across all pages
4. **Confident**: Bold, clear hierarchy

### What We Don't Use

- ❌ Gradients
- ❌ Glassmorphism  
- ❌ Neon colors
- ❌ Bounce animations or parallax
- ❌ Decorative fonts
- ❌ Drop shadows
- ❌ Random spacing or sizing

---

## 🎭 Color System

**Maximum 4 colors across the entire UI.**

| Color | Hex | Usage |
|-------|-----|-------|
| Background | `#F7F6F3` | Off-white, not pure white |
| Text | `#111111` | All body and heading text |
| Accent | `#8B0000` | Deep red, CTAs and focus |
| Success | `#3D5C4A` | Muted green, confirmations |
| Warning | `#7A6B2E` | Muted amber, in-progress |

**Always use CSS variables:**
- `var(--color-bg)`
- `var(--color-text)`
- `var(--color-accent)`
- `var(--color-success)`
- `var(--color-warning)`

Never hardcode colors.

---

## 📐 Spacing System

**Strict 8px scale. Only these values:**

| Variable | Size | Usage |
|----------|------|-------|
| `--space-1` | 8px | Micro gaps, small padding |
| `--space-2` | 16px | Default padding, margins |
| `--space-3` | 24px | Section padding, larger gaps |
| `--space-4` | 40px | Major sections |
| `--space-5` | 64px | Breathing room, page margins |

**Example:**
```css
.card { padding: var(--space-3); }
.section { margin: var(--space-4) 0; }
```

Never use `13px`, `27px`, or other random values.

---

## 🔤 Typography

### Fonts

- **Headings**: Source Serif 4 (serif, confident, spacious)
- **Body**: Source Sans 3 (clean, readable san-serif)

### Scale

| Use | Size | Variable |
|-----|------|----------|
| Page title (h1) | 2.25rem | `--text-heading-xl` |
| Section header (h2) | 1.75rem | `--text-heading-lg` |
| Card title (h3) | 1.375rem | `--text-heading-md` |
| Form label | 1.125rem | `--text-heading-sm` |
| Emphasized body | 1.125rem | `--text-body-lg` |
| Default body | 1rem | `--text-body` |
| Secondary text | 0.875rem | `--text-small` |
| Small labels | 0.8125rem | `--text-caption` |

### Line Heights

- **Headings**: `1.35` (tight, compact)
- **Body**: `1.6` (normal, readable)
- **Emphasized**: `1.8` (relaxed, accessible)

---

## 🧩 Components

### Buttons

```html
<!-- Primary: deep red, solid -->
<button class="btn btn--primary">Save</button>

<!-- Secondary: outlined -->
<button class="btn btn--secondary">Cancel</button>

<!-- Ghost: text only -->
<button class="btn btn--ghost">Learn More</button>

<!-- Success: green -->
<button class="btn btn--success">Confirm</button>

<!-- Sizes -->
<button class="btn btn--primary btn--small">Small</button>
<button class="btn btn--primary btn--large">Large</button>

<!-- Disabled -->
<button class="btn btn--primary" disabled>Disabled</button>
```

### Cards

```html
<div class="card">
  <h3 class="card__title">Title</h3>
  <p class="card__body">Content goes here.</p>
</div>

<!-- With subtitle -->
<div class="card">
  <h3 class="card__title">Title</h3>
  <p class="card__subtitle">Metadata</p>
  <p class="card__body">Content</p>
</div>

<!-- With footer -->
<div class="card">
  <p class="card__body">Content</p>
  <div class="card__footer">
    <button class="btn btn--secondary btn--small">Cancel</button>
    <button class="btn btn--primary btn--small">Save</button>
  </div>
</div>
```

### Forms

```html
<!-- Input -->
<div class="input-group">
  <label class="input-group__label input-group__label--required">Email</label>
  <input type="email" class="input" placeholder="you@company.com" />
  <p class="input-group__hint">Never shared or sold.</p>
</div>

<!-- Textarea -->
<div class="input-group">
  <label class="input-group__label">Message</label>
  <textarea class="textarea" placeholder="Your message..."></textarea>
</div>

<!-- Select -->
<div class="input-group">
  <label class="input-group__label">Choose</label>
  <select class="select">
    <option>Option 1</option>
    <option>Option 2</option>
  </select>
</div>

<!-- Checkboxes -->
<div class="checkbox-group">
  <div class="checkbox-item">
    <input type="checkbox" id="check1" class="checkbox" />
    <label for="check1">Option 1</label>
  </div>
  <div class="checkbox-item">
    <input type="checkbox" id="check2" class="checkbox" />
    <label for="check2">Option 2</label>
  </div>
</div>

<!-- Radio -->
<div class="radio-group">
  <div class="radio-item">
    <input type="radio" id="rad1" name="choice" class="radio" />
    <label for="rad1">Option A</label>
  </div>
  <div class="radio-item">
    <input type="radio" id="rad2" name="choice" class="radio" />
    <label for="rad2">Option B</label>
  </div>
</div>

<!-- Error state -->
<div class="input-group input-group--error">
  <label class="input-group__label">Email</label>
  <input type="email" class="input" value="invalid" />
  <p class="input-error">Please enter a valid email address.</p>
</div>
```

### Badges & Tags

```html
<!-- Badges (status) -->
<span class="badge badge--not-started">Not Started</span>
<span class="badge badge--in-progress">In Progress</span>
<span class="badge badge--shipped">Shipped</span>
<span class="badge badge--accent">New</span>

<!-- Tags -->
<span class="tag">General</span>
<span class="tag tag--accent">Hot</span>
<span class="tag tag--success">Active</span>
```

---

## ⚠️ States

### Error

Never blame the user. Always explain how to fix.

```html
<div class="error-state">
  <h4 class="error-state__title">Email not found</h4>
  <p class="error-state__message">We couldn't find an account with this email.</p>
  <p class="error-state__action">
    Try <a href="#">creating a new account</a> or check your spelling.
  </p>
</div>
```

### Empty

Never leave blank screens. Guide the next action.

```html
<div class="empty-state">
  <span class="empty-state__icon">📭</span>
  <h2 class="empty-state__title">No jobs yet</h2>
  <p class="empty-state__message">Create your first job alert.</p>
  <div class="empty-state__action">
    <button class="btn btn--primary">Create Alert</button>
  </div>
</div>
```

### Success

```html
<div class="success-state">
  <h4 class="success-state__title">Setup complete!</h4>
  <p class="success-state__message">Your alerts are now active.</p>
</div>
```

### Warning

```html
<div class="warning-state">
  <h4 class="warning-state__title">Heads up</h4>
  <p class="warning-state__message">Verify your email to receive notifications.</p>
</div>
```

### Loading

```html
<div class="loading-state">
  <div class="spinner"></div>
  <p class="loading-state__text">Setting up your profile...</p>
</div>
```

---

## ✨ Interactions

### Transitions

All transitions are `180ms ease-in-out`. Calm, controlled, predictable.

```css
.btn {
  transition: background-color 180ms ease-in-out,
              border-color 180ms ease-in-out,
              color 180ms ease-in-out;
}
```

### Focus States

Every interactive element has a clear focus indicator:

```css
:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}
```

Keyboard navigation is a first-class feature.

### No Transforms

Never use:
- `transform: scale()`
- `transform: rotate()`
- `filter: blur()`

Keep interactions calm and intentional.

---

## 🌐 Accessibility

### Standards

- **WCAG 2.1 AA** compliant
- **4.5:1** color contrast minimum
- **Keyboard navigation** fully supported
- **Focus indicators** always visible
- **Semantic HTML** throughout

### Testing

- [ ] Tab through all interactive elements
- [ ] All buttons/inputs have focus indicator
- [ ] Color contrast meets WCAG AA
- [ ] Error messages linked to fields
- [ ] Disabled states visually distinct
- [ ] Screen reader tested (if possible)

---

## 🛠 Implementation Rules

### DO ✅

- Use CSS custom properties for everything
- Maintain BEM naming convention
- Keep consistent border-radius (`var(--radius)`)
- Include `:focus-visible` on all interactive elements
- Test error and empty states
- Ensure 60:40 text-to-whitespace ratio

### DON'T ❌

- Hardcode colors
- Use random spacing
- Add animations > 180ms
- Use shadows for depth
- Create new colors
- Mix serif/sans in body text
- Add decorative effects

---

## 📚 Full Documentation

See [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) for complete reference.

---

## 🎯 Files

| File | Purpose |
|------|---------|
| [index.html](index.html) | Layout template, starting point |
| [components.html](components.html) | Interactive component showcase |
| [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) | Complete design system reference |
| [README.md](README.md) | This file |
| `css/tokens.css` | Color, typography, spacing tokens |
| `css/base.css` | HTML reset and typography |
| `css/design-system.css` | Main CSS import hub |
| `css/layout.css` | Page structure |
| `css/components.css` | UI components |
| `css/errors-empty.css` | State patterns |

---

## 🚀 Next Steps

1. **Read** [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) for philosophy and complete reference
2. **View** [components.html](components.html) to see all components in action
3. **Start with** [index.html](index.html) to build your first page
4. **Use** CSS custom properties for all styling
5. **Test** keyboard navigation and focus states
6. **Never** deviate from the spacing scale, color system, or typography rules

---

## 💡 Philosophy

This design system is **not for building quickly**. It's for building **right**.

Every decision reflects the brand:
- **Calm** — no unnecessary motion
- **Intentional** — no "because it looks cool"
- **Coherent** — patterns are predictable  
- **Confident** — bold, clean, professional

---

**Version 1.0**  
Premium B2C SaaS Design System for Job Notification App

Built with intention. Ready for production.
