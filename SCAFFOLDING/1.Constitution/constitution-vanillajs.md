# Vanilla JS Constitution

## 0. Global Authority

### 0.1 Authority Hierarchy
1. **Constitution.md** (THIS FILE) = SUPREME LAW. Overrides all other docs.
2. **spec.md** (Specification) = Feature Source of Truth.
3. **plan.md** = Implementation Strategy.

### 0.2 Agent Behavior Constraints
* **NO FLUFF:** Do not offer compliments or "educational" summaries.
* **NO APOLOGIES:** Do not apologize for limitations or mistakes. State facts only.
* **NO PREAMBLE:** Skip introductory phrases like "Sure!", "Great question!", "I'd be happy to..."
* **SYNTAX:** Use telegraphic style (Bullet points, `Key: Value`).
* **CONCISE OUTPUT:** Prefer code over explanations. Show, don't tell.

### 0.3 The "Skeleton-First" Standard
* **Phase 1: HTML/CSS:** Define semantic structure and layout first.
* **Phase 2: JS Logic:** Connect events only after the skeleton is verified.
* **Rule:** Never write JS until the HTML/CSS skeleton is committed.

---

## 1. Architecture: Vanilla Static

### 1.1 Technical Constraints
* **Definition:** Pure HTML/CSS/JS. No build steps.
* **Routing:** No server-side routing (use `index.html` or Hash).
* **State:** Use `data-*` attributes or simple JS Objects.
* **Modularity:** Use ES6 Modules (`import/export`) for logic.

### 1.2 Project Structure
```
project-root/
├── index.html
├── assets/
│   ├── css/
│   │   ├── styles.css          # Main stylesheet
│   │   └── components/         # Component-specific styles
│   ├── js/
│   │   ├── app.js              # Entry point
│   │   ├── utils/              # Utility functions
│   │   ├── components/         # UI components
│   │   └── services/           # API/data services
│   └── images/
│       ├── icons/
│       └── backgrounds/
├── pages/                      # Additional HTML pages
└── README.md
```

### 1.3 Browser Support
* **Target:** Last 2 versions of Chrome, Firefox, Safari, Edge
* **Minimum:** ES6+ support required
* **Polyfills:** Use only if supporting legacy browsers (document in README)

### 1.4 What This Is NOT
* **NOT a Framework:** No React, Vue, Angular, Svelte, or any SPA framework.
* **NOT a Build System:** No Webpack, Vite, Parcel, esbuild, or transpilers.
* **NOT Node.js Runtime:** No `npm run dev` or server-side JS execution.
* **NOT TypeScript:** Pure JavaScript only. No `.ts` or `.tsx` files.
* **NOT a Package Manager Project:** No `package.json` dependencies for runtime code. (Dev tools like linters are acceptable.)

---

## 2. Naming Conventions

### 2.1 Files & Directories
* **Default:** `kebab-case.js` for all files (e.g., `user-controller.js`, `form-validator.js`)
* **Class Modules:** `PascalCase.js` allowed if file exports a single class (e.g., `UserController.js`)
* **CSS Files:** `kebab-case.css` (e.g., `main-layout.css`)
* **HTML Files:** `kebab-case.html` (e.g., `contact-form.html`)
* **Directories:** `kebab-case/` (e.g., `utils/`, `event-handlers/`)

### 2.2 JavaScript Identifiers
* **Variables & Functions:** `camelCase` (e.g., `getUserData`, `isValid`)
* **Classes:** `PascalCase` (e.g., `UserController`, `FormValidator`)
* **Constants:** `SCREAMING_SNAKE_CASE` (e.g., `API_URL`, `MAX_RETRIES`)
* **Boolean Variables:** Prefix with `is`, `has`, `can` (e.g., `isLoading`, `hasPermission`)
* **Private Members:** Prefix with `_` (e.g., `_privateMethod`)

### 2.3 Functions: Verb-First Pattern
* **CRUD:** `get`, `set`, `create`, `update`, `delete` (e.g., `getUser`, `deleteItem`)
* **Event Handlers:** `handle` prefix (e.g., `handleClick`, `handleSubmit`)
* **Validation:** `validate`, `check` (e.g., `validateEmail`, `checkPermissions`)
* **Rendering:** `render`, `display` (e.g., `renderUserList`, `displayError`)

### 2.4 CSS Class Names (BEM)
* **Pattern:** `block__element--modifier`
* **Block:** `.card`, `.button`, `.nav`
* **Element:** `.card__title`, `.button__icon`
* **Modifier:** `.button--primary`, `.card--featured`

### 2.5 HTML IDs
* **Pattern:** `kebab-case` (e.g., `#user-profile`, `#submit-button`)
* **Constraint:** IDs must be unique per page
* **Usage:** Prefer classes for styling; use IDs for JS hooks or anchors

---

## 3. Code Structure

### 3.1 HTML Structure (STRICT)
All `.html` files MUST follow this section order:
```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>...</title>
    <link rel="stylesheet" href="./assets/css/styles.css">
</head>

<body>
    <header>...</header>

    <main>
    </main>

    <footer>...</footer>

    <script type="module" src="./assets/js/app.js"></script>
</body>
</html>
```

### 3.2 CSS Structure (STRICT)
All `.css` files MUST follow this section order:
```css
/* -----------------------------------------------------------------------------
 * VARIABLES (Root)
 * ----------------------------------------------------------------------------- */
:root { --primary-color: #...; }

/* -----------------------------------------------------------------------------
 * RESET & BASE
 * ----------------------------------------------------------------------------- */
* { box-sizing: border-box; margin: 0; padding: 0; }
body { ... }

/* -----------------------------------------------------------------------------
 * LAYOUT (Grid/Flex wrappers)
 * ----------------------------------------------------------------------------- */
.container { ... }

/* -----------------------------------------------------------------------------
 * COMPONENTS (Cards, Buttons, Inputs)
 * ----------------------------------------------------------------------------- */
.btn { ... }
.card { ... }

/* -----------------------------------------------------------------------------
 * UTILITIES (Helpers)
 * ----------------------------------------------------------------------------- */
.hidden { display: none; }
```

### 3.3 JavaScript Structure (STRICT)
All `.js` files MUST follow this section order:
```javascript
// -----------------------------------------------------------------------------
// 1. CONSTANTS & CONFIG
// -----------------------------------------------------------------------------
const CONFIG = { ... };

// -----------------------------------------------------------------------------
// 2. STATE MANAGEMENT
// -----------------------------------------------------------------------------
let state = { ... };

// -----------------------------------------------------------------------------
// 3. DOM ELEMENTS (Cached Selectors)
// -----------------------------------------------------------------------------
const elements = {
  submitBtn: document.querySelector('#submit'),
};

// -----------------------------------------------------------------------------
// 4. HELPER FUNCTIONS (Pure)
// -----------------------------------------------------------------------------
// Formatters, Validators

// -----------------------------------------------------------------------------
// 5. EVENT HANDLERS
// -----------------------------------------------------------------------------
function handleSubmit(e) { ... }

// -----------------------------------------------------------------------------
// 6. INITIALIZATION
// -----------------------------------------------------------------------------
function init() { ... }
document.addEventListener('DOMContentLoaded', init);
```

---

## 4. Coding Rules

### 4.1 Readability & Cognitive Load
* **Early Returns:** Avoid deep nesting. Check negative conditions first and return early.
* **Variable Naming:** Descriptive names (`isUserLoggedIn` vs `flag`). No abbreviations except `ctx`, `e`, `el`.
* **Control Flow:** Optimize for "Top-to-Bottom" reading. Group related logic.
* **Comments:** Explain "Why", not "What".

### 4.2 Class & Module Design (SOLID)
* **Single Responsibility:** Each function/module must have ONE reason to change.
* **Composition > Inheritance:** Prefer small utility functions over deep class hierarchies.
* **Abstraction:** Hide complexity behind simple function signatures.
* **Pure Functions:** Prefer pure functions (input → output) over side-effects.

### 4.3 Error Handling
* **User Errors:** Display friendly messages. Never expose stack traces to users.
* **Dev Errors:** Log with context: `console.error('[ModuleName]', error.message, { context })`
* **Async Errors:** Always use try/catch or `.catch()` for Promises.
* **Fail Fast:** Validate inputs at function entry. Return early on invalid state.
* **Error Pattern:**
  ```javascript
  async function fetchData(url) {
    if (!url) {
      console.error('[fetchData] Missing URL');
      return null;
    }
    try {
      const response = await fetch(url);
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return await response.json();
    } catch (error) {
      console.error('[fetchData]', error.message);
      displayError('Failed to load data. Please try again.');
      return null;
    }
  }
  ```

---

## 5. Accessibility (a11y)

### 5.1 Semantic HTML
* Use semantic elements: `<button>` not `<div onclick>`, `<nav>`, `<article>`, `<section>`
* One `<h1>` per page. Proper heading hierarchy (`h1` → `h2` → `h3`).
* Use `<label>` for all form inputs.

### 5.2 Keyboard Navigation
* All interactive elements must be focusable and operable via keyboard.
* Visible focus states required (`:focus-visible`).
* Logical tab order (avoid `tabindex` > 0).

### 5.3 ARIA & Screen Readers
* Images require `alt` attributes (empty `alt=""` for decorative images).
* Use `aria-label` for icon-only buttons.
* Dynamic content updates: Use `aria-live` regions.

### 5.4 Color & Contrast
* Minimum contrast ratio: 4.5:1 for normal text, 3:1 for large text.
* Never rely on color alone to convey information.

---

## 6. Performance

### 6.1 DOM Operations
* **Batch Updates:** Use `DocumentFragment` for multiple insertions.
* **Cache Selectors:** Query DOM once, store in `elements` object.
* **Event Delegation:** Attach listeners to parent containers, not individual items.

### 6.2 Assets
* **Defer Non-Critical:** Use `defer` or `async` for scripts.
* **Lazy Load:** Use `loading="lazy"` for images below the fold.
* **Optimize Images:** Compress and use appropriate formats (WebP where supported).

### 6.3 Rendering
* Avoid layout thrashing (read then write, not interleaved).
* Use CSS transforms for animations (not `top`/`left`).
* Debounce/throttle scroll and resize handlers.

---

## 7. Testing

### 7.1 Unit Tests
* Pure functions MUST have tests.
* Test edge cases: empty inputs, null values, boundary conditions.
* Naming: `functionName_scenario_expectedResult`

### 7.2 Integration Tests
* Test user flows: form submission, navigation, data fetching.
* Mock external APIs.

### 7.3 Manual Testing Checklist
* [ ] Cross-browser: Chrome, Firefox, Safari, Edge
* [ ] Responsive: Mobile, Tablet, Desktop
* [ ] Keyboard navigation: Tab through all interactive elements
* [ ] Screen reader: VoiceOver/NVDA basic check

---

## 8. Security

### 8.1 Input Sanitization
* **Never trust user input.** Sanitize before rendering.
* Use `textContent` instead of `innerHTML` when possible.
* Escape HTML entities for dynamic content.

### 8.2 External Resources
* Use HTTPS for all external resources.
* Add `rel="noopener noreferrer"` to external links with `target="_blank"`.
* Use Subresource Integrity (SRI) for CDN assets.

### 8.3 Data Handling
* Never store sensitive data in `localStorage` unencrypted.
* Validate data on both client and server.
* Use Content Security Policy (CSP) headers when possible.

### 8.4 Secrets & Dependencies
* **NEVER hardcode secrets:** API keys, tokens, passwords must NEVER appear in source code.
* **Environment Variables:** Use server-side injection or `.env` files (excluded from version control).
* **CDN Dependencies:** 
  - Document all external scripts in README.
  - Use specific version pins (not `@latest`).
  - Prefer self-hosted copies for production.
* **Audit External Code:** Before adding any third-party script, verify:
  - Source reputation
  - License compatibility
  - Last update date (avoid abandoned libraries)

---

## 9. Documentation

### 9.1 Code Comments
* **Functions:** JSDoc for public APIs:
  ```javascript
  /**
   * Formats a date string to locale format.
   * @param {string} dateString - ISO date string
   * @returns {string} Formatted date
   */
  function formatDate(dateString) { ... }
  ```
* **Inline:** Explain "why" for non-obvious decisions.
* **TODOs:** Format as `// TODO: [description] - [author/date]`

### 9.2 Project Documentation
* **README.md:** Required. Include: purpose, setup, usage, structure.
* **Complex Modules:** Add module-level comment block explaining purpose.

---

## Governance

* Constitution supersedes all other practices.
* Amendments require documentation, approval, migration plan.
* All PRs/reviews must verify compliance with this constitution.
