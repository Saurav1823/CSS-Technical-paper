
## 1. Introduction

Flexbox and CSS Grid are modern layout systems in CSS used to build responsive and structured web designs. They remove the need for older techniques like floats and complex positioning.

Flexbox is designed for one-dimensional layouts (either row or column), while Grid is designed for two-dimensional layouts (rows and columns together).

---

# 2. Flexbox

## 2.1 What is Flexbox?

Flexbox (Flexible Box Layout) is used to align and distribute space among items inside a container. It works in a single direction — either horizontally (row) or vertically (column).

To activate Flexbox:

```css
.container {
    display: flex;
}
```

---

## 2.2 Important Flexbox Concepts

### 1. Main Axis and Cross Axis

- Main axis → Direction of items (row by default)
- Cross axis → Perpendicular to main axis

By default:

```css
flex-direction: row;
```

Change direction:

```css
flex-direction: column;
```

---

## 2.3 Important Flexbox Properties

### Container Properties

```css
.container {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    gap: 10px;
}
```

- `justify-content` → Aligns items along main axis  
- `align-items` → Aligns items along cross axis  
- `gap` → Space between items  

---

### Item Properties

```css
.item {
    flex: 1;
}
```

- `flex` → Controls how much space item takes  
- `order` → Changes item order  
- `align-self` → Align individual item  

---

## 2.4 Example

```html
<div class="container">
    <div class="item">Box 1</div>
    <div class="item">Box 2</div>
    <div class="item">Box 3</div>
</div>
```

```css
.container {
    display: flex;
    justify-content: space-between;
}
```

---

## 2.5 When to Use Flexbox

- Navigation bars  
- Aligning buttons  
- Small components  
- Centering content  

---

# 3. CSS Grid

## 3.1 What is CSS Grid?

CSS Grid is a two-dimensional layout system. It allows control over both rows and columns at the same time.

To activate Grid:

```css
.container {
    display: grid;
}
```

---

## 3.2 Defining Columns and Rows

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    grid-template-rows: auto;
    gap: 10px;
}
```

- `1fr` → Fraction of available space  
- `gap` → Space between rows and columns  

---

## 3.3 Placing Items in Grid

```css
.item1 {
    grid-column: 1 / 3;
}
```

This makes the item span from column 1 to column 3.

---

## 3.4 Example

```html
<div class="container">
    <div>Header</div>
    <div>Sidebar</div>
    <div>Main</div>
    <div>Footer</div>
</div>
```

```css
.container {
    display: grid;
    grid-template-columns: 200px 1fr;
}
```

---

## 3.5 When to Use Grid

- Full page layouts  
- Complex dashboard layouts  
- Multi-column designs  
- Structured sections  

---


# 5. Conclusion

Flexbox is ideal for aligning elements in a single direction and building small UI components. CSS Grid is better for designing complete page layouts with rows and columns.

Both are powerful tools and are often used together in modern web development.

---

## References

1. Mozilla Developer Network (MDN). "Flexbox." https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout  
2. Mozilla Developer Network (MDN). "CSS Grid." https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout  
3. W3Schools. "CSS Flexbox." https://www.w3schools.com/css/css3_flexbox.asp  
4. W3Schools. "CSS Grid." https://www.w3schools.com/css/css_grid.asp  
