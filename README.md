
# Frontend Mentor - Recipe Page

A responsive recipe page built as a solution to the [Frontend Mentor Recipe Page challenge](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm).

The project focuses on a clean presentation of a simple omelette recipe and uses a modern, mobile-first CSS approach. Its stylesheet includes fluid typography and spacing, logical properties, custom properties, cascade layers, and other modern CSS features.

## Table of contents

- [Overview](#overview)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [Features](#features)
- [Modern CSS techniques](#modern-css-techniques)
- [Built with](#built-with)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [What I learned](#what-i-learned)
- [Continued development](#continued-development)
- [Useful resources](#useful-resources)
- [AI collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

The page contains a recipe introduction, preparation time, ingredients, step-by-step instructions, and nutritional information. It adapts to both mobile and desktop screens while keeping the content readable and easy to follow.

### Screenshots

**Desktop**

![Desktop preview](./screenshots/desktop-screenshot.jpeg)

**Mobile**

![Mobile preview](./screenshots/mobile-screenshot.jpeg)

### Links

- **Live site:** [fem-recip-page.netlify.app](https://fem-recip-page.netlify.app/)
- **GitHub repository:** [github.com/realsinaghadimi/recipe-page](https://github.com/realsinaghadimi/recipe-page)

## Features

- Responsive, mobile-first layout.
- Fluid typography and spacing that scale with the viewport.
- Semantic HTML structure for recipe content.
- Reusable CSS design tokens for colors, typography, and spacing.
- Locally hosted fonts.
- Reduced-motion support and accessible visually hidden content.

## Modern CSS techniques

A key part of this project is the use of modern CSS features to create a responsive and maintainable stylesheet.

### Fluid typography and spacing

CSS `clamp()` is used to define fluid type sizes and spacing tokens based on [utopia tool](https://utopia.fyi/). This allows values to scale smoothly within a defined range as the viewport changes, rather than relying exclusively on breakpoint-by-breakpoint adjustments.

```css
:root {
  --step-0: clamp(1rem, 1rem + 0vw, 1rem);
  --step-h1: clamp(2.5rem, 2.3239rem + 0.7512vw, 3rem);

  --space-xs: clamp(1rem, 0.912rem + 0.3756vw, 1.25rem);
  --space-m: clamp(2rem, 1.8239rem + 0.7512vw, 2.5rem);
}
```

### CSS logical properties

Logical properties are used instead of relying everywhere on physical directions such as `left`, `right`, `top`, and `bottom`. Examples in the stylesheet include:

- `margin-inline`
- `padding-inline-start`
- `padding-block`
- `border-block-end`
- `inline-size`
- `block-size`

This makes layout rules more adaptable to different writing modes and text directions.

### CSS custom properties

The stylesheet defines reusable custom properties for the color palette, font families, font weights, type scale, and spacing scale. These design tokens help keep the visual system consistent and make global adjustments easier.

### CSS cascade layers

Styles are organized into cascade layers to make the stylesheet's structure and precedence easier to understand:

```css
@layer base {
  /* Fonts and design tokens */
}

@layer reset {
  /* Reset and foundational rules */
}

@layer utility {
  /* Utility classes */
}

@layer layout {
  /* Page and component layout */
}
```

### CSS nesting and modern selectors

Nested rules group related component styles together. The stylesheet also uses modern selectors such as `:is()` and `:not()` to express selector logic more clearly.

### Modern responsive and accessibility features

- `100svh` is used for a small-viewport-aware minimum body height.
- Media queries adapt the layout for larger screens.
- `prefers-reduced-motion` respects users who request less motion.
- `text-wrap: pretty` improves paragraph line wrapping.
- `overflow-wrap: break-word` helps prevent long text from overflowing its container.

## Built with

- Semantic HTML5
- Modern CSS
- CSS custom properties
- CSS cascade layers (`@layer`)
- CSS nesting
- CSS logical properties
- Fluid typography and spacing with `clamp()`
- CSS Grid
- Media queries
- Mobile-first responsive workflow
- Modern selectors (`:is()` and `:not()`)
- Accessibility features (`prefers-reduced-motion`)
- Locally hosted fonts: Young Serif and Outfit

No JavaScript framework or external UI library is required.

## Project structure

```text
recipe-page/
├── assets/
│   └── images/
│       ├── fonts/
│       ├── image-omelette.jpeg
│       └── favicon-32x32.png
├── screenshots/
│   ├── desktop-screenshot.jpeg
│   └── mobile-screenshot.jpeg
├── index.html
├── style.css
└── README.md
```



## Getting started

No dependencies or build tools are required.

1. Clone the repository:

   ```bash
   git clone https://github.com/realsinaghadimi/recipe-page.git
   ```

2. Move into the project directory:

   ```bash
   cd recipe-page
   ```

3. Open `index.html` in your browser.

   You can also use the Live Server extension in Visual Studio Code to run the page locally.

## What I learned

- Building a responsive page with semantic HTML and a mobile-first workflow.
- Creating fluid typography and spacing scales with `clamp()`.
- Using CSS logical properties to write direction-aware layout rules.
- Organizing styles with cascade layers.
- Using CSS custom properties as reusable design tokens.
- Applying CSS nesting to keep component styles organized.
- Using modern selectors and viewport units.
- Supporting reduced-motion preferences and improving text wrapping.
- Combining CSS Grid and media queries to adapt the layout across screen sizes.
- Working with locally hosted fonts and semantic HTML tables.

## Continued development

- Continue testing the fluid type and spacing scales across a wider range of viewport sizes.
- Review accessibility, including heading order, image alternative text, color contrast, and table semantics.
- Keep refining CSS architecture, cascade-layer organization, and reusable design tokens.
- Test responsive behavior and logical-property support across browsers.

## Useful resources

- [Frontend Mentor - Recipe Page challenge](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm) - The original challenge brief.
- [MDN - CSS `clamp()`](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) - Documentation for fluid and bounded values.
- [MDN - CSS logical properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values) - A guide to direction-aware sizing and spacing.
- [MDN - CSS cascade layers](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer) - Documentation for organizing the cascade.
- [MDN - CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties) - A reference for reusable CSS variables.
- [MDN - CSS media queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries) - A guide to responsive styling.

## AI collaboration

ChatGPT was used as a supporting tool for reviewing styling.

## Author

- GitHub: [@realsinaghadimi](https://github.com/realsinaghadimi)

## Acknowledgments

- [Frontend Mentor](https://www.frontendmentor.io/) for providing the challenge and design brief.


