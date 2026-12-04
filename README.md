# Eatsly – Food Delivery App UI

**Course:** Web Dev I – Lab Assignment 5 (Capstone Responsive Website Project)  
**Theme:** Food Delivery App (Botanical Sage & Editorial Aesthetic)  

## Overview
A responsive, semantic static website for **Eatsly** built using only **HTML5** and **CSS3** (no JavaScript). It features a Botanical Sage & Forest Green color palette, **Playfair Display** and **Plus Jakarta Sans** typography, an interactive pure-CSS category menu with dish photos and prices in Indian Rupees (`₹`), featured restaurants, promotional offers, customer testimonials, an app download & sign-up form, and a responsive footer.

## Sections Implemented
- **Header & Navigation (`<header>`, `<nav>`):** `Eatsly.` monogram crest logo, skip-to-main-content link, internal section links, CSS-only mobile hamburger menu, and Login/Sign Up buttons.
- **Hero Banner (`<section>`):** Gradient sage background, culinary badge, headline, tagline, "Order Now" CTA, featured dish image, and `@keyframes fadeSlideUp` entrance animation.
- **Search Bar (`<form>`):** Overlapping location input, category dropdown, and search button.
- **Browse by Category (`<section>`):** 6 interactive category cards (Pizza, Burgers, Sushi, Indian, Chinese, Desserts) using pure CSS radio tabs to switch dish menus with photos and `₹` prices when clicked.
- **Featured Restaurants (`<section>`, `<article>`):** 4 restaurant cards with photos, cuisine tags, and star ratings.
- **Promo Offers (`<aside>`):** 3 promotional offer cards including free delivery above `₹499`.
- **Customer Testimonials (`<section>`, `<article>`):** 3 customer review cards with circular avatars and 5-star ratings.
- **Get the App & Sign-Up Form (`<section>`, `<form>`):** App store buttons and an accessible deal sign-up form with `<label>`, `required`, and `placeholder` attributes.
- **Footer (`<footer>`):** Cities served (**New Delhi, Agra, Dehradun, Mumbai, Udaipur**), contact links, inline SVG social icons, and copyright.

## Breakpoints & Layout Techniques
- **Layout Techniques:** CSS Flexbox for header, search bar, promo cards, and footer; CSS Grid for hero, categories, category dish menus, featured restaurants, testimonials, and app sections; CSS `:root` variables and relative `rem`/`%` units.
- **Desktop (`> 1024px`):** 6-column categories, 4-column restaurants, 3-column dish menus, promos, and testimonials.
- **Tablet (`<= 1024px`):** 3-column categories, 2-column restaurants and dish menus.
- **Small Tablet / Mobile (`<= 768px`):** Stacked header with CSS hamburger toggle menu and single-column (`1fr`) grids for restaurants, dish menus, promos, and testimonials.
- **Small Mobile (`<= 480px`):** Scaled `14px` root font size and 1-column category cards.

## How to Open & View Locally
1. Open the `Capstone_Project` folder in **VS Code**.
2. Right-click `index.html` and select **Open with Live Server** (or double-click `index.html` to open it in your browser).
3. **Optional GitHub Pages Link:** `https://aditi-code17.github.io/Capstone-Aditi Rajput-lab5/`