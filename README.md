# Personal Portfolio

## Overview
This is a fully responsive personal portfolio website built exclusively using semantic HTML5 and CSS3.

## Layout Technique Justification
I utilized a hybrid approach of **CSS Flexbox** and **CSS Grid** to optimize the structural layout:
*   **Flexbox** is used for one-dimensional layouts where alignment and space distribution are critical, such as centering the main `<nav>` bar, the hero section action buttons, and the social links in the contact section. 
*   **CSS Grid** is leveraged for two-dimensional layouts, specifically in the "About" and "Projects" sections. By using `grid-template-columns: repeat(auto-fit, minmax(350px, 1fr))`, the project cards automatically reflow based on viewport width, minimizing the need for extensive media queries while maintaining a premium aesthetic.

## Design Rationale & Modern Theming
The design language focuses on a modern, clean, and professional appearance without relying on placeholders or auto-generated dummy data. 
*   **Theming**: A custom property (`:root`) color scheme guarantees high WCAG AA contrast. I implemented a modern, subtle gradient background (`linear-gradient(135deg, #f1f5f9 0%, #e2e8f0 100%)`) for the body, paired with solid `#ffffff` alternating sections to create visual depth and a premium feel. The navigation bar utilizes a CSS `backdrop-filter: blur(10px)` for a contemporary glassmorphism effect.
*   **Interactivity & Animation**: To meet the transition/animation requirement, I incorporated a custom `@keyframes fadeUp` animation that smoothly loads each section upon opening the page, using staggered `animation-delay` properties. Navigation links feature an animated underline effect on hover, and project cards utilize a `transform: scale(1.01) translateY(-10px)` hover state paired with an elevated box-shadow to immediately indicate interactivity.

## Known Limitations
*   **Project Count Deviation**: The assignment rubric requests a minimum of 3 project entries. However, to maintain strict accuracy and integrity with my actual portfolio, this submission only includes the 2 major projects currently present on my resume (Nexora and Warehouse Engine).
*   The mobile navigation menu is currently hidden on viewports $\le480px$. Since this assignment prohibits JavaScript, an interactive hamburger menu toggle could not be fully implemented without advanced, non-standard CSS hacks.
