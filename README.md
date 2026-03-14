# Formulir Bantuan Sosial Covid-19

A responsive web application built with **Vue 3** and **Vite** for submitting Covid-19 social assistance forms. This project demonstrates dynamic form handling, location API integration, client-side validation, and logic separation using model classes.

## 🛠️ Technology Stack & Dependencies

*   **Runtime**: [Node.js](https://nodejs.org) (or Bun/PNPM)
*   **Frontend Framework**: [Vue 3](https://vuejs.org/) + [Vite](https://vitejs.dev/).
*   **CSS Framework**: [Tailwind CSS](https://tailwindcss.com/) - utility-first CSS framework for rapid UI development.

## ✨ Features

-   **Dynamic Form Handling**: Collect user details including NIK, family card (KK) number, photos, income data, and specific reasons for requiring assistance.
-   **Dynamic Location API**: Fetch provinces, regencies, districts, and villages dynamically based on user selection.
-   **Client-side Validation**: Comprehensive checks to ensure required fields are valid before submission.
-   **Mock Submission Mechanism**: Simulates an asynchronous server request with a randomized 50% pass/fail response to test error handling.
-   **Responsive Layout**: Fully responsive and mobile-friendly UI styling using Tailwind CSS.

## 🏗️ Architecture

The Web app (`bansos-covid`) is built using **Vue 3** (Options API) along with **Vite** and separated business rules:

- **State Management & Logic**: Logic for forms and API data is extracted into distinct model classes (`Person` and `Location`). This mimics an MVC/MVVM pattern on the frontend and keeps components lightweight.
- **UI Components**: Reusable form components (`FormInput`) designed to handle different types of input methods cleanly.
- **Styling**: Tailwind CSS integration for straightforward styling and maintaining UI consistency.

### Project Structure

```
bansos-covid/
├── public/                 # Static assets
├── src/
│   ├── assets/             # Images and design files
│   ├── components/         # Reusable UI Components (e.g., FormInput.vue)
│   ├── models/             # Business logic & API interactions (Person.js, Location.js)
│   ├── App.vue             # Main Application View & Form assembly
│   └── main.js             # Vue App Entry Point
├── package.json            # Dependencies & Scripts
├── tailwind.config.js      # Tailwind Configuration
└── vite.config.js          # Vite Configuration
```

## 🚀 Installation & Quick Start

1.  **Install Dependencies**
    ```bash
    npm install
    ```
    *Alternatively, you can use `yarn install`, `pnpm install`, or `bun install`.*

2.  **Start Development Server**
    From the root directory:
    ```bash
    npm run dev
    ```
    Access the application at the URL displayed in your terminal (usually `http://localhost:5173`).

## 📄 License
Private project for technical assessment.
