# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the interface depending on their device's screen size
- See a clean, readable typographic hierarchy across desktop and mobile screens

### Links

- Solution URL: [https://github.com/MAARYOH/RECIPE](https://github.com/MAARYOH/RECIPE)

## My process

### Built with

- Semantic HTML5 markup (`<section>`, `<ol>`, `<ul>`, `<table>`)
- SCSS (modular `@use` partial, nested `@media` queries)
- Flexbox
- Custom local fonts (`Young Serif` & `Outfit` via `@font-face`)
- BEM naming methodology

### What I learned

In this challenge, I practiced structuring a longer content-heavy page using semantic `<section>` elements, styling ordered and unordered lists with custom `::marker` colors and spacing, building a clean nutritional `<table>`, and adapting the layout for smaller screens using nested `@media` queries in SCSS.

```scss
.page-ingredients__list {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding-left: 20px;

  li::marker {
    color: hsl(14, 45%, 36%);
    font-weight: 700;
  }
}
```

```scss
.page {
  box-sizing: border-box;
  max-width: 730px;
  padding: 40px;
  border-radius: 20px;
  background-color: white;

  @media (max-width: 600px) {
    padding: 0;
  }
}
```

### Continued development

In future projects, I want to continue practicing responsive layouts without Figma design files, refining relative units (`rem`/`em`), and keeping my SCSS architecture clean and scalable.

## Author

- Frontend Mentor - [@MAARYOH](https://www.frontendmentor.io/profile/MAARYOH)
- GitHub - [@MAARYOH](https://github.com/MAARYOH)
