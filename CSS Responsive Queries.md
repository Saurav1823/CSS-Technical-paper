

## 1. Introduction

CSS Responsive Queries (Media Queries) are used to make web pages responsive. They allow CSS rules to apply only when certain conditions are met, such as screen width, height, or device type.

Media queries help websites adapt to different devices like mobile phones, tablets, and desktops.

---

## 2. What is a Media Query?

A media query uses the `@media` rule to apply styles based on conditions.


---

## 3. Common Example

### Example: Change Background on Small Screens

```css
body {
    background: white;
}

@media (max-width: 600px) {
    body {
        background: lightgray;
    }
}
```

If the screen width is 600px or less, the background changes.

---

## 4. Common Conditions

### 4.1 `max-width`

Applies styles for screens smaller than a given width.

```css
@media (max-width: 768px) {
    .container {
        width: 100%;
    }
}
```

---

### 4.2 `min-width`

Applies styles for screens larger than a given width.

```css
@media (min-width: 1024px) {
    .container {
        width: 80%;
    }
}
```

---

### 4.3 Combining Conditions

```css
@media (min-width: 600px) and (max-width: 900px) {
    body {
        background: lightblue;
    }
}
```

---

## 5. Why Media Queries Are Important

- Make websites mobile-friendly  
- Improve user experience  
- Adjust layouts for different devices  
- Support responsive design  

---


## References

1. Mozilla Developer Network (MDN). "Using Media Queries." https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries  
2. W3Schools. "CSS Media Queries." https://www.w3schools.com/css/css_rwd_mediaqueries.asp  
3. CSS-Tricks. "Media Queries for Standard Devices." https://css-tricks.com/snippets/css/media-queries-for-standard-devices/  
