# Car Project Design System (Tailwind + Dark Mode)

This document codifies the visual and interaction rules observed across the HTML pages in this repo and should be followed for all future UI work.

## Tech Stack
- Tailwind CSS via CDN
- Font Awesome 6 for icons
- Google Font: Poppins (300–700)
- Chart.js (when charts are needed)

## Theme
- Tailwind `darkMode: 'class'`
- Brand colors
  - `primary`: `#3B82F6`
  - `secondary`: `#1E40AF`
- Base surfaces and text
  - Body: `bg-gray-50 dark:bg-gray-900`
  - Text: `text-gray-900 dark:text-white`

Tailwind config to include in pages (via inline script):
```html
<script>
  tailwind.config = {
    darkMode: 'class',
    theme: {
      extend: { colors: { primary: '#3B82F6', secondary: '#1E40AF' } }
    }
  }
</script>
```

## Typography
- Global font: Poppins for all elements
- Use Tailwind font sizes and weights; headlines bold (`font-bold`/`font-semibold`)

## Layout & Spacing
- Page container: `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`
- Section spacing: default `py-12`; featured `py-16`
- With fixed navbar: top padding `pt-16` or `pt-24` depending on page header
- Grid patterns
  - Listing cards: `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`
  - Filters/settings: `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6`

## Navbar
- Shell: `bg-white/80 dark:bg-gray-800/80 backdrop-blur-md shadow-lg fixed w-full z-50`
- Height: `h-16` with `flex justify-between`
- Brand text: `bg-clip-text text-transparent bg-gradient-to-r from-primary to-secondary`
- Links: base `text-gray-500 dark:text-gray-300`, active `text-gray-900 dark:text-white border-primary`
- Mobile menu: toggle `hidden` on an element with `sm:hidden`

## Cards
- Shell: `bg-white dark:bg-gray-800 rounded-xl overflow-hidden shadow-lg card-hover`
- Hover: translate a few px and add subtle shadow (`card-hover` utility)
- Inner padding: `p-6` (default) or `p-8` for emphasis
- Price badge: prefer `price-tag` gradient or `bg-primary text-white rounded-full`

## Buttons
- Primary: `bg-gradient-to-r from-primary to-secondary text-white rounded-full px-6-8 py-2-3 hover:opacity-90 transition-all`
- Secondary: `border-2 border-primary text-primary hover:bg-primary hover:text-white`
- Icon buttons: `p-2 rounded-lg text-gray-500 hover:text-primary transition-colors`

## Forms
- Inputs/selects/textarea base:
  - `bg-white dark:bg-gray-700 text-gray-900 dark:text-white`
  - `border border-gray-200 dark:border-gray-600 rounded-lg`
  - `form-input-transition focus:outline-none focus:ring-2 focus:ring-primary/20 focus:border-primary/50`
- Select chevron: use `custom-select` utility (adds background SVG and right padding)
- Checkboxes: `form-checkbox rounded text-primary focus:ring-primary`
- Number inputs: hide spinners (CSS already present in pages)

## Statuses/Badges
- `status-active`: green gradient
- `status-pending`: yellow/orange gradient
- `status-expired`: red gradient

## Imagery
- Listing card image: `h-48 object-cover`
- Gallery thumbs: `image-gallery-thumb` with hover scale and light shadow

## Data Visualization
- Chart.js defaults
  - Line color: `#3B82F6`
  - Fill: `rgba(59, 130, 246, 0.1)`
  - Hide legend for single-series charts
  - Y-axis labels: `$` + thousands formatting

## Dark Mode
- Toggle the `dark` class on `<html>` and persist using localStorage
```html
<script>
  const darkModeToggle = document.getElementById('darkModeToggle');
  const html = document.documentElement;
  const icon = darkModeToggle?.querySelector('i');

  // initialize from storage
  if (localStorage.getItem('darkMode') === 'true') {
    html.classList.add('dark');
    icon?.classList.remove('fa-moon');
    icon?.classList.add('fa-sun');
  }

  darkModeToggle?.addEventListener('click', () => {
    html.classList.toggle('dark');
    const isDark = html.classList.contains('dark');
    localStorage.setItem('darkMode', isDark);
    if (icon) {
      icon.classList.toggle('fa-moon', !isDark);
      icon.classList.toggle('fa-sun', isDark);
    }
  });
</script>
```

## Reusable Utilities (centralize in styles.css)
- `card-hover`: subtle lift and shadow on hover
- `price-tag`: gradient background `linear-gradient(135deg, #3B82F6 0%, #1E40AF 100%)`
- `form-input-transition`: `transition: all 0.2s ease-in-out` + light focus glow
- `custom-select`: remove native arrow and add SVG chevron; add `pr-10`/`pr-12`
- `status-active | status-pending | status-expired`: gradient chips
- `image-gallery-thumb`: 0.3s scale + shadow on hover
- `animate-float`: used sparingly (brand icon)

## Component Patterns
- Filter panels: `rounded-xl p-6 shadow-lg bg-white dark:bg-gray-800` with grid layout
- Statistic tiles: `p-4 bg-gray-50 dark:bg-gray-700 rounded-lg`
- Pagination: rounded buttons; active page has `bg-primary text-white`

## Accessibility
- All images must have descriptive `alt`
- Keep labels for inputs; use `sr-only` when labels are visually hidden
- Ensure contrast remains AA in dark and light modes

## Conventions
- Breakpoints: Tailwind defaults (`sm`, `md`, `lg`)
- Use Tailwind utility classes; avoid ad-hoc inline styles
- Prefer semantic HTML elements (nav, main, section, etc.)

## Pending Decisions
- Brand name: pages mix “CarSocial” and “CarShop” → choose one (recommended: “CarSocial”).

## Recommended Unifications
1. Extract all custom utilities above into a single `styles.css` and link it across pages.
2. Standardize dark-mode script to the localStorage version shown here.
3. Use a single navbar implementation across pages (same structure, classes, and behaviors).
4. Normalize brand text/logo and navigation labels across all pages.

---
Last updated: this version created from the current HTML pages in the repository.
