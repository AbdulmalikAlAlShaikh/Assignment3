# Technical Documentation – Assignment 3

## Architecture Overview

This portfolio website is a single-page application built with vanilla HTML, CSS, and JavaScript. It follows a modular function architecture where each feature is encapsulated in its own initialization function, all wired together in a single `DOMContentLoaded` event listener.

```
index.html          ← Structure & Semantic Markup
css/styles.css      ← Design System, Layout, Components, Responsive
js/script.js        ← All Interactive Logic, API Calls, State Management
```

## Design System

### CSS Custom Properties

The entire visual system is driven by CSS custom properties defined in `:root`, with a `[data-theme="light"]` override for the light theme. This enables instant theme switching without redundant CSS rules.

**Key Tokens:**
| Token | Purpose |
|---|---|
| `--color-bg` / `--color-bg-secondary` | Page background colors |
| `--color-surface` / `--color-surface-hover` | Card/surface backgrounds |
| `--color-text` / `--color-text-secondary` | Primary and muted text |
| `--color-border` | Borders and dividers |
| `--gradient-primary` | Purple-to-blue gradient (brand identity) |
| `--gradient-secondary` | Pink-to-amber gradient (accent) |
| `--transition-fast/base/slow` | Consistent animation timing |

### Typography
- **Font**: Inter (Google Fonts) with system font fallbacks
- **Scale**: 7 sizes from `--font-size-sm` (0.875rem) to `--font-size-5xl` (3rem)
- **Responsive**: Font sizes adjust at 968px, 768px, and 480px breakpoints

## Feature Implementation Details

### 1. API Integration

#### GitHub Repositories (`fetchGitHubRepos()`)
- **Endpoint**: `GET https://api.github.com/users/{username}/repos?sort=updated&per_page=6`
- **States**: Loading (spinner) → Success (card grid) → Error (retry button)
- **Card Data**: Name, description, language (with color dot), stars, forks, last updated date
- **Security**: HTML escaping via `escapeHtml()` to prevent XSS from repo data
- **Language Colors**: Static `LANG_COLORS` map for 15+ programming languages

#### Quote API (`fetchQuote()`)
- **Endpoint**: `GET https://dummyjson.com/quotes/random`
- **States**: Loading → Success → Error
- **Features**: "New Quote" button for re-fetching

### 2. Complex Logic

#### Multi-Condition Project Filtering (`initProjectFilter()`)
The filter system combines four independent criteria:

```
Step 1: Check TAG filter (all / design / dev / uiux)
Step 2: Check LEVEL filter (all / beginner / intermediate / advanced)
Step 3: Check SEARCH term (title, description, tags)
Step 4: Cards matching ALL three conditions are visible
Step 5: Sort visible cards by selected order (newest/oldest/a-z/z-a)
Step 6: Re-order DOM elements to match sort
Step 7: Show/hide empty state based on result count
```

Each project card has `data-tags`, `data-date`, and `data-level` attributes used by the filter logic.

#### Visit Timer (`initVisitTimer()`)
- Records `Date.now()` on page load
- Uses `requestAnimationFrame` for smooth, efficient updates
- Displays elapsed time in "Xm Ys" or "Ys" format

#### Form Validation (`validateForm()`)
Multi-step validation chain:
1. Empty field check
2. Minimum length check (name ≥ 2, message ≥ 10)
3. Format check (name: letters/spaces/Arabic only, email: regex)
4. Real-time blur validation for instant feedback

### 3. State Management

| Feature | Storage | Key | Scope |
|---|---|---|---|
| Theme | `localStorage` | `theme` | Persistent across visits |
| Visitor Name | `localStorage` | `visitorName` | Persistent across visits |
| Login State | `sessionStorage` | `isLoggedIn` | Current tab only |
| Collapsible Sections | CSS classes | N/A | Current page view only |

#### Visitor Name Flow
```
Page Load → Check localStorage("visitorName")
  → null: Show welcome modal
    → Submit: Save name, update greeting, show toast
    → Skip: Save empty string, hide modal
  → exists: Use name in greeting ("Good morning, Ahmed!")
```

#### Login Simulation Flow
```
Click Login Button → Toggle sessionStorage("isLoggedIn")
  → true: Add .logged-in class, show member content, update text to "Log Out"
  → false: Remove .logged-in class, hide member content, update text to "Log In"
```

### 4. Performance Optimizations

| Optimization | Implementation |
|---|---|
| Lazy loading images | `loading="lazy"` attribute on all `<img>` tags |
| Debounced search | `debounce()` utility wraps search input handler (250ms delay) |
| Efficient timer | `requestAnimationFrame` instead of `setInterval` |
| Preconnect hints | `<link rel="preconnect">` for fonts.googleapis.com, api.github.com, dummyjson.com |
| Font display swap | `&display=swap` parameter in Google Fonts URL |
| CSS transitions | `will-change`-free approach using `transform` and `opacity` for GPU acceleration |
| Minimal reflows | Sort operation appends cards in order rather than rebuilding the DOM |

### 5. Debounce Implementation

```javascript
function debounce(func, wait) {
  let timeout;
  return function (...args) {
    clearTimeout(timeout);
    timeout = setTimeout(() => func.apply(this, args), wait);
  };
}
```

This prevents the filter function from being called on every keystroke. Instead, it waits 250ms after the user stops typing before filtering.

## Responsive Design Strategy

| Breakpoint | Changes |
|---|---|
| ≤ 968px | Hero grid → single column, projects grid → single column |
| ≤ 768px | Navigation becomes mobile slide-out menu, filter bar stacks vertically, login text hidden (icon only) |
| ≤ 480px | Font sizes reduced, container padding reduced, card padding reduced |

## Accessibility

- Semantic HTML5 elements (`<header>`, `<main>`, `<section>`, `<footer>`, `<nav>`, `<article>`)
- `aria-label` attributes on icon-only buttons
- Keyboard navigation support (Enter key for modal submission)
- Color contrast compliant in both themes
- Focus styles on interactive elements
- `alt` text on all images

## Error Handling Strategy

Every async operation follows the same pattern:
1. Show loading indicator
2. Attempt fetch with `async/await`
3. Validate response status (`response.ok`)
4. Parse and render data on success
5. Catch errors and show user-friendly error state
6. Display toast notification for feedback

## File Sizes

| File | Size |
|---|---|
| `index.html` | ~15 KB |
| `css/styles.css` | ~23 KB |
| `js/script.js` | ~16 KB |
| Total (excluding images) | ~54 KB |

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- No polyfills required — uses standard ES6+ and modern CSS features
