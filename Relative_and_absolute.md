# CSS Positioning: Relative and Absolute

## 1. Introduction

CSS positioning controls how elements are placed on a webpage. The `position` property allows developers to change the normal document flow and precisely control element placement. Two commonly used positioning values are **relative** and **absolute**.

---

## 2. Relative Positioning

When an element is set to `position: relative`, it remains in the normal document flow but can be moved from its original position using offset properties such as top, right, bottom, and left.

### Characteristics

- Stays in normal document flow  
- Original space is preserved  
- Can be shifted from its default position  
- Often used as a reference for absolutely positioned child elements  


## 3. Absolute Positioning

When an element is set to `position: absolute`, it is removed from the normal document flow and positioned relative to its nearest positioned ancestor (an ancestor with relative, absolute, or fixed positioning). If no such ancestor exists, it is positioned relative to the document body.

### Characteristics

- Removed from normal document flow  
- Does not reserve original space  
- Positioned relative to nearest positioned ancestor  
- Allows precise placement  


## References

1. W3C. *CSS Positioned Layout Module Level 3*. https://www.w3.org/TR/css-position-3/  
2. MDN Web Docs. *CSS position property*. https://developer.mozilla.org/en-US/docs/Web/CSS/position  
