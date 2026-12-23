# Feral Supplements
### Fitness Supplement Storefront & Personal Training Experience

A dark, bodybuilding-inspired e-commerce website concept for browsing fitness supplements and exploring personal training and nutrition plans. The project focuses on front-end presentation, interactive product filtering, and a guided training-service experience.

[View the source](./test.html) · [Watch the website walkthrough](./website%20screen%20recording.mp4)

---

## Project overview

**Feral Supplements** is a fitness retail website concept built around a high-energy visual identity. Visitors enter through an animated landing screen and can then explore supplement categories, view product cards, submit a review message, and navigate a simple personal-training enquiry flow.

The experience is implemented as a standalone HTML page with embedded CSS and JavaScript.

## Key features

- **Animated entry screen** — full-screen image slideshow and a “Go Feral” transition into the storefront.
- **Supplement catalogue** — product cards for whey isolate, concentrate, blends, multivitamins, and fish oil.
- **Category filtering** — filter the displayed products by supplement type.
- **Customer review interaction** — a review form with an on-page confirmation message.
- **Personal training journey** — visitors can choose training, nutrition, or both, then view duration-based sample pricing.
- **Fitness-focused visual design** — dark presentation, accent styling, background media, and responsive product-card layout.

## User journey

1. Open the landing page and select **Go Feral**.
2. Browse the supplement catalogue.
3. Filter products by category.
4. Submit a review to see the interface confirmation.
5. Open **Request Personal Training**, select a service, and view the sample price list.

## Technology

| Area | Technologies |
|---|---|
| Structure | HTML5 |
| Styling | CSS3, CSS animations, responsive CSS Grid |
| Interactivity | Vanilla JavaScript, DOM manipulation, event listeners |
| Media | HTML video and externally hosted product/hero imagery |

## Repository contents

| File | Purpose |
|---|---|
| `test.html` | Main website prototype, including markup, styles, and JavaScript interactions |
| `website screen recording.mp4` | Recorded walkthrough of the website |

## Scope and implementation notes

This repository currently contains a **front-end website prototype**. The review form displays a local confirmation only; it does not persist or transmit reviews. The personal-training flow displays sample pricing and does not submit a booking. Product cards are presentation examples, not a connected product database.

No server-side application, API, authentication, payment processing, order management, or database implementation is present in the files currently committed to this repository. It is therefore best described as a front-end e-commerce and service-booking concept, rather than a complete full-stack application.

## Running locally

1. Clone this repository.
2. Open `test.html` in a modern browser.
3. For the best media experience, run it through a local static server and ensure any locally referenced media assets are available in the same project directory.

Some images are loaded from external URLs, so those visuals require an internet connection.

## Future improvements

- Add a backend API and database for products, users, reviews, and training enquiries.
- Implement real product details, cart, checkout, and order tracking.
- Connect review and enquiry forms to persistent storage with validation.
- Add accessible navigation, keyboard support, and improved mobile layouts.
- Replace placeholder media and product assets with owned, optimized assets.

---

*Portfolio project demonstrating front-end web development, interactive UI behaviour, and responsive product presentation.*
