# Coffee Website

[![HTML5](https://img.shields.io/badge/HTML5-markup-orange?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-styling-blue?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-interactions-yellow?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

A responsive, single-page coffee shop website with a café introduction, menu, customer testimonials, photo gallery, and contact information.

**Live demo:** [coffeewebsite-wine.vercel.app](https://coffeewebsite-wine.vercel.app/)

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Project Architecture](#project-architecture)
- [Folder Structure](#folder-structure)
- [Installation and Setup](#installation-and-setup)
- [How to Run the Project](#how-to-run-the-project)
- [Usage](#usage)
- [Author](#author)

## Project Overview

The project is a front-end website for presenting a coffee shop and its offerings. It brings the shop introduction, menu categories, testimonials, gallery, and contact details together in one page, with layouts that adapt to smaller screens.

### Problem Statement

Coffee shop visitors need an easy way to explore a café's information and offerings. This project provides a single-page, responsive presentation of that content, with navigation links to its main sections.

## Objectives

- Present coffee shop information and menu categories in a clear, browsable layout.
- Provide navigation between the page's main sections.
- Adapt the layout and navigation for mobile and desktop screen sizes.
- Add interactive presentation elements, including a mobile navigation menu and testimonial slider.

## Key Features

- Responsive navigation with a mobile menu that opens and closes.
- Hero and about sections introducing the coffee shop.
- Menu section featuring hot and cold beverages, refreshments, combos, desserts, and quick bites.
- Testimonial carousel with pagination and previous/next controls.
- Image gallery.
- Contact information and a contact form interface.
- Responsive layouts for navigation, menu, gallery, testimonials, and footer.

The contact form is front-end only: this repository does not include a form-submission service or backend.

## Technology Stack

| Technology | Use |
| --- | --- |
| HTML5 | Page structure and content |
| CSS3 | Styling, responsive layouts, and mobile breakpoints |
| JavaScript | Mobile navigation interactions and Swiper initialization |
| Swiper.js 12 | Testimonial carousel, loaded from jsDelivr |
| Font Awesome 6.6 | Navigation, social, and contact icons, loaded from cdnjs |
| Google Fonts | Poppins and Miniver typefaces, imported in the stylesheet |

The website has no build step or package manifest. The external fonts, icons, and carousel library are loaded from CDNs.

## Project Architecture

This is a static front-end project:

1. `index.html` contains the page sections and loads the external libraries and local assets.
2. `style.css` defines the visual design, component styles, and responsive breakpoints.
3. `script.js` controls the mobile navigation and initializes the Swiper testimonial carousel.
4. The `images/` directory contains the image assets used by the page.

## Folder Structure

```text
Coffee Website/
├── index.html
├── style.css
├── script.js
├── README.md
└── images/
    ├── about-image.jpg
    ├── coffee-hero-section.jpg
    ├── hot-beverages.png
    ├── cold-beverages.png
    ├── refreshment.png
    ├── special-combo.png
    ├── desserts.png
    ├── burger-frenchfries.png
    ├── gallery-1.jpg ... gallery-6.jpg
    └── user-1.jpg ... user-5.jpg
```

## Installation and Setup

Clone the repository:

```bash
git clone https://github.com/himatentu/Coffee-Website.git
cd Coffee-Website
```

No dependency installation is required. The third-party libraries, icons, and fonts are included through CDN links in the HTML and CSS.

## How to Run the Project

You can open `index.html` directly in a browser. Alternatively, if Python is installed, start a local static server from the project directory:

```bash
py -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000). An internet connection is needed to load the CDN-hosted libraries, icons, and fonts.

## Usage

- Use the top navigation links to jump to About, Menu, Testimonial, Gallery, or Contact.
- On a narrow screen, open the navigation using the menu button; choosing a link or the close button closes it.
- Use the testimonial carousel's arrows or pagination to browse reviews.
- Review the displayed contact details or fill out the contact form interface. The form does not submit data to a backend.

## Author

[**Hima Bindu Tentu**](https://github.com/himatentu)


