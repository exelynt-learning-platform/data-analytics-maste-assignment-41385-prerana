
# CSS Notes

## 1. What is CSS?

CSS stands for Cascading Style Sheets. It is used to style HTML elements and improve the appearance of web pages.

## 2. CSS Syntax

CSS consists of a selector and a declaration block.

Example:

```css
h1 {
    color: blue;
    font-size: 30px;
}
```

- Selector: Selects the HTML element.
- Property: Specifies what to change.
- Value: Defines the styling.

## 3. Types of CSS

### Inline CSS

CSS written directly inside an HTML element.

```html
<p style="color: red;">Hello World</p>
```

### Internal CSS

CSS written inside the `<style>` tag in an HTML document.

### External CSS

CSS written in a separate `.css` file and connected using a link tag.

```html
<link rel="stylesheet" href="style.css">
```

## 4. Common CSS Properties

- `color`: Changes text color.
- `background-color`: Changes background color.
- `font-size`: Changes text size.
- `font-family`: Changes font style.
- `text-align`: Aligns text.
- `border`: Adds a border.
- `margin`: Adds space outside an element.
- `padding`: Adds space inside an element.

## 5. Benefits of CSS

1. Makes websites attractive.
2. Controls page layout.
3. Improves readability.
4. Allows consistent styling across multiple pages.


## 6. CSS Selectors

CSS selectors are used to select HTML elements that we want to style.

Common CSS selectors:

1. Element Selector: Selects elements by tag name.
2. Class Selector: Selects elements using a class name.
3. ID Selector: Selects an element using its unique ID.
4. Universal Selector: Selects all HTML elements.

Example:

```css
p {
    color: blue;
}

.heading {
    font-size: 24px;
}

#main-title {
    background-color: yellow;
}

* {
    margin: 0;
}

```

## 7. CSS Box Model

The CSS Box Model explains how space is arranged around an HTML element.

It consists of four parts:

1. Content: The actual text or image inside an element.
2. Padding: Space between content and border.
3. Border: A line surrounding the padding and content.
4. Margin: Space outside the border.

Example:

```css
.box {
    width: 200px;
    padding: 20px;
    border: 2px solid black;
    margin: 15px;
}
```

Benefits of the Box Model:

- Helps control spacing.
- Makes website layouts easier to manage.
- Helps create organized webpage designs.
