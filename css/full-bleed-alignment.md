# Skill: Align Full-bleed Section Content with Page .wrap

Full-bleed sections (banners, ad strips) that span edge-to-edge often have content that doesn't line up with the rest of the page because their inner padding differs from the site's `.wrap` padding.

## The pattern

A typical site layout:

```css
.wrap {
  max-width: 1240px;
  margin-inline: auto;
  padding-inline: 24px;   /* ← this is the reference */
}
```

A full-bleed banner:

```css
.leaderboard-ad {
  /* stretch to viewport edge */
  margin-left: calc(50% - 50vw);
  margin-right: calc(50% - 50vw);
}

.leaderboard-ad .lb-inner {
  /* full viewport width background */
}

.lb-content {
  max-width: 1240px;   /* same max-width as .wrap */
  margin: 0 auto;
  padding: 0 32px;     /* ← 32px ≠ 24px → 8px misalignment */
}
```

The text inside the banner starts 8px further right than all other sections.

## The fix

Match the inner content padding to `.wrap`'s `padding-inline`:

```css
.lb-content {
  max-width: 1240px;
  margin: 0 auto;
  padding: 0 24px;  /* ← match .wrap's padding-inline */
}
```

Also fix mobile overrides to match mobile `.wrap` padding:

```css
@media (max-width: 480px) {
  .wrap      { padding-inline: 20px; }  /* mobile .wrap */
  .lb-content { padding: 0 20px; }      /* match it */
}
```

## How to audit all sections at once

```javascript
// Browser console: check left edge X-coordinate of key containers
['wrap', 'lb-content', 'front-page', 'briefing-band'].forEach(cls => {
  const el = document.querySelector('.' + cls);
  if (el) console.log(cls, el.getBoundingClientRect().left);
});
// All should show the same left value on wide screens
```

## Common sources of misalignment

| Container | Symptom | Check |
|-----------|---------|-------|
| Full-bleed ad banner | Text starts further right | `padding` on inner content div |
| Full-screen modal | Content offset from page | `padding` vs `margin` on inner box |
| Sticky header | Content under header | Header height vs `padding-top` on body |
| Grid section with sidebar | Content wider than expected | Grid `gap` not accounted for in child widths |

## The negative-margin full-bleed trick

```css
/* Makes an element span full viewport width regardless of parent's max-width */
.full-bleed {
  margin-left:  calc(50% - 50vw);
  margin-right: calc(50% - 50vw);
  /* Requires parent NOT to have overflow:hidden */
}
```

If the parent has `overflow: hidden` this breaks. Alternative: use `width: 100vw; position: relative; left: 50%; transform: translateX(-50%);`
