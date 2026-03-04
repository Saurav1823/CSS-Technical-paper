# The CSS Box Model


## 1. Introduction

In CSS, each HTML element is rendered as a box. The Box Model determines how the dimensions of these boxes are calculated and how elements interact with each other in a layout. It forms the foundation of visual structure in web pages.

---

## 2. Components of the Box Model

The CSS Box Model consists of four main components:

### 2.1 Content
The innermost part of the box where text, images, or other media are displayed. The width and height properties apply to this area by default.

### 2.2 Padding
The space between the content and the border. Padding increases the internal spacing of an element and affects its total size.

### 2.3 Border
The layer surrounding the padding and content. Borders define the boundary of an element and contribute to its overall dimensions.

### 2.4 Margin
The outermost layer that creates space between elements. Margin does not affect the internal size of the element but controls spacing in the layout.

---

## 3. Dimension Calculation

By default, the total width and height of an element include the content size plus padding and border. This means that adding padding or border increases the overall size of the element unless specified otherwise.

---

## 4. Box-Sizing Property

The box-sizing property controls how width and height are calculated:

- **content-box**: Default behavior where width and height apply only to the content.
- **border-box**: Width and height include content, padding, and border, making layout calculations more predictable.

The border-box model is widely used in modern responsive design because it simplifies layout management.

---


## References

1. W3C. *CSS Basic Box Model Module Level 3*. https://www.w3.org/TR/css-box-3/  
2. MDN Web Docs. *CSS Box Model*. https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Box_Model  
