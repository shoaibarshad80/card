# Employee ID Card Maker

> A single-page browser tool for designing and printing employee ID cards - no backend, no accounts.

## Overview

Employee ID Card Maker is a self-contained web app (`id.html`) for creating professional employee ID cards. Fill in the employee details in the built-in form, preview the live card, then export it as a PNG or print it directly. The repository includes a `vercel.json` so it deploys to Vercel as-is.

## Features

- Form-driven card designer (20 form fields: name, role, photo, contact details, and more)
- Live card preview rendered in the browser
- PNG export via **html2canvas**
- Print-ready output with dedicated `@media print` styles
- Fully responsive layout (desktop grid, single column on mobile)
- Zero build step - open the file and it works

## Getting Started

```bash
git clone https://github.com/shoaibarshad80/card.git
cd card
```

Then open `id.html` in any modern browser.

## Deploy to Vercel

```bash
vercel --prod
```

`vercel.json` already rewrites `/` to `id.html`.

## Tech

HTML - CSS - Vanilla JavaScript - html2canvas

## Author

**Shoaib Arshad** - [GitHub](https://github.com/shoaibarshad80) - [Portfolio](https://shoaibarshad-seven.vercel.app)
