## 🌙 Dark Mode in Tailwind v4

In v4, dark mode is configured entirely in CSS — no `tailwind.config.js` needed.

### Strategies
| Strategy | How to enable |
|---|---|
| Media query (default) | No config needed |
| Class-based `.dark` | `@variant dark (&:where(.dark, .dark *))` |
| Custom selector | `@variant dark (&:where([data-theme="dark"], ...))` |
| Custom color tokens | `@theme` + override in `@layer base` |

### Class-based dark mode

Use `@variant` in your CSS file to switch from media query to `.dark` class:

```css
@import "tailwindcss";

@variant dark (&:where(.dark, .dark *));
```

Toggle it by adding/removing `.dark` on ``:

```html

  
    ...
  

```