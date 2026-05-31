# Skill: Left-align Article Heading and Body in CSS Grid Layout

A common misalignment in news/blog article layouts: the article title starts at a different X-coordinate than the body text. Usually caused by `margin: 0 auto` on the body column inside a CSS grid.

## How the bug happens

```css
/* Article layout: two columns — main content + sidebar */
.art-layout {
  display: grid;
  grid-template-columns: 1fr 300px;
  gap: 48px;
}

/* Body content: centered within the 1fr column */
.art-body {
  max-width: 740px;
  margin: 0 auto;   /* ← creates auto left margin inside the column */
}

/* Article header: outside the grid, spans full .wrap width */
.art-head-inner {
  max-width: none;
  margin: 0;        /* ← starts at left edge of .wrap */
}
```

On a 1200px page with a 300px sidebar and 48px gap, the `.art-body` column is 852px wide. With `margin: 0 auto`, the body gets `(852 - 740) / 2 = 56px` of auto left margin. The heading starts at 0px; the body text starts at 56px. **Visible misalignment.**

## The fix

Remove `margin: 0 auto` from the body — let it left-align in its grid column:

```css
.art-body {
  max-width: 740px;
  margin: 0;        /* was: margin: 0 auto */
  width: 100%;
}
```

Now both heading and body start at the left edge of their respective containers, which share the same `.wrap` left boundary.

## Also fix the heading if it's too wide

If the heading spans wider than the body (e.g., full `.wrap` width when body is 740px), constrain it:

```css
/* Option A: match the body's max-width so they're visually aligned */
.art-head-inner {
  max-width: 740px;
  margin: 0;
}

/* Option B: let heading be full width (newspaper style) — both start at left edge */
.art-head-inner {
  max-width: none;
  margin: 0;
}
```

Option B works if both heading and body are left-aligned (no auto margin). Option A works if you want the heading to stay within the same visual column as the body text.

## Audit with browser console

```javascript
// Check if heading and body share the same left X
const heading = document.querySelector('.art-head-inner');
const body    = document.querySelector('.art-body');
console.log('Heading left:', heading?.getBoundingClientRect().left);
console.log('Body left:',    body?.getBoundingClientRect().left);
// These should match
```

## Related: sidebar affects body column width

When the sidebar is hidden on mobile, the `1fr` column becomes 100% width. If `max-width: 740px; margin: 0 auto` is still set, the body text will be centered on mobile — which may or may not be desired. To always left-align:

```css
.art-body { margin: 0; }

/* Only center on very wide viewports where centering makes sense */
@media (min-width: 1400px) {
  .art-body { margin: 0 auto; }
}
```
