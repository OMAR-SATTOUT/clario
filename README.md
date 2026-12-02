<div align="center">

# ✨ Clario

### Better Feedback. Faster Approvals.

A modern, bilingual SaaS landing page concept for a design feedback and approval workspace — built to bring client comments, design reviews, revisions, and approvals into one clear experience.

[🌐 Live Demo](https://clario-v1.netlify.app/) · [🧭 Explore the Project](#-project-overview) · [🌟 Website Features](#-website-features)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?logo=javascript&logoColor=black)
![i18next](https://img.shields.io/badge/i18next-Bilingual-26A69A?logo=i18next&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D_Scene-black?logo=threedotjs&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-UI_Design-F24E1E?logo=figma&logoColor=white)
![Netlify](https://img.shields.io/badge/Deployed_on-Netlify-00C7B7?logo=netlify&logoColor=white)

</div>

---

## 💡 Project Overview

**Clario** is a personal SaaS product concept and landing page designed around a workspace for freelance designers and small design teams. The concept focuses on simplifying the design review process by presenting a unified place for sharing designs, collecting client feedback, following revisions, and tracking approvals.

The website introduces the product vision and illustrates its proposed workflow through responsive landing page sections, an animated 3D hero scene, and sample dashboard and design-review previews. It is currently a frontend presentation of the concept — not a fully functional SaaS platform.

## 🌟 Website Features

- 🌍 **English and Arabic language support** — switch between EN and AR.
- ↔️ **Automatic layout direction** — switches between LTR for English and RTL for Arabic.
- 💾 **Language preference persistence** — remembers the selected language using browser `localStorage`.
- 🌙 **Consistent dark visual theme** — a dark interface with a violet accent palette.
- 📱 **Responsive design** — adapts the layout to desktop, tablet, and mobile screen sizes.
- 🎞️ **Scroll-triggered and staggered animations** — sections and interface elements reveal with coordinated motion as visitors browse the page.
- 🧊 **Pointer-responsive 3D hero scene** — a Three.js dashboard visualization that subtly responds to pointer movement and includes continuous motion.
- 🧭 **Scroll-aware navigation bar** — hides while scrolling down and reappears when scrolling up.
- ❓ **Interactive FAQ accordion** — visitors can expand and collapse answers to common questions.
- 🧩 **Reusable React components** — interface sections are built from focused, reusable components.
- 🗺️ **Multi-page navigation** — includes Home, About, and Coming Soon pages.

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
| ❓ FAQ | Provides expandable answers to common questions about the Clario concept and its workflow. |
| 🎯 Final CTA | Encourages visitors to explore the concept and its next steps. |

### 📄 Additional Pages

- **About (`/about`)** — explains the Clario concept, its focus, and the project's current status.
- **Coming Soon (`/coming-soon`)** — communicates that the product is still in development.

> ℹ️ Dashboard values, project entries, comments, pricing plans, and workflow examples displayed on the site are illustrative UI content. They are not connected to a live product database or payment system.

## 🧰 Technologies & Tools

### Frontend

- ⚛️ **React 19** — component-based user interface.
- ⚡ **Vite 8** — development and production build tooling.
- 🟨 **JavaScript (ES Modules)** — application logic.
- 🎨 **Tailwind CSS 4** — utility-first styling, integrated through the Vite plugin.
- 🧱 **CSS** — global styles, design tokens, and custom component styling.

### Libraries

- 🌐 **i18next** and **react-i18next** — English/Arabic translations and language switching.
- 🎬 **Motion** — interface animations and scroll-based motion effects.
- 🧊 **Three.js** — interactive 3D hero scene.
- 🧭 **React Router** — client-side page routing.
- 🎯 **Lucide React** — interface icons.
- 🔤 **Noto Sans Arabic** and **Roboto Mono** — typography.
- 🧹 **Oxlint** — code linting.

### 🎨 Design Tools

- 🎨 **Figma** — used to design Clario's visual interface, including page layouts, UI elements, and the color palette before implementation.

## 🏗️ High-Level Architecture

The project is organized around a component-based frontend approach:

- ⚛️ **React UI:** reusable components compose the landing page and supporting pages.
- 🧭 **Client-side routing:** navigation connects the Home, About, and Coming Soon pages.
- 🌍 **Localization layer:** i18next manages translations, language switching, and the corresponding LTR/RTL layout direction.
- 🎞️ **Motion and 3D presentation:** Motion handles interface animations, while Three.js powers the pointer-responsive hero scene.

This is a high-level overview of the implementation approach; the repository does not expose the source-code directory structure.

## 🌐 Live Demo

Explore the deployed website:

### 👉 [Link](https://clario-v1.netlify.app/)

The deployed site is a preview of the landing page and the Clario product concept. The actual SaaS workspace is not available yet.

## 🔒 Source Code Notice

The source code is kept private and is not included in this public repository. This repository is intended to present the project, its design direction, implemented frontend experience, and the technologies used to build it.

## 🛣️ Future Improvements

The following are possible future directions for evolving the concept; they are not represented as completed functionality in the current website:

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
