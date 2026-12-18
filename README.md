# Doraemon Landing Page

![Doraemon landing page](./public/Hero.png)

A responsive Doraemon-themed landing page built with React, Vite, and Tailwind CSS. The page includes a navigation bar, animated hero section, product preview, responsive controls, and an embedded YouTube video modal.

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
