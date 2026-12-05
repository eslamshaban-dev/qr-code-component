# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H).

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshot

![QR code component](./screenshot.png)

### Links

- Solution URL: [GitHub repo](https://github.com/eslamshaban-dev/qr-code-component)
- Live Site URL: [Live site](https://eslamshaban-dev.github.io/qr-code-component/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Google Fonts (Outfit)

### What I learned

How to make the QR image sit nicely inside the card.
With `width: 100%` the image always fills the card, and `display: block`
removes the small gap browsers add under images:

```css
.qr-code-img {
  display: block;
  width: 100%;
  border-radius: 1rem;
}
```

### Continued development

I want to get more comfortable centering a card on the page,
whatever the screen size:

```css
body {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}
```

### AI Collaboration

I wrote the code myself. I used Claude only to help me get the exact
sizes from the design, and to suggest better ways to write my code
and follow best practices.

## Author

- GitHub - [eslamshaban-dev](https://github.com/eslamshaban-dev)
- LinkedIn - [Eslam Shaban](https://www.linkedin.com/in/eslamshaban-dev)
