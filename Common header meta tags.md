

## 1. Introduction

Meta tags are placed inside the `<head>` section of an HTML document. They provide information about the webpage to browsers and search engines. Meta tags do not appear on the webpage but help control behavior, responsiveness, SEO, and character encoding.

---

## 2. Basic Structure

Meta tags are written inside the `<head>` tag:

```html
<head>
    <meta charset="UTF-8">
</head>
```

---

## 3. Common Header Meta Tags

### 3.1 Character Encoding

```html
<meta charset="UTF-8">
```

Defines the character encoding of the webpage.  
UTF-8 supports most characters and symbols.

---

### 3.2 Viewport (Responsive Design)

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Makes the website responsive on different screen sizes.

---

### 3.3 Page Description

```html
<meta name="description" content="This is a web development tutorial website.">
```

Provides a short description for search engines.

---

### 3.4 Keywords

```html
<meta name="keywords" content="HTML, CSS, Web Development">
```

Specifies keywords related to the webpage.

---

### 3.5 Author

```html
<meta name="author" content="Your Name">
```

Defines the author of the webpage.

---

### 3.6 Refresh or Redirect

```html
<meta http-equiv="refresh" content="5">
```

Refreshes the page after a given number of seconds.

Redirect example:

```html
<meta http-equiv="refresh" content="5; url=https://example.com">
```

---

### 3.7 Compatibility Mode

```html
<meta http-equiv="X-UA-Compatible" content="IE=edge">
```

Ensures proper rendering in older browsers.

---

## 4. Example Head Section

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="CSS learning website">
    <meta name="author" content="Your Name">
    <title>My Website</title>
</head>
```

---


## References

1. Mozilla Developer Network (MDN). "HTML meta element." https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta  
2. W3Schools. "HTML Meta Tags." https://www.w3schools.com/tags/tag_meta.asp  
