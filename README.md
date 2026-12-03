# Wanderlust — Travel Agency Website (Web Dev I Lab Assignment 5 Capstone)

## Project Theme
**Theme 5: Travel Agency Website (`Wanderlust`)**  
A responsive, semantically structured static website built strictly with **HTML5 and CSS3** (zero JavaScript), showcasing curated travel destinations, filterable tour packages, an interactive day-by-day itinerary, traveler reviews, blog articles, and an accessible trip inquiry form.

---

## Sections Implemented
1. **Header & Navigation (`<header>`, `<nav>`):** Sticky Flexbox navigation bar with brand compass SVG logo, internal anchor links (`Destinations`, `Packages`, `How It Works`, `Testimonials`, `Blog`, `Contact`), and a keyboard-accessible `Skip to main content` link.
2. **Hero Banner (`<section class="hero">`):** Full-width scenic alpine backdrop with blue gradient overlay, animated headline (`@keyframes fadeSlideUp`), tagline, and dual call-to-action buttons.
3. **Popular Destinations (`#destinations`):** 4-column CSS Grid of `<article>` destination cards (Maldives, Paris, Bali, New York) with hover lift and image zoom transitions.
4. **Tour Packages (`#packages`):** 3-column CSS Grid featuring *Maldives Escape*, *Paris Discovery*, and *Bali Adventure* with transparent pricing, inclusions, and a **pure CSS radio-button category filter** (`All`, `Beach`, `City`, `Adventure`).
5. **How It Works & Sample Itinerary (`#how-it-works`, `<aside>`):** Ordered 3-step booking flow paired with a 2-column layout combining an interactive HTML5 `<details>`/`<summary>` 6-day itinerary accordion and a semantic `<aside>` highlighting package perks and traveler stats.
6. **Traveler Reviews (`#testimonials`):** 3-column CSS Grid of verified `<article>` testimonials with SVG portraits and star ratings.
7. **Travel Journal / Blog (`#blog`):** 3-column CSS Grid of travel guides with custom illustrated thumbnails.
8. **Trip Inquiry Form (`#contact`):** Accessible HTML5 `<form>` with explicit `<label>` elements, placeholders, `required` validation, destination selector, date/traveler inputs, and newsletter opt-in.
9. **Footer (`<footer>`):** Multi-column footer with quick links, inline SVG social icons (`aria-label` annotated), and copyright notice.

---

## Layout Techniques & Responsive Breakpoints
- **CSS Variables (`:root`):** Centralized design tokens for colors, typography (`Poppins` & `Inter` via Google Fonts), spacing (`rem`), shadows, border radii, and transitions (`all 0.25s ease`).
- **Flexbox:** Used for the header bar, hero action buttons, filter pills, package price meta rows, reviewer rows, and social icon clusters.
- **CSS Grid:** Used for Destinations, Tour Packages, How It Works steps, Itinerary + Aside layout, Testimonials, Blog cards, Contact form layout, and Footer columns.
- **Responsive Breakpoints:**
  - **Desktop (`>= 1024px`):** Full multi-column grids (4-col destinations, 3-col packages/reviews/blog, 2-col itinerary & contact).
  - **Tablet (`769px – 1023px`):** 2-column card grids; stacked itinerary and contact layouts.
  - **Mobile / Small Tablet (`<= 768px`):** All grids collapse to single-column (`1fr`) and header navigation stacks cleanly.
  - **Small Mobile (`<= 480px`):** Adjusted root font size, full-width hero buttons, and tighter padding.

---

## Project Structure
```text
capstone-Shreya-Awasthi-lab5/
├── index.html
├── style.css
├── README.md
└── images/
    ├── hero-banner.svg
    ├── maldives.svg
    ├── paris.svg
    ├── bali.svg
    ├── new-york.svg
    ├── blog-packing.svg
    ├── blog-budget.svg
    ├── blog-hidden-gems.svg
    ├── avatar-1.svg
    ├── avatar-2.svg
    └── avatar-3.svg
```

---

## How to Open & View Locally
1. Clone or download this repository:
   ```bash
   git clone https://github.com/<your-username>/capstone-Shreya-Awasthi-lab5.git
   ```
2. Open the project folder and double-click `index.html` (or launch via VS Code **Live Server**).
3. To verify responsiveness, open Browser DevTools (`F12` -> Toggle Device Toolbar) and inspect at `1280px`, `768px`, and `390px`.

## Optional: Deploying on GitHub Pages
1. Open your GitHub repository -> **Settings** -> **Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
3. Your live site will be available at `https://<your-username>.github.io/capstone-Shreya-Awasthi-lab5/`.
