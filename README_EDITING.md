# HANUKOREA du học Hàn Quốc - CSS Editing Guide

This directory contains supporting CSS files for deep editing of the HANUKOREA du học Hàn Quốc website.

## File Structure

```
outputs/
├── styles.css          # Main stylesheet with all original styles
├── colors.json         # Color palette configuration
├── typography.json     # Typography configuration
├── components.css      # Component-specific styles and utilities
└── README_EDITING.md   # This guide
```

## How to Use These Files

### 1. **styles.css** - Main Stylesheet
Contains the complete original CSS from the website with all variables, layouts, and responsive styles. This is the foundation file.

**To modify:**
- Edit existing rules or add new ones
- Variables are defined in `:root` at the top
- All original classes and IDs are preserved
- Responsive breakpoints maintain original behavior

### 2. **colors.json** - Color Configuration
Defines the color palette used throughout the site. Makes it easy to:
- Change the color scheme globally
- Reference colors consistently across files
- Quick color adjustments without digging through CSS

**Color variables available:**
- `snow`: #fbf9fa (primary background)
- `mist`: #f3edf0 (band background)
- `blossom`: #e9a3b8 (accent color)
- `blossomDeep`: #c24d78 (deep accent)
- `plum`: #3a2230 (primary text)
- `plum-soft`: #6e5563 (secondary text)
- `line`: #e8dde2 (divider color)

### 3. **typography.json** - Typography Configuration
Defines font families and sizes used on the site.

**Font families:**
- `--f-display`: 'Playfair Display', 'Noto Serif KR', 'Batang', serif (for headings)
- `--f-body`: 'Be Vietnam Pro', 'Noto Sans KR', 'Malgun Gothic', system-ui, sans-serif (for body text)

**Font sizes available:**
- `eyebrow`: .78rem (section intro text)
- `lead`: 1.15rem (hero description)
- `h1`: clamp(2.1rem, 6vw, 3.7rem) (main headline)
- `h2`: clamp(1.6rem, 4vw, 2.3rem) (section headings)
- `h3`: 1.2rem (subheadings)
- `body`: 16px (paragraph text)
- `caption`: .88rem (list items, notes)
- `small`: .85rem (labels)
- `tiny`: .76rem (contact info)

### 4. **components.css** - Component Utilities
Contains additional component styles that can be added to enhance the original design:

- Navigation link hover effects
- CTA button styles and hover states
- Feature card hover effects
- School card hover effects
- Path item interactions
- Visa pill animations
- FAQ/detail widget styling
- Contact channel styling
- Language button states
- Reduced motion media query support

### 5. **Editing Workflow**

**Step 1: Understand the Original**
The original HTML has inline CSS in `<style>` tags. These output files extract and organize those styles.

**Step 2: Make Your Changes**
- Edit `styles.css` for main layout/structure changes
- Edit `colors.json` for color scheme changes
- Edit `typography.json` for font changes
- Add to `components.css` for new interactive effects

**Step 3: Apply Changes**
To apply these styles to the website, you would typically:
1. Add a `<link rel="stylesheet" href="styles.css">` in the HTML `<head>`
2. Or replace the inline `<style>` block with the compiled CSS

**Step 4: Test Responsively**
- Original breakpoints are preserved:
  - `max-width: 720px`: Mobile nav hides
  - `prefers-reduced-motion`: Disables button hover animations

## Customization Tips

### Changing the Color Scheme
Edit `colors.json` and update the CSS variables in `styles.css`:
```css
:root {
  --snow: #your-color;
  --blossom: #your-color;
  --plum: #your-color;
  /* etc. */
}
```

### Adding New Features
1. Add CSS rules to `components.css`
2. Reference new classes in your HTML modifications
3. Ensure responsive behavior matches the original design

### Font Changes
Edit `typography.json` and update the `font-family` values in `styles.css`:
```css
body {
  font-family: your-font-stack;
}
h1, h2, h3 {
  font-family: your-display-font-stack;
}
```

## Important Notes

- **Preserve Original Structure**: The original HTML structure and class names should be maintained
- **Responsive Design**: All media queries from the original are preserved in `styles.css`
- **Language Handling**: The `html[data-l="vi"] [lang="ko"]` and `html[data-l="ko"] [lang="vi"]` rules are kept for Vietnamese/Korean language switching
- **Petals Animation**: The canvas-based petals animation is in the original HTML script - CSS supports but doesn't override it
- **Accessibility**: Focus-visible styles and reduced motion media queries are included

## Backup Recommendation

Before making significant changes:
1. Copy the original HTML file
2. Keep these CSS files as your modification layer
3. Test changes on a local copy first

---

*Generated for HANUKOREA du học Hàn Quốc website editing session*