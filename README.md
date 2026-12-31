# Adidas-Inspired Front-End Website

A responsive front-end website inspired by Adidas-style sports and retail experiences. The project uses HTML, CSS, JavaScript, and local visual assets to demonstrate page layout, navigation, interactive sections, and media presentation.

> This is an independent front-end practice project and is not an official Adidas website or an affiliated product.

## Overview

The page includes a promotional top bar, branded header, navigation, search field, hero content, visual slider controls, and a video modal interface. The implementation is primarily client-side and uses local assets from the `Slicing/` directory.

## Features

- Header and navigation layout.
- Promotional announcement bar with a close control.
- Search field presentation.
- Hero section with changing background/content controls.
- Video thumbnail and modal presentation with an embedded video frame.
- Local image and icon assets.
- Responsive-oriented front-end layout.

Feature behavior should be checked against the current JavaScript and CSS before assuming every visible control is fully functional.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript

## Project structure

```text
Adidas-Front-End/
├── index.html       # Main page markup
├── style.css        # Page styling
├── script.js        # Interactive page behavior
└── Slicing/         # Local images, icons, and visual assets
```

## Architecture

This is a static client-side website:

- **Markup:** `index.html` defines the page sections and interactive elements.
- **Styling:** `style.css` controls layout and visual presentation.
- **Interactions:** `script.js` handles browser-side UI behavior.
- **Assets:** `Slicing/` contains the local image and icon files referenced by the page.

There is no backend or database declared for this project.

## Run locally

No package manager or build process is required if the referenced assets are present.

1. Clone the repository:
   ```bash
   git clone https://github.com/abdullahweb79/Adidas-Front-End.git
   cd Adidas-Front-End
   ```
2. Keep the `Slicing/` directory and its files in the same relative location.
3. Open `index.html` in a modern browser, or serve the folder with a local static HTTP server.

## Live demo

[Open the GitHub Pages deployment](https://abdullahweb79.github.io/Adidas-Front-End/)

The URL is recorded in the repository's previous README. Its current availability and all page interactions should be rechecked before treating the deployment as verified.

## Screenshots

Existing repository screenshots:

- [Desktop preview](https://github.com/user-attachments/assets/1b6a1967-607f-4bde-a479-892012e965e5)
- [Mobile preview](https://github.com/user-attachments/assets/694b3d2e-220f-4c08-a3c8-3de401693e69)
- [Additional page preview](https://github.com/user-attachments/assets/be7ede99-e888-49f0-a48d-bc8768dc9fa8)
- [Additional page preview](https://github.com/user-attachments/assets/21c247fe-9821-4f0d-a7b1-8cd686df11e2)

## Testing checklist

- Check navigation and menu behavior at desktop and mobile widths.
- Test the announcement-bar close control.
- Test hero slider controls.
- Open and close the video modal.
- Verify all local images and icons load.
- Check the published site for broken relative paths.

No automated test suite or package scripts are currently documented.

## Limitations and future improvements

Possible improvements include semantic link destinations, accessible menu state announcements, improved keyboard/focus handling for the video modal, more robust responsive testing, and a verified deployment status badge.

## Author

**Muhammad Abdullah** — [GitHub](https://github.com/abdullahweb79)

## Repository

[View Adidas-Front-End on GitHub](https://github.com/abdullahweb79/Adidas-Front-End)
