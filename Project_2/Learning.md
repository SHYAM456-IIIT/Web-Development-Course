# CSS – Google Fonts

### 1. How to import Google Fonts?
1. Visit https://fonts.google.com/
2. Search for a font (e.g., Poppins).
3. Select the font and view the select fonts on the top right corner.
4. Then click on embedded code.
5. Select the required font weights.
6. Copy the generated `import` code.
7. Paste it inside the HTML `head` section or firstline of   `style.css` .

### 2. What is font-family?

Specifies which font should be used.

```css
body {
    font-family: "Poppins", sans-serif;
}
```

- `"Poppins"` – Preferred font.
- `sans-serif` – Fallback font if Poppins is unavailable.

**Why quotes?** Specific font names can be quoted, especially when they contain spaces. Generic font keywords like `sans-serif` are written without quotes.

### 3. What are font weights?

Font weight controls text thickness.

| Weight | Meaning |
|---|---|
| 300 | Light |
| 400 | Regular |
| 500 | Medium |
| 600 | Semi Bold |
| 700 | Bold |

### 4. How to apply font weights?

Use the `font-weight` property.

```css
h1 {
    font-weight: 600;
}

p {
    font-weight: 300;
}
```

Importing multiple weights only makes them available. CSS decides which one to use.

### 5. What is the default font weight?

The initial CSS value is `normal` (400).

Ordinary text generally uses 400, but headings such as `h1` typically have a browser default of 700.

### 6. Does body apply fonts to all elements?

Yes. Font properties are generally inherited by child elements unless their own CSS rules override them.

**Remember:**
- `font-family` → Which font?
- `font-weight` → How thick?
- `font-style` → Normal or italic?

### While pushing into github from vs ?

| Symbol | Meaning | Explanation |
|---|---|---|
| `U` | Untracked | New file not added to Git |
| `M` | Modified | Existing file has been changed |
| `A` | Added | New file staged for commit |
| `D` | Deleted | File has been deleted |

### How to add boxicons link in html page in the head section ?

1. Go to boxicons website https://v2.boxicons.com/ 
2. On the top right corner we have `usage` tab.
3. Scroll down and navigate to `Usage as a Font` section.
4. We will get a link to copy-paste into HTML head section.
5. copy the link and paste in our html head section.