# BEZADIGITALS Product Catalogue

A responsive product catalogue for BEZADIGITALS, showcasing accessories, electronics, fashion, beauty products and more.

## Features
- Responsive homepage for mobile and desktop
- Product search, category filters and sorting
- Product details, displayed prices and WhatsApp enquiries
- Five starter categories, with support for custom categories
- Simple browser-only admin prototype for adding and removing products

## Local preview
Open `index.html` in a modern browser.

## WhatsApp
Enquiries are configured for **+234 912 580 3383**.

## Important before public launch
The current admin prototype stores product data in the visitor's browser local storage. It is not a secure shared catalogue manager: uploads made in one browser will not appear for other visitors.

Before using this as a live business website, connect:
1. Supabase database for product records
2. Supabase Storage for product images
3. Supabase Auth and protected admin routes
4. GitHub Pages or another hosting provider, then connect a custom domain

Never put Supabase service-role keys or other secrets in frontend code.
