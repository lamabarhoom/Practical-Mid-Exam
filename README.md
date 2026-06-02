#  Personal Portfolio Page

A modern, responsive, and highly polished personal portfolio website built as part of the Web Development Course practical assessment. This project showcases a clean layout, semantic HTML5 structure, and advanced CSS techniques taught in **Week 5** (Flexbox and CSS Grid).

---

##  Live Demo
> **Note:** If you have enabled GitHub Pages, you can paste your live link here:
> [ View Live Portfolio](https://lamabarhoom.github.io/Practical-Mid-Exam/) *(Replace with your actual link)*

---

##  Features & Technical Implementation

This portfolio project layout satisfies all technical criteria and focuses on modern front-end design standards:

### 1.  Layout & Architecture (Week 5 Techniques)
* **Flexbox Navigation:** The `.page-header` utilizes `display: flex` with `justify-content: space-between` and `align-items: center` to cleanly distribute the logo and navigation links with a precise `gap`.
* **CSS Grid Workspace:** The `.projects-grid` implements a robust responsive grid system using `grid-template-columns: repeat(3, 1fr)` and a `gap: 2rem` to arrange exactly three product/skill cards side by side.
* **Flexbox Contact Layout:** The `.contact-links` container uses horizontal flex alignment to display professional contact channels.

### 2.  Professional CSS Units
* **`rem` Units:** Applied consistently across the sheet for typography (`font-size`) and structural spacing (`padding`, `margin`) to maintain accessibility and scalability.
* **Fluid Widths:** Used percentage (`%`) for responsive container boundaries ensuring flexibility across screen sizes.
* **`px` Constraints:** Kept strictly for minor structural offsets and crisp 1px borders.

### 3.  Personal Identity & Creative Details
* **Color Palette:** Built with a custom, high-contrast dark mode identity utilizing a Deep Navy background (`#0f172a`), Tech Cyan (`#06b6d4`), and Amethyst Purple (`#a855f7`) gradients.
* **Card Hover Effects:** Uses dynamic `transform: translateY(-10px)` and rich `box-shadow` configurations to give depth on mouse hover.
* **Featured Card Layout:** The middle card (`SmartCare Systems`) includes an explicit `.featured` visual ribbon to stand out.
* **Interactive Menu:** Navigation links feature an animated underline slide effect built using CSS pseudo-elements (`::after`).

---

##  Technologies Used

* **HTML5** - Semantic structure (`<header>`, `<nav>`, `<section>`, `<article>`, `<footer>`).
* **CSS3** - Custom Properties (Variables), Flexbox, CSS Grid, Media Queries, and Animations.
* **Git & GitHub** - Version control and deployment.

---

##  Project Structure

```text
├── index.html      # Main combined HTML and styled CSS document
└── README.md       # Project documentation (This file)
