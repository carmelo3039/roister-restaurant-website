# Roister - Fast Food Restaurant Website

## Overview
A modern fast food restaurant website with a dark theme, featuring a comprehensive menu system, chef profiles, photo gallery, and all interactive elements based on a premium ThemeForest template design.

## Project Structure
```
/
├── index.html      # Main HTML file with all sections
├── styles.css      # Complete CSS with custom variables and responsive design
├── script.js       # JavaScript for all interactive functionality
└── replit.md       # Project documentation
```

## CSS Variables Used
```css
:root {
  --heading-font: 'Jost', sans-serif;
  --body-font: 'Jost', sans-serif;
  --cursive-font: 'Nothing You Could Do', cursive;
  --primary-color: #f39c12;
  --text-color: #ffffff;
  --dark-color: #000000;
  --bg-dark-1: #0a0a0a;
  --bg-dark-2: #141414;
  --bg-dark-3: #1a1a1a;
  --border-color: #2a2a2a;
  --transition: all 0.4s ease;
}
```

## Features Implemented

### Sections
1. **Header** - Fixed navigation with logo, menu links, cart button, and order CTA
2. **Hero** - Full-height section with rotating food plate image and floating decorative elements
3. **Quality/About** - Image grid with restaurant interior and quality messaging
4. **Promo** - 45% off promotional banner with steak imagery
5. **Menu Grid** - Best seller dishes with ratings, prices, and add-to-cart functionality
6. **Restaurant Gallery** - Interior photos with overlay text and quote card
7. **Chefs Section** - Master chef profiles with social links
8. **FAQ** - Accordion-style frequently asked questions
9. **Marquee** - Scrolling text animation (FRESH_PIZZA, ITALIAN_PASTA, etc.)
10. **Chef Expertise** - Alternative chefs section with stats
11. **Photo Gallery** - Grid layout with lightbox modal
12. **Newsletter** - Email subscription form
13. **App Download** - Mobile app promotion with store buttons
14. **Footer** - Contact info, quick links, and social media

### Interactive Features
- Smooth scroll navigation
- Header scroll effect (background opacity)
- Mobile responsive menu
- FAQ accordion toggle
- Add to cart with visual feedback
- Gallery lightbox modal
- Intersection Observer animations (fade-in on scroll)
- Active navigation state based on scroll position

### Responsive Design
- Desktop (1400px+): Full grid layouts
- Tablet (992px): Adjusted grids, mobile menu
- Mobile (768px): Single column layouts, stacked elements
- Small Mobile (576px): Optimized spacing and typography

## How to Run
The website is served using Python's built-in HTTP server:
```bash
python -m http.server 5000 --bind 0.0.0.0
```

## External Dependencies
- Google Fonts: Jost, Nothing You Could Do
- Font Awesome 6.4.0 (icons via CDN)
- Unsplash (stock images via direct URLs)

## Recent Changes
- 2025-11-27: Initial creation of complete website based on template design
