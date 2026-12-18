# 🎬 Doraemon Landing Page

<p align="center">
  <img src="public/Hero.png" alt="Doraemon landing page interface screenshot" />
</p>

<div align="center">

  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/-CSS-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS" />

</div>

---

## 📖 Overview

> **Doraemon Landing Page** is a responsive promotional website built around Doraemon’s 3D viewing experience. It combines branded navigation, animated character artwork, merchandise details, and an embedded YouTube video modal in a polished single-page interface.

Built with **React 18**, **Vite**, **Tailwind CSS 3**, **AOS**, and **React Icons**, the project provides an accessible starting point for a Doraemon-themed storefront or entertainment landing page on desktop and mobile devices.

### 🔍 What You Can Do

| Feature | Details |
| :--- | :--- |
| **Explore the Hero** | View Doraemon artwork, the 3D promotion, and a brief series history |
| **Watch a Video** | Open the YouTube player from the **Play on** button |
| **Review Merchandise** | Browse the featured Doraemon figure and its 4.7 rating |
| **Navigate the Page** | Use Episodes, Store, Toys, and 3D Videos links |
| **Search the Interface** | Use the desktop search field and search icon |
| **Browse on Any Screen** | View a responsive layout with adapted spacing and controls |

### 🧭 How It Works

<table>
  <tr>
    <td width="33%" align="center">
      <h3>🐱 1. Discover</h3>
      <p>Open the page and explore the animated Doraemon hero section.</p>
    </td>
    <td width="33%" align="center">
      <h3>🛍️ 2. Explore the Content</h3>
      <p>Review the featured merchandise, rating, and navigation options.</p>
    </td>
    <td width="33%" align="center">
      <h3>▶️ 3. Play a Video</h3>
      <p>Select <strong>Play on</strong> to open the embedded YouTube modal.</p>
    </td>
  </tr>
</table>

> ⚡ **Built for a smooth experience** — React manages the modal state, Tailwind CSS creates the responsive layout, and AOS adds timed entrance animations.

## ✨ Features

- 📱 Responsive desktop and mobile navigation
- 🐱 Doraemon hero artwork and promotional copy
- ⭐ Featured merchandise preview with a 4.7 rating
- ▶️ YouTube video modal with open and close controls
- 🎞️ AOS entrance and scroll animations
- 🔍 Desktop search field and search button
- 🌐 Navigation and language controls
- 🎨 Custom Tailwind primary brand color
- 🧩 React Icons for interface symbols
- 🖼️ Local Doraemon artwork assets

## 🛠️ Tech Stack

- ⚛️ React 18
- ⚡ Vite
- 🎨 Tailwind CSS 3
- 🧰 PostCSS
- 🎯 React Icons
- 🎬 AOS
- 🟨 JavaScript and JSX
- 🔍 ESLint

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm
- A modern browser such as Chrome, Edge, Firefox, or Safari
- Visual Studio Code or another code editor

Check the installed versions:

```bash
node --version
npm --version
```

### 📂 Open the Project

```bash
cd D:\doraemon
```

The project can also be opened directly through Visual Studio Code.

### 📦 Install Dependencies

Install the exact dependency versions in `package-lock.json`:

```bash
npm ci
```

Use `npm install` instead when adding or updating packages:

```bash
npm install
```

### ▶️ Run the Development Server

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

Vite automatically reloads the page whenever source files change. Press `Ctrl+C` to stop the server.

To use another port:

```bash
npm run dev -- --port 3000
```

### 🏗️ Build for Production

```bash
npm run build
```

The production files are generated in the `dist` directory.

### 👀 Preview the Production Build

```bash
npm run preview
```

### 🔍 Run ESLint

```bash
npm run lint
```

## 🖥️ Local Preview

After starting the development server, open `http://localhost:5173` in a browser. Confirm that the navigation, hero artwork, merchandise card, search control, animations, and video modal render correctly.

Before finishing changes, run:

```bash
npm run build
npm run lint
```

## 🔗 Available Sections

| Section | Component | Description |
| :--- | :--- | :--- |
| `Navigation` | `Navbar.jsx` | Doraemon logo, menu links, search control, and language label |
| `Hero` | `Hero.jsx` | Main 3D viewing promotion and video call-to-action |
| `Merchandise` | `Hero.jsx` | Featured Doraemon image, rating, and product label |
| `Hero Footer` | `HeroBottom.jsx` | Location, decorative arrows, and large Doraemon lettering |
| `Video Player` | `Hero.jsx` | YouTube iframe controlled by React state |

## 🎨 Customization

- Update theme colors in `tailwind.config.js`.
- Change reusable layout styles in `src/index.css`.
- Replace Doraemon artwork in `src/assets/`.
- Replace the README screenshot at `public/Hero.png`.
- Update the app composition in `src/App.jsx`.
- Change hero copy and video behavior in `src/components/Hero/Hero.jsx`.
- Update the decorative bottom area in `src/components/Hero/HeroBottom.jsx`.
- Change navigation links in `src/components/Navbar/Navbar.jsx`.
- Update Tailwind breakpoints and content paths in `tailwind.config.js`.

## 🌐 Browser Support

- 🌐 Google Chrome
- 🔷 Microsoft Edge
- 🦊 Mozilla Firefox
- 🧭 Safari
- ⚙️ Other modern browsers with ES module support

## 🔍 Troubleshooting

> 💡 **Quick tip:** Check the terminal and browser console first. Most setup issues are related to dependencies, ports, asset paths, or embedded video content.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📦 Dependencies Cannot Be Installed</h3>
      <p><strong>Symptoms:</strong> npm reports missing packages or exits with installation errors.</p>
      <p><strong>Try this:</strong></p>
      <p>Confirm that Node.js and npm are installed, open the terminal inside the project folder, and reinstall dependencies using the package lock file.</p>
      <p>Also remove an interrupted <code>node_modules</code> folder before retrying.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🚪 Port 5173 Is Already in Use</h3>
      <p><strong>Symptoms:</strong> Vite cannot start on the default local address.</p>
      <p><strong>Try this:</strong></p>
      <p>Start the development server with port 3000 instead. Open <code>http://localhost:3000</code>, or use the alternate URL printed in the terminal.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🖼️ Images Do Not Load</h3>
      <p><strong>Symptoms:</strong> Blank image areas or broken asset icons appear in the page.</p>
      <p><strong>Check these items:</strong></p>
      <ul>
        <li>Imported asset paths match files in <code>src/assets/</code>.</li>
        <li>File and directory capitalization is exact.</li>
        <li>Vite is restarted after moving or renaming assets.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🎬 Video Modal Does Not Open</h3>
      <p><strong>Symptoms:</strong> Selecting <strong>Play on</strong> does not display a video.</p>
      <p><strong>Check these items:</strong></p>
      <ul>
        <li>The browser allows embedded YouTube content.</li>
        <li>The browser console does not contain a network or iframe error.</li>
        <li>The YouTube URL is valid in <code>Hero.jsx</code>.</li>
      </ul>
    </td>
  </tr>
</table>

### ✅ Setup Health Checklist

| Check | Expected Result |
| :--- | :--- |
| 🟢 Node.js | Installed and available in the terminal |
| 🟢 npm | Installed with Node.js |
| 🟢 Dependencies | `node_modules/` is created successfully |
| 🟢 Development Server | Vite prints a local URL |
| 🟢 Browser Page | Logo, hero, merchandise, and bottom controls are visible |
| 🟢 Video Modal | The YouTube player opens and closes correctly |
| 🟢 Production Build | `npm run build` finishes successfully |

## 📁 Project Structure

```text
doraemon/
├── public/
│   ├── Hero.png
│   └── vite.svg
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
├── package-lock.json
├── postcss.config.js
├── tailwind.config.js
├── vite.config.js
└── README.md
```

## 🗺️ Roadmap

| Status | Planned Enhancement |
| :---: | :--- |
| 🟢 | Improve keyboard and touch navigation |
| 🟢 | Add additional accessible labels |
| 🟡 | Implement working navigation routes |
| 🟡 | Add merchandise detail sections |
| 🟡 | Add responsive mobile navigation |
| 🔵 | Replace placeholder content |
| 🔵 | Add automated component and end-to-end tests |

<div align="center">

**🟢 Ready to build • 🟡 In exploration • 🔵 Planned for the future**

</div>

## 📝 Development Notes

> A lightweight, component-driven Doraemon interface built to stay simple, responsive, and easy to extend.

| Area | Implementation |
| :--- | :--- |
| 🐱 **Content** | Doraemon promotion and merchandise details are rendered in React components |
| 🎨 **Design System** | Tailwind CSS defines layouts, spacing, breakpoints, and typography |
| 🖼️ **Assets** | Character artwork is stored locally in `src/assets/` |
| 📱 **Responsive Layout** | Tailwind breakpoints reorganize content across screen sizes |
| 🧩 **Architecture** | Navigation and hero areas are separated into reusable components |
| 🎬 **Interaction** | React state controls the embedded YouTube modal |
| 🎞️ **Animation** | AOS adds entrance motion with staggered delays |

<div align="center">

**Fast ⚡ • Modular 🧩 • Responsive 📱 • Easy to customize 🎨**

</div>
