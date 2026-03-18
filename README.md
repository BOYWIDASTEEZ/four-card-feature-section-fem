# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
- [The challenge](#the-challenge)
- [Links](#links)
- [My process](#my-process)
- [Built with](#built-with)
- [What I learned](#what-i-learned)
- [Continued development](#continued-development)
- [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the recipe page on both desktop and mobile screens.
- Read the content clearly with distinct sections for preparation, ingredients, instructions, and nutrition.

### Links

- Solution URL: ('https://github.com/BOYWIDASTEEZ/four-card-feature-section-fem.git')
- Live Site URL: ('https://four-card-feature-section-git-7a86d8-martins-projects-87846697.vercel.app/)')

## My process

I started by building the HTML structure first so I could clearly separate the page heading, intro text, and the four feature cards. Once the content was in place, I moved to CSS and focused on spacing, typography, and card styling to make the layout feel close to the design.

For the desktop layout, I used CSS Grid because this design is more complex than a simple row or column. Grid made it possible to place the Supervisor and Calculator cards on the sides while stacking the Team Builder and Karma cards in the center. I also used `position: relative` on each card so the icon could be placed neatly in the bottom-right corner with absolute positioning.

After the desktop version looked right, I added a media query to switch the grid to a single-column layout on smaller screens. This helped keep the content readable and made the design work better on mobile devices.

### Built with

- Semantic HTML5 markup
- CSS
- Flexbox
- CSS Grid
- Responsive design with media queries

### What I learned

This project helped me understand how useful CSS Grid is for layouts that are not just simple rows or columns. I also practiced making a design responsive by changing the grid layout into a single-column layout on smaller screens.

Another thing I learned was how `position: relative` and `position: absolute` can work together to place the icons neatly inside each card.

```html
<div class="supervisor card">
  <h3>Supervisor</h3>
  <p>Monitors activity to identify project roadblocks</p>
  <div class="grid-icon">
    <img src="images/icon-supervisor.svg" alt="Supervisor" />
  </div>
</div>
```

## Continued development

In future projects, I want to keep improving my confidence with CSS Grid and responsive layouts. I also want to work on making my spacing more consistent and writing cleaner CSS with classes that are easier to manage.

### Useful resource

- [Google Fonts](https://fonts.google.com/) - Used to load Poppins font

## Author

- Frontend Mentor - [@BOYWIDASTEEZ](https://www.frontendmentor.io/profile/BOYWIDASTEEZ)
