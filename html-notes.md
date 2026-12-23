
# HTML Notes

## 1. What is HTML?

HTML stands for HyperText Markup Language. It is used to create the structure of web pages.

## 2. Basic HTML Structure

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Website</title>
</head>
<body>
    <h1>Welcome to My Website</h1>
    <p>This is my first webpage.</p>
</body>
</html>
```

## 3. Common HTML Tags

- `<h1>` to `<h6>`: Define headings.
- `<p>`: Defines a paragraph.
- `<a>`: Creates a hyperlink.
- `<img>`: Displays an image.
- `<ul>`: Creates an unordered list.
- `<ol>`: Creates an ordered list.
- `<li>`: Defines a list item.
- `<br>`: Inserts a line break.

## 4. HTML Attributes

Attributes provide additional information about HTML elements.

Example:

```html
<a href="https://www.google.com">Visit Google</a>
```

Here, `href` specifies the destination of the link.

## 5. HTML Forms

HTML forms collect information from users.

Example:

```html
<form>
    <label>Name:</label>
    <input type="text">
    <button type="submit">Submit</button>
</form>
```

## 6. Semantic HTML Elements

Semantic HTML elements clearly describe their meaning to browsers and developers.

Common semantic elements:

- `<header>`: Defines the header section of a webpage.
- `<nav>`: Defines navigation links.
- `<main>`: Defines the main content.
- `<section>`: Groups related content.
- `<article>`: Defines independent content.
- `<footer>`: Defines the footer section.

Example:

```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="home.html">Home</a>
</nav>

<main>
    <section>
        <h2>About Us</h2>
        <p>Welcome to our website.</p>
    </section>
</main>

<footer>
    <p>Copyright 2026</p>
</footer>
```

Benefits of Semantic HTML:

1. Makes code easier to understand.
2. Improves accessibility.
3. Helps search engines understand webpage content.
