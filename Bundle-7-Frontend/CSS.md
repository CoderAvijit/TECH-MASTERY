# CSS

---

## 1. CSS Fundamentals

### 📖 Definition
CSS (Cascading Style Sheets) is a stylesheet language that controls the visual presentation of HTML — layout, colors, typography, animations, and responsive design across different screen sizes.

### 💡 Why it exists
HTML defines structure; CSS defines appearance. Separating concerns lets the same HTML be styled differently (print vs screen, desktop vs mobile), and allows designers to change the entire site's appearance by modifying CSS without touching HTML.

### 🌍 Real-world analogy
HTML is the blueprint of a building (where the walls and rooms are). CSS is the interior design specification — paint colors, flooring, furniture arrangement, lighting. The same floor plan (HTML) can have completely different interiors (CSS).

### 🔍 Deep explanation
**The Cascade:** When multiple CSS rules target the same element, they're resolved by:
1. Origin (browser defaults < author stylesheets < inline styles)
2. Specificity (ID > class > element)
3. Order (last rule wins for equal specificity)

**Specificity calculation:**
```
inline style: 1,0,0,0
ID (#id):     0,1,0,0
Class (.cls), attribute, pseudo-class:  0,0,1,0
Element (div), pseudo-element (::before): 0,0,0,1
```

**Box Model:**
```
┌──────────────────────────────┐
│           margin             │
│  ┌────────────────────────┐  │
│  │         border         │  │
│  │  ┌──────────────────┐  │  │
│  │  │     padding      │  │  │
│  │  │  ┌────────────┐  │  │  │
│  │  │  │  content   │  │  │  │
│  │  │  └────────────┘  │  │  │
│  │  └──────────────────┘  │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
```

`box-sizing: border-box` — width/height includes padding and border (intuitive). Default is `content-box` (width = content only, adding padding makes element larger).

**CSS Custom Properties (Variables):**
```css
:root {
  --color-primary: #3b82f6;
  --spacing-md: 1rem;
}
.button { background: var(--color-primary); padding: var(--spacing-md); }
```

### ❌ Bad code
```css
/* !important everywhere — specificity wars */
.card { background: red !important; }
.card.active { background: blue !important; }

/* Magic numbers with no explanation */
.modal { margin-top: 73px; }  /* what's 73? */

/* Deep specificity */
#app .sidebar .nav ul li a.active { color: blue; }
/* Hard to override; breaks if HTML structure changes */

/* No CSS variables — hard to maintain */
.button { background: #3b82f6; }
.header { background: #3b82f6; }  /* same color hardcoded everywhere */
```

### ✅ Good code
```css
:root {
  --color-primary: #3b82f6;
  --color-primary-dark: #2563eb;
  --spacing-unit: 0.25rem;  /* 4px */
  --spacing-md: calc(var(--spacing-unit) * 4);  /* 16px */
  --header-height: 4rem;
  --border-radius-md: 0.5rem;
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
}

/* Low specificity, high reusability */
.button { background: var(--color-primary); }
.button:hover { background: var(--color-primary-dark); }

/* Named value — not magic */
.main-content { margin-top: var(--header-height); }
```

### 💻 Complete working code

**CSS design system — tokens + components**
```css
/* ════════════════════════════════════
   Design Tokens
════════════════════════════════════ */
:root {
  /* Colors */
  --color-blue-500: #3b82f6;
  --color-blue-600: #2563eb;
  --color-green-500: #22c55e;
  --color-red-500: #ef4444;
  --color-yellow-500: #eab308;
  --color-gray-50:  #f9fafb;
  --color-gray-100: #f3f4f6;
  --color-gray-200: #e5e7eb;
  --color-gray-700: #374151;
  --color-gray-900: #111827;

  /* Semantic colors */
  --color-bg-primary: var(--color-gray-50);
  --color-text-primary: var(--color-gray-900);
  --color-text-secondary: var(--color-gray-700);
  --color-border: var(--color-gray-200);
  --color-accent: var(--color-blue-500);

  /* Typography */
  --font-sans: Inter, system-ui, -apple-system, sans-serif;
  --font-mono: 'JetBrains Mono', 'Fira Code', monospace;
  --text-xs:   0.75rem;   /* 12px */
  --text-sm:   0.875rem;  /* 14px */
  --text-base: 1rem;      /* 16px */
  --text-lg:   1.125rem;  /* 18px */
  --text-xl:   1.25rem;   /* 20px */
  --text-2xl:  1.5rem;    /* 24px */
  --text-3xl:  1.875rem;  /* 30px */
  --line-height-normal: 1.5;
  --line-height-tight: 1.25;

  /* Spacing */
  --space-1: 0.25rem;  /* 4px */
  --space-2: 0.5rem;   /* 8px */
  --space-3: 0.75rem;  /* 12px */
  --space-4: 1rem;     /* 16px */
  --space-6: 1.5rem;   /* 24px */
  --space-8: 2rem;     /* 32px */
  --space-12: 3rem;    /* 48px */
  --space-16: 4rem;    /* 64px */

  /* Borders */
  --radius-sm: 0.25rem;
  --radius-md: 0.5rem;
  --radius-lg: 0.75rem;
  --radius-full: 9999px;
  --border-width: 1px;

  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-base: 200ms ease;
}

/* Dark mode */
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg-primary: #0f172a;
    --color-text-primary: #f1f5f9;
    --color-border: #334155;
  }
}

/* ════════════════════════════════════
   Reset + Base
════════════════════════════════════ */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  font-size: 16px;
  -webkit-text-size-adjust: 100%;
  scroll-behavior: smooth;
}

body {
  font-family: var(--font-sans);
  font-size: var(--text-base);
  line-height: var(--line-height-normal);
  color: var(--color-text-primary);
  background: var(--color-bg-primary);
}

/* Focus styles — never remove, only customize */
:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

/* Screen reader only utility */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

/* ════════════════════════════════════
   Components
════════════════════════════════════ */

/* Button */
.btn {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  padding: var(--space-2) var(--space-4);
  border: var(--border-width) solid transparent;
  border-radius: var(--radius-md);
  font-size: var(--text-sm);
  font-weight: 500;
  line-height: 1.25;
  cursor: pointer;
  text-decoration: none;
  transition: background var(--transition-fast), box-shadow var(--transition-fast);
  user-select: none;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;
}

.btn-primary {
  background: var(--color-accent);
  color: white;
}
.btn-primary:hover { background: var(--color-blue-600); }

.btn-secondary {
  background: transparent;
  color: var(--color-text-primary);
  border-color: var(--color-border);
}
.btn-secondary:hover { background: var(--color-gray-100); }

.btn-danger {
  background: var(--color-red-500);
  color: white;
}

.btn-sm { padding: var(--space-1) var(--space-3); font-size: var(--text-xs); }
.btn-lg { padding: var(--space-3) var(--space-6); font-size: var(--text-lg); }

/* Card */
.card {
  background: white;
  border: var(--border-width) solid var(--color-border);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  box-shadow: var(--shadow-sm);
}

/* Badge */
.badge {
  display: inline-flex;
  align-items: center;
  padding: 0.125rem var(--space-2);
  border-radius: var(--radius-full);
  font-size: var(--text-xs);
  font-weight: 500;
}

.badge-pending  { background: #fef3c7; color: #92400e; }
.badge-active   { background: #dcfce7; color: #166534; }
.badge-error    { background: #fee2e2; color: #991b1b; }
```

**CSS Layout — Grid + Flexbox**
```css
/* ════════════════════════════════════
   Layout: CSS Grid
════════════════════════════════════ */

/* App shell */
.app-layout {
  display: grid;
  grid-template-areas:
    "header header"
    "sidebar main";
  grid-template-columns: 280px 1fr;
  grid-template-rows: 4rem 1fr;
  min-height: 100vh;
}

.app-header { grid-area: header; }
.app-sidebar { grid-area: sidebar; }
.app-main { grid-area: main; overflow-y: auto; padding: var(--space-6); }

/* Responsive: collapse sidebar on mobile */
@media (max-width: 768px) {
  .app-layout {
    grid-template-areas:
      "header"
      "main";
    grid-template-columns: 1fr;
  }
  .app-sidebar { display: none; }
  .app-sidebar.open { display: block; position: fixed; inset: 0; z-index: 50; }
}

/* Card grid */
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(300px, 100%), 1fr));
  gap: var(--space-6);
}

/* ════════════════════════════════════
   Layout: Flexbox
════════════════════════════════════ */

/* Navigation */
.nav {
  display: flex;
  align-items: center;
  gap: var(--space-4);
  padding: 0 var(--space-6);
  height: 100%;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: var(--space-2);
  margin-left: auto;  /* push to right */
}

/* Form row */
.form-row {
  display: flex;
  gap: var(--space-4);
  flex-wrap: wrap;
}

.form-row > * {
  flex: 1;
  min-width: min(200px, 100%);  /* responsive: wrap before 200px */
}
```

**CSS Animations**
```css
/* Spinner */
@keyframes spin {
  to { transform: rotate(360deg); }
}

.spinner {
  width: 1.25rem;
  height: 1.25rem;
  border: 2px solid transparent;
  border-top-color: currentColor;
  border-radius: 50%;
  animation: spin 600ms linear infinite;
}

/* Fade in */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-8px); }
  to   { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fadeIn var(--transition-base) ease-out;
}

/* Skeleton loading */
@keyframes skeleton-pulse {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0.4; }
}

.skeleton {
  background: var(--color-gray-200);
  border-radius: var(--radius-md);
  animation: skeleton-pulse 1.5s ease-in-out infinite;
}

/* Respect user's motion preference */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

**Responsive Design**
```css
/* Mobile-first breakpoints */
/* Base styles: mobile */

/* Tablet */
@media (min-width: 640px) {
  .container { max-width: 640px; }
}

/* Desktop */
@media (min-width: 1024px) {
  .container {
    max-width: 1280px;
    margin-inline: auto;
    padding-inline: var(--space-8);
  }
}

/* Fluid typography */
h1 {
  font-size: clamp(1.5rem, 4vw, 2.5rem);
  /* min: 24px, preferred: 4% of viewport width, max: 40px */
}

/* Container queries (modern CSS) */
.product-card {
  container-type: inline-size;
}

@container (min-width: 400px) {
  .product-card .card-body {
    display: flex;
    gap: var(--space-4);
  }
}
```

### ⚠️ Common mistakes
- **Removing focus styles** — `outline: none` breaks keyboard navigation; use `outline: none` only with `focus-visible` alternative
- **Fixed heights on text containers** — truncates text on zoom/larger font sizes; use `min-height`
- **Pixel-based media queries** — user may zoom browser; use `em`-based MQs: `@media (min-width: 40em)` not `640px`
- **No `:focus-visible`** — `:focus` shows outline on mouse click too (annoying); `:focus-visible` only shows for keyboard navigation

### 🎯 Best practices
- Use CSS custom properties for all design tokens — one place to change theme
- Mobile-first design: base styles for mobile, enhance for larger screens
- Use `clamp()` for fluid typography and spacing
- Prefer CSS Grid for 2D layouts, Flexbox for 1D (row or column)
- Use `logical properties` (`margin-inline`, `padding-block`) for RTL support

### ❓ Interview Q&A
**Q: Explain the difference between `display: none`, `visibility: hidden`, and `opacity: 0`.**
A: `display: none` — element is removed from flow; takes no space; not accessible to screen readers; triggers reflow when changed. `visibility: hidden` — element is invisible but still takes space in the layout; not accessible to screen readers. `opacity: 0` — element is invisible, takes space, still interactive (can receive clicks), still accessible to screen readers. Use `display: none` for conditionally hidden content, `opacity: 0` for CSS transitions (can animate, unlike `display`), `visibility: hidden` when you need to hide but preserve layout.

**Q: What is the difference between `em` and `rem`?**
A: `em` is relative to the font-size of the element's parent — nested elements compound: if parent is 1.2em and child is 1.2em, the child is actually 1.44× the root size. `rem` is always relative to the root element (`html`) font-size — consistent regardless of nesting. Use `rem` for component sizing (predictable), `em` for typography relationships within a component (scales relative to the component's font size), and viewport units (`vw`, `vh`, `vmin`) for full-viewport elements.
