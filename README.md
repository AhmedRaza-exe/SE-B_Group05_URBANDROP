# URBANDROPS

**A dark, industrial-style streetwear shop where every product drops in a limited run of just 100 pieces.**

This is our group project for Introduction to Information and Communication Technologies (Fall 2026), Assignment 3 + Project.
Section SE-B, Group 05.

## Theme

Theme #2: Streetwear clothing brand (E-commerce)

## Links

- **Live website:** https://ahmedraza-exe.github.io/SE-B_Group05_URBANDROP/index.html
- **Google Form (user feedback):** https://docs.google.com/forms/d/1yMH37CWjWEZ7dv-AphdiR105oLn3xxU2cN4f6uLYFU0/edit#responses
- **GitHub repository:** https://github.com/AhmedRaza-exe/SE-B_Group05_URBANDROP

## What is URBANDROPS?

URBANDROPS is an online store for streetwear. Each item is released as a "drop" with only 100 pieces available, so once it's gone, it's gone. On the site you can browse men's and women's clothing, save items to a wishlist, add things to your cart, check out, find our stores, track your order, and get help if you're stuck.

## Who Built Which Pages

Each member built exactly 3 pages. The header, navigation bar and footer are shared by all pages.

| Member | Roll No | Pages |
|--------|---------|-------|
| Ahmed Raza | 26I-3079 | Home (`index.html`), About Us (`pages/about.html`), Outfit Lookbook (`pages/lookbook.html`) |
| Mansoor | [ROLL NO] | Men's Apparel (`pages/mens-catalog.html`), Women's Apparel (`pages/womens-catalog.html`), Product Details (`pages/product-detail.html`) |
| Sadiqa | 26I-3080 | Cart & Checkout (`pages/cart-checkout.html`), Wishlist (`pages/wishlist.html`), User Profile (`pages/user-profile.html`) |
| Maheen | [ROLL NO] | Store Locator (`pages/store-locator.html`), Upcoming Drops (`pages/limited-drops.html`), Order Tracker (`pages/order-tracking.html`) |
| Dua | 26I-3082 | Contact Support (`pages/contact-support.html`), FAQ (`pages/faq.html`), Size Guide & Calculator (`pages/size-guide.html`) |

## Features

Every member has at least one feature from each of the 6 categories:
Data & Display, Forms & Input, State & Memory, Interaction, Logic & Calculation, and Responsive & Accessible.

| Feature | Category | Page | Member |
|---------|----------|------|--------|
| Trending products shown from a JavaScript array | Data & Display | `index.html` | Ahmed Raza |
| Newsletter sign-up form that checks your email | Forms & Input | `index.html` | Ahmed Raza |
| Cart count in the header that stays after reload (localStorage) | State & Memory | Shared Header | Ahmed Raza |
| Pop-up that breaks down each item in an outfit | Interaction | `pages/lookbook.html` | Ahmed Raza |
| Outfit total with bundle discount | Logic & Calculation | `pages/lookbook.html` | Ahmed Raza |
| Mobile menu (hamburger) and light/dark mode that is remembered | Responsive & Accessible | Shared Navbar | Ahmed Raza |
| Product grid with category filter | Data & Display | `pages/mens-catalog.html` | Mansoor |
| Price slider and size filter | Forms & Input | `pages/mens-catalog.html` | Mansoor |
| Recently viewed products list that is saved | State & Memory | `pages/product-detail.html` | Mansoor |
| Image gallery with thumbnails and zoom | Interaction | `pages/product-detail.html` | Mansoor |
| Stock counter with low-stock warning | Logic & Calculation | `pages/product-detail.html` | Mansoor |
| High-contrast mode and clear keyboard focus outlines | Responsive & Accessible | `pages/womens-catalog.html` | Mansoor |
| Cart items table and order summary | Data & Display | `pages/cart-checkout.html` | Sadiqa |
| Shipping address and card payment form with checks | Forms & Input | `pages/cart-checkout.html` | Sadiqa |
| Cart and wishlist saved across pages (localStorage) | State & Memory | `pages/wishlist.html` | Sadiqa |
| Pop-up message when an item moves from wishlist to cart | Interaction | `pages/wishlist.html` | Sadiqa |
| Promo code (URBAN10) and shipping cost calculator | Logic & Calculation | `pages/cart-checkout.html` | Sadiqa |
| Clear form error messages and ARIA focus handling | Responsive & Accessible | `pages/user-profile.html` | Sadiqa |
| Store list with map cards | Data & Display | `pages/store-locator.html` | Maheen |
| City search and distance filter | Forms & Input | `pages/store-locator.html` | Maheen |
| Live countdown to the next drop and saved drops | State & Memory | `pages/limited-drops.html` | Maheen |
| Animated order status steps | Interaction | `pages/order-tracking.html` | Maheen |
| Delivery date estimate and tracking progress | Logic & Calculation | `pages/order-tracking.html` | Maheen |
| ARIA landmarks and layouts that fit mobile screens | Responsive & Accessible | `pages/store-locator.html` | Maheen |
| FAQ accordion with category search | Data & Display | `pages/faq.html` | Dua |
| Support ticket form with input masking | Forms & Input | `pages/contact-support.html` | Dua |
| Support ticket history that is saved (localStorage) | State & Memory | `pages/contact-support.html` | Dua |
| Size recommendation pop-up | Interaction | `pages/size-guide.html` | Dua |
| cm to inches converter | Logic & Calculation | `pages/size-guide.html` | Dua |
| Collapsible accordions on mobile and high-contrast text | Responsive & Accessible | `pages/faq.html` | Dua |

## Who Did What

| Name | Roll No | Pages Built | Features Built |
|------|---------|-------------|----------------|
| Ahmed Raza | 26I-3079 | Home, About Us, Outfit Lookbook | Trending grid, newsletter form, cart badge, outfit pop-up, bundle discount, mobile menu and dark mode |
| Mansoor | [ROLL NO] | Men's Apparel, Women's Apparel, Product Details | Product grid and filter, price and size filter, recently viewed, image gallery, stock alert, high-contrast mode |
| Sadiqa | 26I-3080 | Cart & Checkout, Wishlist, User Profile | Cart table, checkout form, saved cart and wishlist, wishlist toast, promo code and shipping calculator, accessible form errors |
| Maheen | [ROLL NO] | Store Locator, Upcoming Drops, Order Tracker | Store list and map, city search, drop countdown, status animation, delivery estimate, responsive layouts |
| Dua | 26I-3082 | Contact Support, FAQ, Size Guide & Calculator | FAQ accordion, support form, saved tickets, size pop-up, unit converter, mobile accordions |

## Built With

- HTML5
- Bootstrap 5.3 (the only framework we used)
- Our own CSS in `css/style.css`
- Plain JavaScript in `js/main.js`

## AI Disclosure

- **Code:** We used Antigravity CLI for all AI-assisted coding. The unedited chat logs are saved in `docs/ai-logs/<roll-number>/session-0X.md`.
- **Images:** The product photos, textures and lookbook pictures were made with Antigravity itself.

## Folder Structure

```
SE-B_Group05_URBANDROP/
├── index.html              (home page)
├── README.md
├── pages/                  (all other pages)
├── css/
│   └── style.css           
├── js/
│   └── main.js
├── images/
└── docs/
    ├── Prototype_and_Feedback_Report.pdf
    ├── prototype-photos/
    ├── feedback-photos/
    └── ai-logs/<roll-number>/
```

## Teamwork on GitHub

Each member worked on their own branch, named after their roll number. Changes were merged into `main` through pull requests that another member reviewed.
