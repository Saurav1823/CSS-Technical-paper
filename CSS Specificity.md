
## 1. Introduction

CSS Specificity determines which CSS rule is applied when multiple rules target the same element. It is a ranking system used by the browser to decide which style has higher priority.

When two or more selectors apply to the same element, the rule with higher specificity is applied.

---

## 2. Specificity Order

CSS specificity follows this order (from highest to lowest):

1. Inline styles  
2. ID selectors  
3. Class selectors, attribute selectors  
4. Element selectors  

---

## 3. Specificity Value

Specificity is often written in this format:

```
Inline  >  ID  >  Class  >  Element
```

Example values:

- Inline style → 1000  
- ID → 100  
- Class → 10  
- Element → 1  

---

## 4. Examples

### Example 1: Element vs Class

```css
p { color: blue; }
.text { color: red; }
```

```html
<p class="text">Hello</p>
```

Result: Red (class has higher specificity than element).

---

### Example 2: Class vs ID

```css
#title { color: green; }
.text { color: red; }
```

```html
<p id="title" class="text">Hello</p>
```

Result: Green (ID has higher specificity).

---

### Example 3: Inline Style

```html
<p style="color: purple;" id="title">Hello</p>
```

Result: Purple (inline style has highest priority).

---

## 5. Important Rule

If specificity is equal, the rule written later in the CSS file is applied.

---

## 6. Conclusion

CSS Specificity controls which style rule is applied when conflicts occur. Understanding specificity helps avoid unexpected styling issues and improves CSS management.

---

## References

1. Mozilla Developer Network (MDN). "Specificity." https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity  
2. W3Schools. "CSS Specificity." https://www.w3schools.com/css/css_specificity.asp  
3. CSS-Tricks. "Specifics on CSS Specificity." https://css-tricks.com/specifics-on-css-specificity/  
4. World Wide Web Consortium (W3C). "CSS Cascading and Inheritance." https://www.w3.org/TR/css-cascade-3/