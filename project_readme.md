# Learners — Responsive Online Learning Platform

**Course:** Web Dev I —  Capstone Project

**Theme:** Online Learning Platform

## Project Overview

**Learners** is a structured, responsive static website built using semantic **HTML5** and **CSS3**. Designed to demonstrate modern layout architecture, visual hierarchy, and accessibility, the platform presents structured learning streams, featured courses with visual filter controls, student testimonials, membership plans, and an academic counselling inquiry form.

## Sections Implemented

1. **Header & Navigation (`<header>`, `<nav>`):**

   * Sticky top navigation bar featuring the **Learners** brand mark, internal section links (*Streams, Courses, Success Stories, Plans, Counselling*), quick action buttons, and an accessible **"Skip to main content"** link.

2. **Hero Banner (`<section>`):**

   * Split-grid hero banner with a cohort highlight badge, value proposition headline, primary and secondary call-to-action buttons, platform statistics, hero imagery, and a custom CSS keyframe entrance animation (`fadeSlideUp`).

3. **Popular Learning Streams (`<section>`, `<article>`):**

   * Four-column CSS Grid showcasing core technical tracks (*Full-Stack & DSA*, *GATE & Core CS*, *Data Science & AI*, and *Cyber Security*).

4. **Featured Courses & Visual Filters (`<section>`, `<aside>`, `<article>`):**

   * Visual filter bar (*Level*, *Medium*, and *Certificate* checkbox) paired with a responsive three-column course card grid displaying course thumbnails, skill badges, instructors, ratings, and pricing.

5. **Student Success Stories (`<section>`, `<article>`):**

   * Three-column testimonial card grid highlighting learner outcomes and career transitions.

6. **Membership Plans (`<section>`, `<article>`):**

   * Three-tier pricing comparison (*Shiksha Free*, *Lakshya Pro*, and *Campus Club*) with visual emphasis on the most popular membership tier.

7. **Academic Counsellor Inquiry Form (`<section>`, `<form>`):**

   * Accessible inquiry form with associated `<label>` elements, descriptive placeholders, stream selection dropdown, and HTML5 `required` validation.

8. **Footer (`<footer>`):**

   * Multi-column footer with platform summary, quick navigation links, inline SVG social icons, and copyright details.

## Layout Techniques & Breakpoints

* **Semantic HTML5:** Uses `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, and `<footer>` for logical document structure and screen-reader accessibility.

* **CSS Architecture:**

  * **CSS Custom Properties (`:root`):** Centralizes color tokens, typography (`Poppins` and `Inter`), spacing scales, border radii, and smooth hover transitions (`transition: all 0.25s ease`).

  * **CSS Flexbox:** Aligns header items, navigation links, hero metrics, filter controls, and card footers.

  * **CSS Grid:** Structures the hero section, learning streams, course cards, testimonials, pricing tiers, contact section, and footer layout.

* **Responsive Breakpoints:**

  * **Desktop (`≥ 1024px`):** Full multi-column grids (4-column streams, 3-column courses/testimonials/pricing, and two-column hero and contact sections).

  * **Tablet (`≤ 1023px`):** Two-column card grids and stacked hero/contact sections.

  * **Mobile (`≤ 768px`):** Stacked header and navigation links with single-column (`1fr`) grids across all content sections.

## Repository File Structure

```
capstone.project/
├── README.md
├── capstone.css
├── capstone.html
├── fsd.jpeg
├── hero image.jpeg
├── linux.jpeg
└── python.jpeg

```

## How to Run & View the Site

### 1. View Locally

1. Clone or download this repository to your computer.

2. Ensure `capstone.html`, `capstone.css`, and all `.jpeg` image files remain in the same root directory.

3. Open `capstone.html` in any modern web browser (Chrome, Edge, Firefox, or Safari).

### 2. Run in GitHub Codespaces / Terminal

1. Open the terminal in the project root directory.

2. Start a local Python HTTP server:

   ```
   python3 -m http.server 8000
   
   ```

3. Open port **8000** in your browser via the **Ports** tab and select `capstone.html`.

### 3. Live Deployment (GitHub Pages)

* Enable GitHub Pages under **Settings → Pages** (`main` branch, `/ (root)` folder) and access the site via:
  `https://shikharswami.github.io/capstone.project/capstone.html`