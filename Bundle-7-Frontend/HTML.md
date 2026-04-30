# HTML

---

## 1. HTML Fundamentals & Semantics

### 📖 Definition
HTML (HyperText Markup Language) is the standard markup language for creating web pages. It defines the structure and meaning of web content using a tree of elements — the DOM (Document Object Model).

### 💡 Why it exists
Browsers need a standardized format to understand and render content. HTML provides semantic meaning (this is a heading, this is navigation, this is a form) that enables browsers, screen readers, search engines, and developer tools to process web content consistently.

### 🌍 Real-world analogy
HTML is the skeleton of a building — it defines structure: where the walls go, where the doors are, which rooms are bedrooms vs bathrooms. CSS is the interior design (colors, furniture), JavaScript is the electricity and plumbing (interactive functionality).

### 🔍 Deep explanation
**Semantic HTML vs Presentational HTML:**
- Semantic: `<nav>`, `<main>`, `<article>`, `<header>`, `<footer>`, `<section>`, `<aside>` — convey meaning
- Presentational: `<div>`, `<span>` — generic containers with no semantic meaning (use as last resort)

**Why semantics matter:**
- Screen readers use headings for navigation (`<h1>-<h6>`)
- Search engines understand `<article>` content as main page content
- Browsers apply default styling and behavior to semantic elements
- Accessibility tools understand `role` implied by semantic elements

**Block vs inline elements:**
- Block: `<div>`, `<p>`, `<h1>-<h6>`, `<section>`, `<article>` — start on new line, full width
- Inline: `<span>`, `<a>`, `<strong>`, `<em>`, `<img>`, `<button>` — flow within text

**The DOM (Document Object Model):**
- Browser parses HTML → builds a tree of node objects
- JavaScript manipulates the DOM via APIs (`document.getElementById()`, etc.)
- Changes to DOM cause reflow (layout recalculation) and repaint — expensive

### ❌ Bad code
```html
<!-- Div soup — no semantic meaning, inaccessible -->
<div class="header">
  <div class="nav">
    <div class="nav-item"><a href="/">Home</a></div>
  </div>
</div>
<div class="main">
  <div class="article">
    <div class="title">My Blog Post</div>
    <div class="content">...</div>
  </div>
</div>
<div class="footer">© 2024</div>

<!-- Missing alt on images — screen readers can't describe them -->
<img src="chart.png">

<!-- Form without labels — inaccessible -->
<input type="text" placeholder="Email">
```

### ✅ Good code
```html
<!-- Semantic HTML -->
<header>
  <nav aria-label="Main navigation">
    <ul>
      <li><a href="/">Home</a></li>
      <li><a href="/about">About</a></li>
    </ul>
  </nav>
</header>
<main>
  <article>
    <h1>My Blog Post</h1>
    <p>...</p>
  </article>
</main>
<footer>
  <p>© 2024 Example Corp</p>
</footer>

<!-- Descriptive alt text -->
<img src="monthly-revenue-chart.png" alt="Bar chart showing revenue growth from $1M in Jan to $2.5M in Dec 2024">

<!-- Properly labeled form -->
<label for="email">Email address</label>
<input type="email" id="email" name="email" required autocomplete="email">
```

### 💻 Complete working code

**Complete semantic HTML page structure**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Order management system for tracking customer orders">
  <title>Order Management | Example Corp</title>
  
  <!-- Preload critical assets -->
  <link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin>
  <link rel="stylesheet" href="/styles/main.css">
  
  <!-- Open Graph for social sharing -->
  <meta property="og:title" content="Order Management">
  <meta property="og:description" content="Track and manage customer orders">
  <meta property="og:image" content="/images/og-image.png">
  
  <!-- Structured data for search engines -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "WebApplication",
    "name": "Order Management System",
    "applicationCategory": "BusinessApplication"
  }
  </script>
</head>
<body>
  <!-- Skip navigation link for keyboard users -->
  <a href="#main-content" class="skip-link">Skip to main content</a>

  <header role="banner">
    <nav aria-label="Main navigation">
      <a href="/" aria-label="Home — Example Corp">
        <img src="/logo.svg" alt="Example Corp" width="120" height="40">
      </a>
      <ul role="list">
        <li><a href="/orders" aria-current="page">Orders</a></li>
        <li><a href="/customers">Customers</a></li>
        <li><a href="/reports">Reports</a></li>
      </ul>
    </nav>
    <div class="header-actions">
      <button type="button" aria-label="Notifications (3 unread)"
              aria-haspopup="true" aria-expanded="false">
        🔔 <span aria-hidden="true">3</span>
      </button>
      <button type="button" onclick="toggleTheme()" aria-label="Toggle dark mode">
        🌙
      </button>
    </div>
  </header>

  <div class="layout">
    <aside aria-label="Filters">
      <h2>Filter Orders</h2>
      <form role="search" aria-label="Order filters">
        <fieldset>
          <legend>Status</legend>
          <label>
            <input type="checkbox" name="status" value="pending" checked>
            Pending
          </label>
          <label>
            <input type="checkbox" name="status" value="shipped">
            Shipped
          </label>
        </fieldset>
        <div class="form-group">
          <label for="date-from">Date from</label>
          <input type="date" id="date-from" name="date-from">
        </div>
        <button type="submit">Apply Filters</button>
        <button type="reset">Clear</button>
      </form>
    </aside>

    <main id="main-content" tabindex="-1">
      <h1>Orders</h1>

      <!-- Loading state -->
      <div role="status" aria-live="polite" aria-label="Loading orders">
        <!-- Screen readers announce when this changes -->
      </div>

      <!-- Data table -->
      <table aria-label="Order list">
        <caption>Showing 1-20 of 1,234 orders</caption>
        <thead>
          <tr>
            <th scope="col">
              <button aria-sort="descending">Order ID</button>
            </th>
            <th scope="col">Customer</th>
            <th scope="col">
              <button aria-sort="none">Date</button>
            </th>
            <th scope="col">Status</th>
            <th scope="col">Total</th>
            <th scope="col"><span class="sr-only">Actions</span></th>
          </tr>
        </thead>
        <tbody id="orders-tbody">
          <tr>
            <td><a href="/orders/ORD-001">ORD-001</a></td>
            <td>Alice Smith</td>
            <td><time datetime="2024-01-15">Jan 15, 2024</time></td>
            <td>
              <span class="badge badge-pending" role="status">Pending</span>
            </td>
            <td>$299.99</td>
            <td>
              <div role="group" aria-label="Actions for order ORD-001">
                <button type="button">View</button>
                <button type="button">Cancel</button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>

      <!-- Pagination -->
      <nav aria-label="Order list pagination">
        <a href="?page=1" aria-label="Previous page" aria-disabled="true">‹ Previous</a>
        <ol>
          <li><a href="?page=1" aria-current="page" aria-label="Page 1, current">1</a></li>
          <li><a href="?page=2" aria-label="Page 2">2</a></li>
          <li><a href="?page=3" aria-label="Page 3">3</a></li>
        </ol>
        <a href="?page=2" aria-label="Next page">Next ›</a>
      </nav>
    </main>
  </div>

  <!-- Modal dialog -->
  <dialog id="cancel-dialog" aria-labelledby="dialog-title" aria-modal="true">
    <h2 id="dialog-title">Cancel Order</h2>
    <p>Are you sure you want to cancel order <strong id="order-ref"></strong>?</p>
    <form method="dialog">
      <button type="submit" value="confirm" class="btn-danger">Yes, cancel order</button>
      <button type="submit" value="cancel">No, keep order</button>
    </form>
  </dialog>

  <script src="/js/main.js" defer></script>
</body>
</html>
```

**HTML Forms — comprehensive**
```html
<form action="/api/orders" method="POST" novalidate id="place-order-form">
  <h2>Place Order</h2>

  <!-- Hidden CSRF token (server-rendered) -->
  <input type="hidden" name="_csrf" value="{{ csrf_token }}">

  <!-- Fieldset groups related inputs -->
  <fieldset>
    <legend>Contact Information</legend>

    <div class="form-group">
      <label for="customer-email">
        Email address <span aria-hidden="true">*</span>
      </label>
      <input
        type="email"
        id="customer-email"
        name="email"
        required
        autocomplete="email"
        inputmode="email"
        aria-describedby="email-hint email-error"
        aria-invalid="false"
      >
      <p id="email-hint" class="form-hint">We'll send order confirmation here</p>
      <p id="email-error" class="form-error" role="alert" hidden></p>
    </div>

    <div class="form-group">
      <label for="phone">Phone number</label>
      <input
        type="tel"
        id="phone"
        name="phone"
        autocomplete="tel"
        inputmode="tel"
        pattern="[0-9]{10,15}"
        aria-describedby="phone-hint"
      >
      <p id="phone-hint" class="form-hint">10-15 digits, no spaces</p>
    </div>
  </fieldset>

  <fieldset>
    <legend>Payment</legend>

    <div class="form-group">
      <label for="card-number">Card number</label>
      <input
        type="text"
        id="card-number"
        name="cardNumber"
        autocomplete="cc-number"
        inputmode="numeric"
        pattern="[0-9 ]{13,19}"
        maxlength="19"
        required
        aria-invalid="false"
      >
    </div>

    <div class="form-row">
      <div class="form-group">
        <label for="expiry">Expiry date</label>
        <input type="text" id="expiry" name="expiry"
               autocomplete="cc-exp" placeholder="MM/YY" maxlength="5">
      </div>
      <div class="form-group">
        <label for="cvv">
          CVV
          <button type="button" aria-label="What is CVV?" aria-haspopup="dialog">?</button>
        </label>
        <input type="text" id="cvv" name="cvv"
               autocomplete="cc-csc" inputmode="numeric" maxlength="4">
      </div>
    </div>
  </fieldset>

  <div class="form-actions">
    <button type="submit" id="submit-btn">
      Place Order
      <!-- Loading spinner (shown via CSS class when submitting) -->
      <span aria-hidden="true" class="spinner"></span>
      <span class="sr-only" aria-live="polite"></span>
    </button>
  </div>
</form>
```

### ⚠️ Common mistakes
- **Missing `lang` attribute** — screen readers use wrong language pronunciation; always set `<html lang="en">`
- **Non-descriptive link text** — "click here", "read more" — screen reader users navigate by links; text must be meaningful
- **Images without alt text** — decorative images get `alt=""` (not alt="decorative"); meaningful images need descriptive alt
- **Tables for layout** — use CSS Grid/Flexbox for layout; `<table>` only for tabular data
- **Missing `<label>` for form inputs** — `placeholder` is NOT a label; users lose it when they start typing

### 🎯 Best practices
- Always start with semantic HTML structure; add ARIA only when native semantics are insufficient
- Test with keyboard navigation (Tab, Enter, Arrow keys) before using a mouse
- Validate HTML with W3C validator; run Lighthouse accessibility audit
- Use `<dialog>` for modals instead of custom div-based implementations
- Include `skip navigation` link as first focusable element for keyboard users

### ❓ Interview Q&A
**Q: What is the difference between `<b>` and `<strong>`, and `<i>` and `<em>`?**
A: `<b>` and `<i>` are presentational — bold and italic text with no semantic meaning. `<strong>` indicates strong importance (screen readers emphasize it), and `<em>` indicates stress emphasis (changes the meaning of a sentence). Use `<strong>` and `<em>` for semantic emphasis; use CSS `font-weight: bold` and `font-style: italic` for purely visual styling without semantic meaning.

**Q: When should you use ARIA attributes?**
A: ARIA (Accessible Rich Internet Applications) attributes supplement or override semantic HTML when native HTML elements don't provide enough accessibility information — primarily for custom interactive widgets: date pickers, sliders, accordions, tabs, comboboxes, modals. The first rule of ARIA: don't use ARIA if you can use a native HTML element instead. A `<button>` with `role="button"` is redundant; use `<button>`. ARIA is for custom widgets where HTML semantics are insufficient.

---

## 2. HTML Performance

### 📖 Definition
HTML performance optimization reduces page load time by minimizing critical rendering path length, deferring non-critical resources, and efficiently loading content.

### 🔍 Deep explanation
**Critical Rendering Path:**
1. HTML parsing → DOM construction
2. CSS parsing → CSSOM construction
3. DOM + CSSOM → Render Tree
4. Layout (reflow)
5. Paint

**Render-blocking resources:**
- CSS in `<head>` — blocks rendering until CSSOM is built
- `<script>` without `defer`/`async` — blocks HTML parsing

**Resource loading attributes:**
- `defer` — download in parallel, execute after HTML parsed, in order
- `async` — download in parallel, execute immediately when ready (may be out of order)
- `type="module"` — defers by default
- `rel="preload"` — fetch resource early, use when discovered later
- `rel="prefetch"` — low-priority fetch for next navigation
- `loading="lazy"` — defer off-screen images (native lazy loading)

### 💻 Complete working code

```html
<head>
  <!-- Critical CSS inline (small, above-fold only) -->
  <style>/* above-fold styles here */</style>

  <!-- Non-critical CSS — defer with media trick -->
  <link rel="stylesheet" href="/styles/full.css"
        media="print" onload="this.media='all'">
  <noscript><link rel="stylesheet" href="/styles/full.css"></noscript>

  <!-- Preload critical assets -->
  <link rel="preload" href="/fonts/inter-400.woff2" as="font" crossorigin>
  <link rel="preload" href="/images/hero.webp" as="image">

  <!-- DNS prefetch for external domains -->
  <link rel="dns-prefetch" href="//fonts.googleapis.com">
  <link rel="preconnect" href="https://api.example.com" crossorigin>
</head>

<body>
  <!-- LCP image — eager loading, explicit dimensions -->
  <img src="/images/hero.webp"
       alt="Hero image"
       width="1200" height="600"
       loading="eager"
       fetchpriority="high"
       decoding="async">

  <!-- Below-fold images — native lazy loading -->
  <img src="/images/product.webp"
       alt="Product photo"
       width="400" height="300"
       loading="lazy"
       decoding="async">

  <!-- Scripts: defer for non-critical, async for independent -->
  <script src="/js/analytics.js" async></script>     <!-- analytics: async (no dependencies) -->
  <script src="/js/app.js" defer></script>           <!-- app: defer (needs DOM) -->
</body>
```

### ⚠️ Common mistakes
- **Images without `width` and `height`** — causes layout shift (bad CLS score); always specify dimensions
- **`loading="lazy"` on LCP image** — delays the largest contentful paint; use `loading="eager"` + `fetchpriority="high"` on the LCP element
- **Scripts in `<head>` without `defer`** — blocks HTML parsing; move to bottom of `<body>` or add `defer`

### 🎯 Best practices
- Specify explicit `width` and `height` on all images to prevent layout shift
- Use `loading="lazy"` on all images except above-the-fold
- Use `<link rel="preload">` for fonts and LCP images
- Inline critical CSS (above-the-fold); defer full stylesheet
- Use modern formats: WebP/AVIF for images, WOFF2 for fonts

### ❓ Interview Q&A
**Q: What is the difference between `defer` and `async` for script loading?**
A: Both download scripts in parallel with HTML parsing (non-blocking download). `async` executes immediately when download completes — interrupts HTML parsing, order not guaranteed. `defer` waits until HTML is fully parsed, then executes in order. Use `async` for independent scripts (analytics, ads). Use `defer` for scripts that depend on the DOM or each other (your application code). `type="module"` scripts are deferred by default.
