# Doraemon Landing Page

![Doraemon landing page](./public/Hero.png)

## Summary

Doraemon Landing Page is a responsive, single-page promotional website built with React 18, Vite, and Tailwind CSS. It presents a Doraemon-themed 3D viewing experience with a focused hero area, branded navigation, animated character artwork, merchandise information, and a clear call to play a featured video.

The interface adapts across desktop and mobile layouts: desktop users receive the full navigation and search controls, while smaller screens use condensed spacing and hide secondary controls. AOS entrance animations provide motion for the navigation, promotional copy, artwork, and hero details. Selecting **Play on** opens a modal containing an embedded YouTube player, and the close control dismisses the overlay.

The project also includes the supporting assets and utility classes needed for the design, with React Icons supplying interface symbols and a custom Tailwind theme providing the primary brand color. It is structured for local development, optimized production builds, previews, and ESLint-based source checks.

## Features

- Responsive desktop and mobile navigation
- Doraemon hero artwork and promotional content
- Product rating and merchandise preview
- Scroll and entrance animations powered by AOS
- YouTube video modal with open and close controls
- Tailwind CSS styling and custom primary theme colors
- React icons for navigation and interface controls

## Tech Stack

- React 18
- Vite
- Tailwind CSS
- PostCSS and Autoprefixer
- AOS
- React Icons
- ESLint

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

```bash
npm install
```

### Development

Start the local Vite development server:

```bash
npm run dev
```

Open the URL printed by Vite, usually `http://localhost:5173`.

### Production Build

Create an optimized production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

### Lint

Run the configured ESLint checks:

```bash
npm run lint
```

## Project Structure

```text
doraemon/
├── public/
│   └── Hero.png
├── src/
│   ├── assets/
│   │   ├── dora.png
│   │   └── dora-hero.png
│   ├── components/
│   │   ├── Hero/
│   │   │   ├── Hero.jsx
│   │   │   └── HeroBottom.jsx
│   │   └── Navbar/
│   │       └── Navbar.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
└── vite.config.js
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build the application for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Assets

Doraemon artwork is stored in `src/assets/`, while the README screenshot is available in `public/Hero.png`.
