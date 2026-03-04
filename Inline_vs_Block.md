# Inline Versus Block Elements in HTML


## 1. Introduction

In web development, HTML elements follow specific layout behaviors by default. These behaviors determine how elements occupy space and interact with other elements. The two fundamental categories are:

- Block-level elements  
- Inline elements  

Their behavior affects alignment, spacing, width, and height control.

---

## 2. Block-Level Elements

Block-level elements occupy the full available width of their parent container by default. They start on a new line and stack vertically.

### Characteristics

- Always begin on a new line  
- Take full width available  
- Width and height can be controlled  
- Margin and padding are fully respected  

### Examples

- `<div>`  
- `<p>`  
- `<h1>` to `<h6>`  
- `<section>`  
- `<article>`  
- `<ul>` and `<ol>`  

Block elements are typically used to structure major sections of a webpage.

---

## 3. Inline Elements

Inline elements do not start on a new line. They only take up as much width as necessary and flow within surrounding content.

### Characteristics

- Do not start on a new line  
- Take only required width  
- Width and height cannot be set effectively (in normal flow)  
- Vertical margins have limited effect  

### Examples

- `<span>`  
- `<a>`  
- `<strong>`  
- `<em>`  
- `<img>`  

Inline elements are commonly used for styling small portions of text or embedding media within text.

---



## References

1. W3C. *HTML Living Standard*. https://html.spec.whatwg.org/  
2. MDN Web Docs. *Block-level elements and Inline elements*. https://developer.mozilla.org/en-US/docs/Web/HTML/Inline_elements  
