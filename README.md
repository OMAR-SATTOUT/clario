<div align="center">

# ✨ Clario

### Better Feedback. Faster Approvals.

A modern, bilingual SaaS landing page concept for a design feedback and approval workspace — built to bring client comments, design reviews, revisions, and approvals into one clear experience.

[🌐 Live Demo](https://clario-v1.netlify.app/) · [🧭 Explore the Project](#-project-overview) · [🛠️ Run Locally](#-getting-started)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?logo=javascript&logoColor=black)
![i18next](https://img.shields.io/badge/i18next-Bilingual-26A69A?logo=i18next&logoColor=white)

</div>

---

## 📌 Project Note

> 📌 **Note:** This project is not intended to be a complete or production-ready product. It is a practical demonstration of my understanding and application of the concepts and technologies used, and it can be further improved and extended.

## 💡 Project Overview

**Clario** is an educational SaaS concept and product-preview website designed around a workspace for freelance designers and small design teams. The concept focuses on simplifying the design review process by presenting a unified place for sharing designs, collecting client feedback, following revisions, and tracking approvals.

This repository contains the **frontend landing page and product experience preview**. It communicates the proposed product workflow through responsive website sections and illustrative dashboard/design previews. It does **not** contain a working SaaS backend or the actual project-management workspace.

## 🌟 Website Features

- 🌍 **English and Arabic language support** — switch between EN and AR.
- ↔️ **Automatic layout direction** — switches between LTR for English and RTL for Arabic.
- 💾 **Language preference persistence** — remembers the selected language using browser `localStorage`.
- 🌙 **Consistent dark visual theme** — a dark interface with a violet accent palette.
- 📱 **Responsive layout** — adapts the landing page to different screen sizes.
- 🎞️ **Motion effects** — animated page elements and scroll-triggered section reveals.
- 🧊 **Interactive 3D hero scene** — a Three.js-powered visual in the hero section.
- 🧩 **Reusable React components** — page content is organized into focused components.
- 🧭 **Multi-page navigation** — includes Home, About, and Coming Soon routes.

## 🧭 Page Sections

The home page is composed of the following sections:

| Section | Description |
| --- | --- |
| 🚀 Hero | Introduces Clario and presents the main call to action alongside the 3D visual. |
| 📊 Dashboard Preview | Shows an illustrative workspace dashboard, sample project statistics, and project statuses. |
| ⚠️ Problem & Solution | Highlights common design-review challenges and how the Clario concept addresses them. |
| ✨ Features | Presents the proposed project management, design sharing, feedback, version management, approval, and notification features. |
| 🔄 How It Works | Explains the proposed workflow: share a design, collect feedback, and get approval. |
| 🖼️ Product Preview | Displays an example design review with illustrative client comments. |
| 💳 Pricing | Presents conceptual Free, Pro, and Studio plan cards. |
| ❓ FAQ | Answers common questions about the Clario concept and its workflow. |
| 🎯 Final CTA | Encourages visitors to explore the concept and its next steps. |

### 📄 Additional Pages

- **About (`/about`)** — explains the Clario concept, its focus, and the project's current educational/demo status.
- **Coming Soon (`/coming-soon`)** — communicates that the product is still in development.

> ℹ️ Dashboard values, project entries, comments, pricing plans, and workflow examples displayed on the site are illustrative UI content. They are not connected to a live product database or payment system.

## 🧰 Tech Stack

### Frontend

- ⚛️ **React 19** — component-based user interface.
- ⚡ **Vite 8** — development server and production build tooling.
- 🟨 **JavaScript (ES Modules)** — application logic.
- 🎨 **Tailwind CSS 4** — utility-first styling, integrated through the Vite plugin.
- 🧱 **CSS** — global styles, design tokens, and custom component styling.

### Libraries & Tools

- 🌐 **i18next** and **react-i18next** — English/Arabic translations and language switching.
- 🎬 **Motion** — interface animations and scroll-based motion effects.
- 🧊 **Three.js** — 3D hero scene.
- 🧭 **React Router** — client-side page routing.
- 🎯 **Lucide React** — interface icons.
- 🔤 **Noto Sans Arabic** and **Roboto Mono** — typography.
- 🧹 **Oxlint** — code linting.

## 🗂️ Project Structure

```text
clario/
├── public/
│   ├── _redirects
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── ui/
│   │   ├── DashboardPreview.jsx
│   │   ├── FAQ.jsx
│   │   ├── Features.jsx
│   │   ├── FinalCTA.jsx
│   │   ├── Footer.jsx
│   │   ├── Hero.jsx
│   │   ├── HeroScene.jsx
│   │   ├── HowItWorks.jsx
│   │   ├── Navbar.jsx
│   │   ├── Pricing.jsx
│   │   ├── ProblemSolution.jsx
│   │   └── ProductPreview.jsx
│   ├── lib/
│   ├── locales/
│   │   ├── ar/translation.json
│   │   └── en/translation.json
│   ├── pages/
│   │   ├── About.jsx
│   │   ├── ComingSoon.jsx
│   │   └── HomePage.jsx
│   ├── App.jsx
│   ├── i18n.js
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## 🚀 Getting Started

Follow these steps to run the project locally.

### ✅ Prerequisites

- [Node.js](https://nodejs.org/) and npm installed on your machine.
- [Git](https://git-scm.com/) (optional, if you want to clone the repository).

### 📥 1. Clone the repository

```bash
git clone <your-repository-url>
cd clario
```

Replace `<your-repository-url>` with the URL of your GitHub repository. If you have already downloaded the source code, open the project folder in your terminal instead.

### 📦 2. Install dependencies

```bash
npm install
```

### 💻 3. Start the development server

```bash
npm run dev
```

Open the local URL printed by Vite in your terminal.

## 📜 Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server. |
| `npm run build` | Creates an optimized production build in the `dist/` directory. |
| `npm run preview` | Serves the production build locally for preview. |
| `npm run lint` | Runs Oxlint to check the source code. |

To create and preview a production build:

```bash
npm run build
npm run preview
```

## 🌐 Live Demo

Explore the deployed website:

### 👉 [https://clario-v1.netlify.app/](https://clario-v1.netlify.app/)

The deployed site is a preview of the landing page and the Clario product concept. The actual SaaS workspace is not available yet.

## 🛣️ Future Improvements

The following are possible future directions for evolving the concept; they are not represented as completed functionality in this repository:

- 🔐 Build a real authentication and user-account system.
- 🗃️ Develop the backend and database for workspaces, projects, and feedback.
- 📤 Implement real design uploads and shareable review links.
- 💬 Add persistent client comments and feedback threads.
- 🕓 Implement design version history and revision tracking.
- ✅ Build a functional approval workflow and project status management.
- 🔔 Add real-time notifications.
- 💳 Integrate subscription and payment functionality if required.

## 👨‍💻 Author

**Omar Sattout**

- 💼 [GitHub Profile](https://github.com/OMAR-SATTOUT)
- 🌐 [Clario Live Demo](https://clario-v1.netlify.app/)

---

<div align="center">

💜 **Clario — Better Feedback. Faster Approvals.**

</div>
