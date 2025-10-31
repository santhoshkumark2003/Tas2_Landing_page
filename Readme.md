# Tas2_Landing_page

A simple static landing page built using only HTML and Tailwind CSS. Lightweight, responsive, and easy to customize for demos or production static hosting.

## Features
- Responsive hero, features, and footer sections
- Pure HTML templates styled with Tailwind CSS utility classes
- Minimal build setup (optional) or CDN-based usage
- Easy to deploy to any static host (GitHub Pages, Netlify, Vercel, etc.)

## Technologies
- HTML5
- Tailwind CSS (via CDN or local build)

## Prerequisites
- For CDN usage: none (any modern browser)
- For local Tailwind build (optional): Node.js and npm

## Quick Start

Option A — CDN (no build, fastest)
1. Create `index.html` and include Tailwind CDN in the `<head>`:
```html
<link href="https://cdn.tailwindcss.com" rel="stylesheet">
```
2. Add your HTML using Tailwind utility classes and open `index.html` in the browser.

Option B — Local Tailwind build (recommended for production)
1. Initialize project:
```bash
npm init -y
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init
```
2. Create `src/styles.css`:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```
3. Build CSS:
```bash
npx tailwindcss -i ./src/styles.css -o ./dist/styles.css --minify
```
4. Reference `dist/styles.css` in `index.html` and open or deploy.

## Project Structure (example)
- index.html               # Main static page
- tailwind.config.js       # Optional Tailwind config

## Contributing
- Fork the repo, create a branch, and open a pull request with changes.

## License
MIT — see LICENSE file

## Repository
- GitHub: https://github.com/santhoshkumark2003/Tas2_Landing_page

## Contact
Project created for FSD-MERN session tasks. Update README with maintainer contact as needed.
