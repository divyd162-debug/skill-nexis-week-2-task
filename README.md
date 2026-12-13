# Skill Nexis Internship – Week 2: CSS Styling & Interactive Image Gallery

## 1. Project Description

This project is the complete implementation of the **Skill Nexis Web Development Internship – Week 2** assignment (`WEEK 2.pdf` and `practice set.pdf`). It combines **ALL four CSS Practice Questions** with **Assignment 1: Interactive Image Gallery** inside a clean, responsive showcase built strictly with foundational web technologies.

## 2. Technologies Used

- **HTML5** — Semantic page structure (`<header>`, `<nav>`, `<main>`, `<section>`, `<figure>`, `<figcaption>`, `<article>`, `<footer>`) and accessible ARIA attributes.
- **CSS3** — External (`style.css`), Internal (`<style>` in `<head>`), and Inline (`style="..."`) styling, CSS custom properties, Flexbox, CSS Grid, media queries, transitions, and focus states.
- **Vanilla JavaScript (ES6)** — DOM selection, event listeners, modal state management, keyboard navigation, and mobile menu toggling (`script.js`).

> No external UI frameworks (React, Bootstrap, Tailwind CSS, jQuery) were used.

## 3. Features Implemented

- **Sticky Navigation Bar**: Responsive header with animated link underlines and a collapsible mobile menu toggle.
- **Hero Section**: Introduces the Week 2 assignment, includes an inline CSS badge example, and provides smooth action buttons.
- **Interactive 8-Image Gallery & Lightbox** (`#gallery`):
  - Displays 8 local photographs (`assets/images/gallery-01.jpg` to `gallery-08.jpg`) in a consistent `4:3` aspect-ratio grid with `object-fit: cover`.
  - Smooth hover lift, zoom (`scale(1.08)`), and overlay reveal animations.
  - Clicking any card opens a centered lightbox modal with the enlarged image, title, caption, and `X / 8` counter.
  - Supports closing via the `×` button, clicking outside the image card/controls, or pressing `Escape`.
  - Supports Previous/Next buttons and `ArrowLeft` / `ArrowRight` keyboard navigation.
- **CSS Practice Question 1 (`#css-q1`)**: Soft slate background color (`#f2f5fb`), custom web fonts (`Space Grotesk` headings, `Plus Jakarta Sans` body text), color swatches, External/Internal/Inline CSS examples, and a visual CSS Box Model diagram (`margin`, `border`, `padding`, `content`).
- **CSS Practice Question 2 (`#css-q2`)**: Dedicated `380px` tall Flexbox showcase stage centering its card horizontally (`justify-content: center`) and vertically (`align-items: center`).
- **CSS Practice Question 3 (`#css-q3`)**: Responsive 3-column CSS Grid (`repeat(3, 1fr)`) with `1.5rem` gaps that adapts via media queries to 2 columns on tablet (`<= 992px`) and 1 column on mobile (`<= 600px`).
- **CSS Practice Question 4 (`#css-q4`)**: Interactive buttons and links featuring smooth CSS `transition` animations, distinct `:hover` states, `cursor: pointer`, and `:focus-visible` keyboard focus outlines.

## 4. How the Interactive Image Gallery Works

1. `script.js` queries all `.gallery-trigger` buttons inside `#gallery-grid` on `DOMContentLoaded` and builds an array of image metadata (`src`, `alt`, `title`, `subtitle`).
2. Clicking any image card calls `openLightbox(index, triggerElement)`, which updates `#lightbox-image`, `#lightbox-title`, `#lightbox-caption`, and `#lightbox-counter`, sets `aria-hidden="false"` on `#lightbox`, locks body scrolling, and moves keyboard focus to `#lightbox-close`.
3. Clicking `#lightbox-prev` or `#lightbox-next` (or pressing `ArrowLeft` / `ArrowRight`) invokes `renderLightboxItem()` with modular wrap-around indexing across all 8 images.
4. Clicking `#lightbox-close`, clicking the dark backdrop outside `.lightbox-figure` and `.lightbox-nav`, or pressing `Escape` calls `closeLightbox()`, restores page scrolling, and returns focus to the triggering card.

## 5. How Flexbox and CSS Grid Are Used

- **Flexbox**:
  - `.nav-container` aligns the brand logo and navigation links horizontally with `justify-content: space-between` and `align-items: center`.
  - `.flex-demo-stage` (`min-height: 380px`) uses `display: flex`, `justify-content: center`, and `align-items: center` to visibly center `.flex-demo-card` both horizontally and vertically.
  - `.lightbox-stage`, `.lightbox-meta`, `.swatch-row`, `.button-demo-row`, and `.footer-inner` use Flexbox for clean alignment and wrapping.
- **CSS Grid**:
  - `.gallery-grid` uses CSS Grid (`repeat(4, 1fr)` on desktop, `repeat(2, 1fr)` on tablet, `1fr` on mobile) with `gap: 1.5rem`.
  - `.grid-demo` implements Practice Question 3 with `grid-template-columns: repeat(3, 1fr)` on desktop, switching to `repeat(2, 1fr)` at `@media (max-width: 992px)` and `1fr` at `@media (max-width: 600px)`.

## 6. CSS Concepts Demonstrated

- **Inline CSS**: Applied via the `style="..."` attribute on the `.hero-badge` and inline method pill in `index.html`.
- **Internal CSS**: Defined in the `<style>` block inside `<head>` of `index.html` styling `.internal-css-callout`.
- **External CSS**: Defined in `style.css` and linked via `<link rel="stylesheet" href="style.css" />`.
- **CSS Selectors**: Universal (`*`), element (`body`, `h1`, `img`), class (`.gallery-card`), ID (`#lightbox`), descendant (`.nav-links a`), child (`.grid-card > h3`), attribute (`#lightbox[aria-hidden="false"]`), pseudo-classes (`:hover`, `:focus-visible`, `:nth-child(even)`), and pseudo-elements (`::before`, `::after`).
- **Colors & Fonts**: CSS variables (`:root`), custom Google Fonts (`Space Grotesk`, `Plus Jakarta Sans`, `JetBrains Mono`).
- **Box Model**: `box-sizing: border-box`, margins, borders, padding, and controlled sizing demonstrated across cards and the visual `.box-model-diagram`.

## 7. Running the Project Locally

1. Navigate to the `week 2` directory:
   ```bash
   cd "week 2"
   ```
2. Start a simple static server (or open `index.html` directly in your browser):
   ```bash
   python3 -m http.server 8000
   ```
3. Open `http://localhost:8000` in your browser.

## 8. Week 2 Assignment Checklist

| Requirement | Status | Implementation Location |
| --- | --- | --- |
| **JS Assignment 1**: 8 images in organized grid | Complete | `index.html` (`#gallery-grid`), `style.css` (`.gallery-grid`) |
| Consistent 4:3 aspect ratio & proper cropping | Complete | `style.css` (`.gallery-image-wrap`, `.gallery-img`) |
| Image hover animations (lift & zoom) | Complete | `style.css` (`.gallery-card:hover`, `.gallery-img`) |
| Captions/titles on every gallery image | Complete | `index.html` (`.gallery-caption`) |
| Centered lightbox modal on click | Complete | `index.html` (`#lightbox`), `script.js` (`openLightbox`) |
| Close button, outside click & `Escape` key | Complete | `script.js` (`closeLightbox`, backdrop & `keydown` listeners) |
| Previous & Next navigation + caption display | Complete | `script.js` (`showPreviousImage`, `showNextImage`, `renderLightboxItem`) |
| Responsive lightbox on mobile & desktop | Complete | `style.css` (`@media (max-width: 600px)`) |
| **Digital Clock / Countdown Timer excluded** | Complete | Not implemented (ANY-ONE rule followed) |
| **CSS Q1**: Background color, custom fonts, selectors & box model | Complete | `style.css`, `index.html` (`#css-q1`) |
| **CSS Q2**: Flexbox horizontal & vertical centering | Complete | `style.css` (`.flex-demo-stage`), `index.html` (`#css-q2`) |
| **CSS Q3**: Responsive 3-col -> 2-col -> 1-col CSS Grid | Complete | `style.css` (`.grid-demo` + `@media`), `index.html` (`#css-q3`) |
| **CSS Q4**: Hover effects, transitions, cursor & focus states | Complete | `style.css` (`.btn`, `.demo-link`, `:focus-visible`), `index.html` (`#css-q4`) |
| Inline, Internal & External CSS examples | Complete | `index.html` (`style="..."`, `<style>`), `style.css` |
