# FAQ-accordion
# Frontend Mentor - FAQ accordion solution

This is a solution to the [FAQ accordion challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/faq-accordion-wyfFdeBwBz). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)


## Overview

### The challenge

Users should be able to:

- Hide/Show the answer to a question when the question is clicked
- Navigate the questions and hide/show answers using keyboard navigation alone
- View the optimal layout for the interface depending on their device's screen size
- See hover and focus states for all interactive elements on the page

### Screenshot

![]url(![alt text](2025-09-11_19-36-56.png))

![]url(![alt text](2025-09-11_19-37-48.png))


### Links

- Solution URL:(https://github.com/lounis888/FAQ-accordion)
- Live Site URL:(https://lounis888.github.io/FAQ-accordion/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow


### What I learned

i have leaned to add buttons
```html
<div class="accordion-header" onclick="toggleAccordion(this)">
  <span>Can I use Frontend Mentor projects in my portfolio?</span>
  <div class="accordion-icon plus"></div>
```
i have learned some Javascript

```javascript
<script>
  function toggleAccordion(element) {
      // Get the content and icon elements
        const content = element.nextElementSibling;
        const icon = element.querySelector('.accordion-icon');
            
       // Toggle active class on content
        content.classList.toggle('active');
            
      // Toggle between plus and minus icons
      if (content.classList.contains('active')) {
          icon.classList.remove('plus');
          icon.classList.add('minus');
      } else {
          icon.classList.remove('minus');
          icon.classList.add('plus');
      }
    }
  </script>
```

## Author

- Frontend Mentor - [@lounis888](https://www.frontendmentor.io/profile/lounis888)

[def]: 2025-09-11_19-37-48.png
[def2]: ![active.state](2025-09-11_19-36-56.png)
