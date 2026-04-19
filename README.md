# Mobile App Screens Demo Interface

## This is a screenshot gallery — a single, self-contained HTML file ready to drop into your codebase.

**What's inside:**

- **Horizontal carousel** with smooth CSS transform sliding, showing 4 cards on desktop → 3 on tablet → 2 on mobile
- **Phone frame mockups** with a notch detail — each card renders a real screenshot or a gradient placeholder
- **Navigation** via `‹ ›` buttons, clickable dots, keyboard arrow keys, and touch swipe
- **Click-to-expand modal** with its own `‹ Prev / Next ›` navigation and `Escape` to close
- **Warm minimalist aesthetic** — Playfair Display + DM Sans, a sandy off-white palette, and subtle noise texture

**To plug in your real screenshots**, find the `screenshots` array in the `<script>` block and add an `image` property:

```js
{
  name: 'Home',
  desc: 'Personalised feed and quick actions',
  image: './assets/screens/home.png',   // ← your path here
},
```

If `image` is present it uses that; otherwise it falls back to the gradient placeholder — so you can replace them one by one as you go.

Now I have a clear picture. I'll add the GitHub button in the header and a footer with LinkedIn + personal website links.Done! Here's what was added:

**GitHub button** — sits right below the subtitle in the header, dark pill-shaped with the GitHub mark icon. Just replace the `href`:
```html
href="https://github.com/YOUR_USERNAME/YOUR_REPO"
```

**Footer section** at the bottom with two buttons:
- **LinkedIn** — blue branded button with the LinkedIn logo
- **Portfolio** — clean outlined button with a globe icon

To personalise, find these three placeholders in the HTML and swap them out:
```html
href="https://linkedin.com/in/YOUR_PROFILE"
href="https://yourwebsite.com"
Your Name
```