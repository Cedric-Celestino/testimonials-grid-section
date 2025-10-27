# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size (mobile and desktop)
- See consistent spacing, card sizing, and typography across all testimonials

### Screenshot

![Screenshot of Mobile Resolution](./image.png)  
![Screenshot of Desktop Resolution](./image-1.png)

### Links

- **Solution URL:** [https://github.com/Cedric-Celestino/testimonials-grid-section](https://github.com/Cedric-Celestino/testimonials-grid-section)  
- **Live Site URL:** [https://cedric-celestino.github.io/testimonials-grid-section](https://cedric-celestino.github.io/testimonials-grid-section)

## My process

### Built with

- Semantic **HTML5** markup  
- **CSS custom properties**  
- **Flexbox**  
- **CSS Grid**  
- **Mobile-first workflow**  
- **Responsive design techniques**

### What I learned

This project helped me strengthen my understanding of **CSS Grid** and **responsive layouts**. I learned how to organize multiple testimonial cards in a flexible grid system that adjusts smoothly to different screen sizes.

Here’s a snippet from my code that defines the main grid layout:

```css
main {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: repeat(2, 1fr);
  grid-auto-rows: 200px;
  margin: 5rem 7rem;
  gap: 1rem;
}
```

### Continued development

In future projects, I’d like to:

- Explore **CSS Grid areas** to create more complex layouts more efficiently.  
- Improve my **accessibility (a11y)** practices, especially color contrast and heading hierarchy.  
- Experiment with **CSS clamp()** and **fluid typography** for better responsive scaling.  

### Useful resources

- [**MDN Web Docs - CSS Grid Guide**](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout) – Helped me understand grid-template properties in depth.  
- [**Frontend Mentor Community**](https://www.frontendmentor.io/community) – A great place to get design inspiration and feedback.  
- [**CSS Tricks - Complete Guide to Grid**](https://css-tricks.com/snippets/css/complete-guide-grid/) – Helped me fine-tune my layout structure.  

## Author

- **GitHub:** [Cedric-Celestino](https://github.com/Cedric-Celestino)  
- **Frontend Mentor:** [@Cedric-Celestino](https://www.frontendmentor.io/profile/Cedric-Celestino)

## Acknowledgments

Big thanks to **Frontend Mentor** for providing well-designed challenges that help developers like me practice real-world web development skills. I also learned a lot by reviewing other users’ solutions for layout ideas and best practices.
