# Design System

## Principles

## Foundations

### Tipography

- Font
    - Family: [Monserrat](https://fonts.google.com/specimen/Montserrat)
    - Size: `14px`
    - Light: 300
    - Regular: 400
    - Medium: 500
    - Bold: 700
    - Weight: Regular (400)
    - Line height: `1.5em`
    - Letter spacing: `0.00938em`

- Titles

    - H1
        - Size: `6rem`
        - Letter Spacing: `-0.00833em`
        - Line height: `1.167px`
        - Weight: 300

    - H2
        - Size: `3.75rem`
        - Letter Spacing: `-0.00833em`
        - Line height: `1.2px`
        - Weight: 300

    - H3
        - Size: `3rem`
        - Letter Spacing: `0em`
        - Line height: `1.167px`
        - Weight: 400

- Buttons
    - Weight: Medium (500)
    - Size: `0.875rem`
    - Line height: `1.75px`
    - Letter Spacing: `0.02857em`
    - Text Transform: Uppercase


### Colors

- **Primary**
    - Light: ![#516069](https://placehold.it/15/516069/000000?text=+) `#516069`
    - Main: ![#263944](https://placehold.it/15/263944/000000?text=+) `#263944`
    - Dark: ![#1a272f](https://placehold.it/15/1a272f/000000?text=+) `#1a272f`
    - Text: ![#ffffff](https://placehold.it/15/ffffff/000000?text=+) `#ffffff`

- **Secondary**
    - Light: ![#579d81](https://placehold.it/15/579d81/000000?text=+) `#579d81`
    - Main: ![#2E8562](https://placehold.it/15/2E8562/000000?text=+) `#2E8562`
    - Dark: ![#205d44](https://placehold.it/15/205d44/000000?text=+) `#205d44`
    - Text: ![#ffffff](https://placehold.it/15/ffffff/000000?text=+) `#ffffff`

- **Booleans**
    - Error: ![#f44336](https://placehold.it/15/f44336/000000?text=+) `#f44336`
    - Error Text: ![#ffffff](https://placehold.it/15/ffffff/000000?text=+) `#ffffff`
    - Warning: ![#ff9800](https://placehold.it/15/ff9800/000000?text=+) `#ff9800`
    - Warning Text: ![#111111](https://placehold.it/15/111111/000000?text=+) `#111111`
    - Success: ![#4caf50](https://placehold.it/15/4caf50/000000?text=+) `#4caf50`
    - Success Text: ![#111111](https://placehold.it/15/111111/000000?text=+) `#111111`

- **Backgrounds**
    - Default: ![#fafafa](https://placehold.it/15/fafafa/000000?text=+) `#fafafa`
    - Card: ![#ffffff](https://placehold.it/15/ffffff/000000?text=+) `#ffffff`

### Spacing

**Space Unit**: `8px`

**Border Radius**: Space Unit / 2

The margins and paddings of the components will be represented with the space unit.

Example:

```
1 unit: 8px
2 units: 16px
3 units: 24px
```

#### Icon System

[Feather Icons](https://feathericons.com/) are a good option. Also Svelte have a [library](https://www.npmjs.com/package/svelte-feather-icons) where we can get them easily.

You can watch an example of the icons [here](https://feathericons.com/)

- Size: `1.5em`
- Stroke width: `2px`

### Animations

[Animate.css](https://daneden.github.io/animate.css/) is a good option of reference we could use.

### Breakpoints

- xs: `0px`
- sm: `600px`
- md: `960px`
- lg: `1280px`
- xl: `1920px`

## Components