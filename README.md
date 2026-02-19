Frontend Mentor - Testimonial Grid Section

This is a solution to the [Testimonial grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7).

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### Screenshot

**Desktop**
![](./screenshot_desktop.png)

**Mobile**
![](./screenshot_mobile.png)

### Links

- Solution URL: [Frontend Mentor](https://www.frontendmentor.io/solutions/testimonials-grid-section-ys1SDyAGeM)
- Live Site URL: [GitHub Pages](https://s1romy.github.io/fm-testimonials-grid-section/)

## My process

### Built with

- Semantic HTML5 markup
- CSS Grid
- Felxbox
- Mobile-first workflow
- Google Fonts

### What I learned

This was my first junior challenge and I finally switched to mobile-first development. Before this I always started with desktop and struggled to make it work on mobile. Turns out starting simple (mobile) and expanding to desktop with min-width media queries is way easier.
Also learned that CSS Grid explicit placement is sometimes necessary. I spent a while trying to get the card layout right with just span, but eventually had to explicitly set grid-column and grid-row for every card to get the asymmetric layout working properly.
Small thing but — CSS variables shouldn't include the property name inside the value. So --main-font: "Barlow Semi Condensed" not --main-font: font-family: "Barlow Semi Condensed".

### Continued development

I want to get better at CSS Grid so I don't have to manually position every single item. There should be a smarter way to handle complex layouts like this one.
Also want to keep practicing mobile-first workflow until it feels natural — this was my first time and I still had to think hard about the order of things.

## Author

- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/s1romy)
- GitHub - [@yourusername](https://github.com/s1romy)
