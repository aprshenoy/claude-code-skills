# Skill: Debug CSS Specificity and Rule Ordering Conflicts

When a CSS rule has no effect despite being correct, a later rule with equal or higher specificity is winning. This skill finds the conflict and fixes it.

## Step 1: Calculate specificity

```
Specificity = (inline, IDs, classes/attrs/pseudos, elements)

.hamburger              → (0, 0, 1, 0) = 10
.icon-btn               → (0, 0, 1, 0) = 10   ← same score, later rule wins
.site-header .hamburger → (0, 0, 2, 0) = 20   ← wins over any single class
#header .hamburger      → (0, 1, 1, 0) = 110  ← wins over class combos
```

**Rule: equal specificity → last declaration in stylesheet wins.**

## Step 2: Find conflicting rules in browser DevTools

1. Open DevTools → Elements → select the element
2. In Styles panel, look for strikethrough rules (overridden declarations)
3. The winning rule shows un-strikethrough; conflicting rules show ~~crossed out~~

## Step 3: Find rule index in stylesheet (programmatic)

```javascript
// Run in browser console to find which rule index each selector appears at
const sheet = Array.from(document.styleSheets)
  .find(s => s.href && s.href.includes('style.css'));

Array.from(sheet.cssRules).forEach((rule, i) => {
  if (rule.selectorText && rule.selectorText.includes('hamburger')) {
    console.log(i, rule.selectorText, rule.style.display);
  }
});
// If .hamburger appears at index 66 with display:none
// and .icon-btn appears at index 80 with display:inline-flex
// → index 80 wins → hamburger stays visible
```

## Step 4: Fix options

### Option A — Increase specificity (preferred)

```css
/* Before: single class (specificity 10) — can be beaten by later rules */
.hamburger { display: none; }

/* After: two classes (specificity 20) — wins over any single-class rule */
.site-header .hamburger { display: none; }
```

### Option B — Move the rule later in the file

Move your rule to appear AFTER the conflicting rule in the source file. Fragile — breaks if rules are reordered.

### Option C — Use `!important` (last resort)

```css
.hamburger { display: none !important; }
```

Use only in inline emergency overrides (e.g. mu-plugin CSS injection). Avoid in permanent stylesheets — it makes future overrides nearly impossible.

## Common specificity traps

| Pattern | Specificity | Common conflict |
|---------|-------------|-----------------|
| `.btn` | 10 | `.icon-btn` overrides `.btn` if later in file |
| `a:hover` | 11 | `.nav a` (10) before `a:hover` (11) — hover wins |
| `div.wrap` | 11 | Beats `.wrap` (10) even if earlier in file |
| `[type="text"]` | 10 | Same as class — order matters |

## Media query rule ordering

Rules inside `@media` have the same specificity as their base selector. A mobile override inside `@media (max-width: 768px)` won't apply on desktop — don't use specificity to "lock" desktop rules; rely on media query scoping.
