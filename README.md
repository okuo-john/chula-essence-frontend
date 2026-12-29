# Chula Essence – Frontend Application

A modern web application frontend built with React and Vite, featuring customer shopping, service booking, product browsing and account management interfaces.

## Overview

Chula Essence provides a customer-facing interface for browsing services and products, managing shopping activities and accessing account-related functionality.

The application uses reusable React components, client-side routing and context-based state management.

## Features

### Customer Experience
- Home page.
- Services browsing.
- Wig and product shopping.
- Individual product detail pages.
- Customer bookings.
- Shopping cart.
- Favourites management.
- Checkout interface.

### Authentication
- Login interface.
- Registration interface.
- Dedicated administrative route handling.

### Application Functionality
- Client-side navigation using React Router.
- Shopping cart state management using React Context.
- Cart quantity updates and item removal.
- Cart subtotal and item count calculations.
- Light and dark theme support.
- Toast notifications for user feedback.
- Scroll-to-top navigation behaviour.

## Technology Stack

| Category | Technology |
|---|---|
| Frontend Library | React 19 |
| Programming Language | JavaScript |
| Build Tool | Vite |
| Styling | Tailwind CSS 4 |
| Routing | React Router |
| HTTP Requests | Axios |
| Icons | Lucide React |
| Notifications | React Toastify |
| State Management | React Context API |

## Project Structure

```text
chula-essence-frontend/
├── public/
├── src/
│   ├── components/
│   │   └── layout/
│   ├── context/
│   │   ├── CartContext.jsx
│   │   └── ThemeContext.jsx
│   ├── pages/
│   │   ├── customer/
│   │   └── auth/
│   ├── routes/
│   │   ├── AppRoutes.jsx
│   │   └── AdminRoute.jsx
│   ├── services/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
└── vite.config.js
```

## Getting Started

### Prerequisites

- Node.js
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/okuo-john/chula-essence-frontend.git
```

### 2. Navigate into the project

```bash
cd chula-essence-frontend
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Vite will provide a local development URL in the terminal.

### 5. Build for production

```bash
npm run build
```

### 6. Preview the production build

```bash
npm run preview
```

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build the application |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview production build |

## Architecture

The application uses a component-based architecture.

- **React Components:** Organise the interface into reusable elements.
- **React Router:** Handles navigation between application pages.
- **Context API:** Manages shared cart and theme state.
- **Axios:** Handles HTTP communication with application services.
- **Vite:** Provides development and production build tooling.

## Future Improvements

- Add screenshots and a live application preview.
- Document backend API integration and environment configuration.
- Add automated frontend tests.
- Improve accessibility and responsive design documentation.
- Document production deployment.

## Author

**Okuo John**

GitHub: [@okuo-john](https://github.com/okuo-john)

---

Built with React, JavaScript and modern frontend development tools.
