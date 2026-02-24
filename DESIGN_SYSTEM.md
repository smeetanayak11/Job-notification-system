# Job Notification App — Premium SaaS Design System

A production-ready design system for a serious B2C product. **Calm, intentional, coherent, confident.**

---

## Design Philosophy

This design system rejects flashiness, playfulness, and hackathon aesthetics.

### Core Principles

- **Calm**: No motion noise, no attention-stealing effects
- **Intentional**: Every color, space, and interaction has purpose
- **Coherent**: Consistent patterns across all pages and features
- **Confident**: Bold typography, clear hierarchy, decisive interactions

### What We DON'T Use

- ❌ Gradients
- ❌ Glassmorphism  
- ❌ Neon or bright colors
- ❌ Bounce animations or parallax
- ❌ Decorative fonts
- ❌ Shadows (except subtle focus indicators)
- ❌ Random spacing or sizing

---

## Color System

**Maximum 4 colors across entire UI.**

### Primary Palette

| Token | Value | Usage |
|-------|-------|-------|
| `--color-bg` | `#F7F6F3` | Off-white background (not pure white) |
| `--color-text` | `#111111` | Primary text |
| `--color-accent` | `#8B0000` | Deep red accent (primary CTA, focus) |
| `--color-success` | `#3D5C4A` | Muted green (success states) |
| `--color-warning` | `#7A6B2E` | Muted amber (warnings, in-progress) |

### Semantic Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `--color-border` | `#E5E3DF` | Subtle borders |
| `--color-text-muted` | `#4A4845` | Secondary text |
| `--color-error-text` | `#5C2A2A` | Error text (red) |
| `--color-empty-bg` | `#F0EFEC` | Empty state background |
| `--color-hover-bg` | `#E8E6E1` | Non-destructive hover effect |

**Rule**: Use CSS custom properties. Never hardcode colors.

---

## Typography

### Font Stack

- **Headings**: `Source Serif 4` (Georgia, Times New Roman fallback)
  - Confident, spacious, serif aesthetic
  - Used for page titles, section headers, card titles
  
- **Body**: `Source Sans 3` (system fonts fallback)
  - Clean, high-readability sans-serif
  - Used for all body text, labels, inputs

### Scale (Use ONLY these sizes)

| Token | Size | Usage |
|-------|------|-------|
| `--text-heading-xl` | 2.25rem (36px) | Page headings (h1) |
| `--text-heading-lg` | 1.75rem (28px) | Section headers (h2) |
| `--text-heading-md` | 1.375rem (22px) | Card titles, subsections (h3) |
| `--text-heading-sm` | 1.125rem (18px) | Form labels, list headers |
| `--text-body-lg` | 1.125rem (18px) | Emphasized body text |
| `--text-body` | 1rem (16px) | Default body text |
| `--text-small` | 0.875rem (14px) | Secondary text, metadata |
| `--text-caption` | 0.8125rem (13px) | Small labels, timestamps |

### Line Heights

| Token | Value | Usage |
|-------|-------|-------|
| `--line-height-tight` | 1.35 | Headings (compact) |
| `--line-height-body` | 1.6 | Paragraphs, normal text |
| `--line-height-relaxed` | 1.8 | Emphasized, highly readable text |

### Constraints

- `--max-width-text: 720px` — Maximum width for readable paragraphs
- `--max-width-content: 1200px` — Maximum content container width
- **Never** use random font sizes. Stick to the scale.

---

## Spacing System

**Strict 8px scale. No random values like 13px or 27px.**

| Token | Size | Usage |
|-------|------|-------|
| `--space-1` | 8px | Micro spacing (gaps, small padding) |
| `--space-2` | 16px | Main rhythm (padding, margins) |
| `--space-3` | 24px | Element spacing (section padding) |
| `--space-4` | 40px | Large spacing (major sections) |
| `--space-5` | 64px | Breathing room (page margins, hero) |

**Whitespace must feel intentional.**

### Spacing Patterns

```css
/* Card padding */
.card { padding: var(--space-3); }

/* Section margins */
.section { margin: var(--space-4) 0; }

/* Component gap */
.flex-group { gap: var(--space-2); }

/* Top bar horizontal padding */
.top-bar { padding: 0 var(--space-4); }
```

---

## Global Layout Structure

Every page follows this proven template:

```
┌─────────────────────────────────────────────┐
│          [TOP BAR]                          │  ← Fixed height: 56px
├─────────────────────────────────────────────┤
│         [CONTEXT HEADER]                    │  ← Min height: 120px
├──────────────────────┬──────────────────────┤
│                      │                      │
│  PRIMARY WORKSPACE   │  SECONDARY PANEL     │  ← Workspace 70%
│      (70%)          │     (30%)            │     Panel 30%
│                      │                      │
│                      │                      │
├──────────────────────┴──────────────────────┤
│           [PROOF FOOTER]                    │  ← Min height: 80px
└─────────────────────────────────────────────┘
```

### Layout Sections

#### TOP BAR
- Height: `56px`
- Padding: `0 var(--space-4)` (horizontal)
- Border-bottom: `1px solid var(--color-border)`
- Display: `flex` with `space-between` alignment
- Content: App name (left) | Progress (center) | Status (right)

#### CONTEXT HEADER
- Min-height: `120px`
- Padding: `var(--space-4) var(--space-4) var(--space-3)`
- Contains: Large serif headline + one-line subtext
- Border-bottom: `1px solid var(--color-border)`
- **Never** use hype language. Describe purpose.

#### PRIMARY WORKSPACE
- Width: `70%`
- Padding: `var(--space-4)`
- Border-right: `1px solid var(--color-border)`
- Overflow: `auto` (vertical scroll)
- Contains: Clean cards, predictable components

#### SECONDARY PANEL
- Width: `30%`
- Padding: `var(--space-4)`
- Overflow: `auto` (vertical scroll)
- Contains: Step explanation, copyable prompts, action buttons

#### PROOF FOOTER
- Min-height: `80px`
- Padding: `var(--space-2) var(--space-4)`
- Border-top: `1px solid var(--color-border)`
- Display: Checklist style (UI Built □ Logic Working □ Test Passed □ Deployed □)

---

## Components

### Buttons

**Types**: Primary, Secondary, Ghost, Success

```html
<!-- Primary: Deep red, solid, confident -->
<button class="btn btn--primary">Start Setup</button>

<!-- Secondary: Outlined, neutral -->
<button class="btn btn--secondary">Cancel</button>

<!-- Ghost: Minimal text only -->
<button class="btn btn--ghost">Learn More</button>

<!-- Success: Green positive action -->
<button class="btn btn--success">Confirm</button>

<!-- Sizes -->
<button class="btn btn--primary btn--small">Copy</button>
<button class="btn btn--primary btn--large">Get Started</button>

<!-- Disabled state -->
<button class="btn btn--primary" disabled>Processing...</button>
```

**Styling Rules**:
- Border-radius: `var(--radius)` (6px everywhere)
- Padding: `var(--space-1) var(--space-2)` (standard)
- Font-weight: `500`
- Transition: `180ms ease-in-out`
- Focus: `2px solid var(--color-accent)` outline with 2px offset
- No transform, no skew, no bounce

### Cards

Containers for grouped content.

```html
<!-- Standard card -->
<div class="card">
  <h3 class="card__title">Card Title</h3>
  <p class="card__body">Card content goes here.</p>
</div>

<!-- Card with subtitle -->
<div class="card">
  <h3 class="card__title">Title</h3>
  <p class="card__subtitle">Subtitle or metadata</p>
  <p class="card__body">Content</p>
</div>

<!-- Card with footer (actions) -->
<div class="card">
  <p class="card__body">Content</p>
  <div class="card__footer">
    <button class="btn btn--secondary btn--small">Cancel</button>
    <button class="btn btn--primary btn--small">Save</button>
  </div>
</div>
```

**Styling**:
- Padding: `var(--space-3)`
- Border: `1px solid var(--color-border)`
- Border-radius: `var(--radius)` (6px)
- Background: `var(--color-bg)`
- No shadows, no depth
- Margin-bottom: `var(--space-2)`

### Forms & Inputs

```html
<!-- Input group -->
<div class="input-group">
  <label class="input-group__label">Email Address</label>
  <input type="email" class="input" placeholder="you@company.com" />
  <p class="input-group__hint">We'll never share your email.</p>
</div>

<!-- Required label -->
<label class="input-group__label input-group__label--required">Job Title</label>

<!-- Textarea -->
<textarea class="textarea" rows="4" placeholder="Tell us more..."></textarea>

<!-- Select -->
<select class="select">
  <option>Choose an option</option>
  <option>Option A</option>
</select>

<!-- Error state -->
<div class="input-group input-group--error">
  <label class="input-group__label">Email</label>
  <input type="email" class="input" value="invalid" />
  <p class="input-error">Please enter a valid email address.</p>
</div>

<!-- Checkbox -->
<div class="checkbox-group">
  <div class="checkbox-item">
    <input type="checkbox" id="opt1" class="checkbox" />
    <label for="opt1">I agree to terms</label>
  </div>
</div>

<!-- Radio -->
<div class="radio-group">
  <div class="radio-item">
    <input type="radio" id="rad1" name="choice" class="radio" />
    <label for="rad1">Option 1</label>
  </div>
</div>
```

**Styling**:
- Padding: `var(--space-1) var(--space-2)`
- Border: `1px solid var(--color-border)`
- Focus: `border-color: var(--color-accent)` + `box-shadow: 0 0 0 1px`
- Disabled: `opacity: 0.5`

### Badges

Status indicators.

```html
<span class="badge badge--not-started">Not Started</span>
<span class="badge badge--in-progress">In Progress</span>
<span class="badge badge--shipped">Shipped</span>
<span class="badge badge--accent">New</span>
```

### Tags/Pills

Grouped content labels.

```html
<span class="tag">General</span>
<span class="tag tag--accent">Hot</span>
<span class="tag tag--success">Active</span>
```

---

## States

### Error State

**When**: Form validation fails, API error, user action blocked

```html
<div class="error-state">
  <h4 class="error-state__title">Email not found</h4>
  <p class="error-state__message">We couldn't find an account with this email.</p>
  <p class="error-state__action">
    Try <a href="#">creating a new account</a> or check your email spelling.
  </p>
</div>
```

**Rules**:
- Never blame the user ("You entered an invalid email")
- Always explain how to fix ("Please use a valid email address")
- Provide next steps clearly

### Empty State

**When**: No data, no search results, no items in list

```html
<div class="empty-state">
  <span class="empty-state__icon">📭</span>
  <h2 class="empty-state__title">No jobs yet</h2>
  <p class="empty-state__message">Create your first job alert to start receiving notifications.</p>
  <div class="empty-state__action">
    <button class="btn btn--primary">Create Alert</button>
  </div>
</div>
```

**Rules**:
- Never leave blank screens
- Always guide toward next action
- Use friendly, welcoming tone

### Success State

```html
<div class="success-state">
  <h4 class="success-state__title">Setup complete!</h4>
  <p class="success-state__message">Your job alerts are now active. You'll receive notifications as soon as matching roles appear.</p>
</div>
```

### Warning State

```html
<div class="warning-state">
  <h4 class="warning-state__title">Heads up</h4>
  <p class="warning-state__message">Your email has not been verified yet. Check your inbox to confirm.</p>
</div>
```

### Loading State

```html
<div class="loading-state">
  <div class="spinner"></div>
  <p class="loading-state__text">Setting up your profile...</p>
</div>
```

---

## Interactions

### Transitions

| Property | Duration | Easing |
|----------|----------|--------|
| All interactive | `180ms` | `ease-in-out` |

**Examples**:
```css
.btn {
  transition: background-color 180ms ease-in-out,
              border-color 180ms ease-in-out,
              color 180ms ease-in-out;
}

.input:focus {
  transition: border-color 180ms ease-in-out,
              box-shadow 180ms ease-in-out;
}
```

### Focus States

All interactive elements have clear focus indicators:
```css
:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}
```

### Hover States

- Buttons: Darker shade (primary), border change (secondary)
- Inputs: Border color darkens
- Links: Underline appears
- Cards: None (neutral, calm)
- No scale transforms, no lift effects

---

## Accessibility

### WCAG 2.1 AA Compliance

- **Color contrast**: All text meets 4.5:1 on white/off-white backgrounds
- **Focus indicators**: Clearly visible on all interactive elements
- **Focus order**: Logical reading order with no keyboard traps
- **Disabled state**: Visually distinct (opacity + color change)
- **Error handling**: Errors always linked to specific fields
- **Images**: All meaningful images have alt text

### Keyboard Navigation

- Tab through all interactive elements in order
- Enter/Space triggers buttons
- Arrow keys for selects, radio groups
- Esc closes modals (when implemented)

---

## File Structure

```
css/
  ├── tokens.css            # Design tokens (colors, typography, spacing)
  ├── base.css              # Reset, HTML elements, global styles
  ├── design-system.css     # Main hub file (imports all)
  ├── layout.css            # Global layout (top bar, workspace, footer)
  ├── components.css        # Buttons, cards, forms, badges, etc.
  └── errors-empty.css      # Error, empty, success, warning states
index.html                  # Example page

DESIGN_SYSTEM.md            # This documentation
```

### Import Order

```css
/* design-system.css */
@import "tokens.css";         /* Variables first */
@import "base.css";           /* HTML reset & typography */
@import "layout.css";         /* Page structure */
@import "components.css";     /* UI components */
@import "errors-empty.css";   /* State patterns */
```

---

## Implementation Rules

### DO ✅

- Use CSS custom properties for everything (`--color-*`, `--space-*`, etc.)
- Maintain semantic class names (`.card__title`, not `.card-title`)
- Use BEM naming for nested elements
- Apply consistent border-radius everywhere (`var(--radius)`)
- Include `:focus-visible` on all interactive elements
- Test at 320px, 768px, 1440px viewports
- Ensure 60:40 text-to-whitespace ratio

### DON'T ❌

- Hardcode colors (always use CSS tokens)
- Use random spacing values (stick to the scale)
- Add animations beyond 180ms transitions
- Use multiple radii on the same component
- Add text-shadows or effects
- Use gradients or glassmorphism
- Create new color variations
- Mix serif and sans-serif in body text

---

## Extending the System

### Adding a New Color

1. Add to `:root` in `tokens.css`
2. Document in this file
3. Use only in specific context (never as "option 5th color")

### Adding a New Component

1. Create in `components.css`
2. Document with HTML example
3. Include all states (hover, focus, disabled, error)
4. Use existing tokens only

### Adding a New Font Size

**Don't.** The scale is complete. Stack existing sizes if needed.

---

## Testing Checklist

- [ ] All buttons have `:focus-visible` states
- [ ] Color contrast meets WCAG AA (4.5:1)
- [ ] No gradients in background colors
- [ ] No shadows except subtle focus indicators
- [ ] Spacing uses only `--space-*` tokens
- [ ] Font sizes use only defined scale
- [ ] Borders use `var(--color-border)` or semantic tokens
- [ ] Transitions use 180ms ease-in-out
- [ ] Error messages never blame user
- [ ] Empty states show next action

---

## Version History

- **v1.0** — Initial design system. Complete tokens, components, layout, states.

---

**This is a premium, production-ready design system. Treat it with the same care as a B2C product launch.**
