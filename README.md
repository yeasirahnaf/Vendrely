# Vendrely 🛍️

A modern, feature-rich **multi-vendor ecommerce frontend** built with React that provides an intuitive shopping experience for customers, vendors, and administrators.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![React](https://img.shields.io/badge/React-18+-61DAFB?logo=react)
![Tailwind](https://img.shields.io/badge/Tailwind-3+-38B2AC?logo=tailwind-css)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [User Interfaces](#user-interfaces)
- [Key Features](#key-features)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## 🎯 Overview

**Vendrely** is a comprehensive multi-vendor ecommerce frontend application that provides:
- **Customer Portal** - Browse products, manage cart, and track orders
- **Vendor Dashboard** - Manage products, inventory, and view analytics
- **Admin Panel** - Oversee marketplace operations and vendor management

The application features a modern, responsive design with advanced UI/UX patterns, state management with Redux, and seamless integration capabilities with backend APIs.

---

## ✨ Features

### For Customers
- 🔍 **Advanced Product Search & Filtering** - Smart search with category and price filters
- 🛒 **Shopping Cart Management** - Add, update, and manage cart items
- 💳 **Checkout Flow** - Multi-step checkout with address and payment forms
- 📦 **Order Tracking** - View order history and track deliveries
- ⭐ **Reviews & Ratings** - Browse and submit product reviews
- 👤 **User Profile** - Manage personal information and addresses
- 🎨 **Responsive Design** - Seamless experience across all devices

### For Vendors
- 🏪 **Vendor Dashboard** - Comprehensive analytics and sales insights
- 📦 **Product Management** - Add, edit, and organize products with rich media
- 📊 **Inventory Tracking** - Monitor stock levels and low-stock alerts
- 💰 **Order Management** - View and process customer orders
- 📈 **Sales Analytics** - Interactive charts showing revenue and trends
- 🎨 **Store Customization** - Personalize store appearance
- 📱 **Mobile-Optimized** - Manage store on the go

### For Administrators
- 🎛️ **Admin Dashboard** - Platform-wide metrics and KPIs
- 👥 **Vendor Management** - Approve and monitor vendor accounts
- 🔧 **Platform Configuration** - Manage categories and settings
- 📊 **Analytics & Reporting** - Comprehensive platform insights
- 🛡️ **User Management** - Control user access and permissions
- 💸 **Commission Tracking** - Monitor vendor commissions

---

## 🛠️ Tech Stack

### Core Technologies
- **React 18+** - Modern UI library with hooks and functional components
- **TypeScript** - Type-safe JavaScript for better developer experience
- **React Router v6** - Client-side routing and navigation
- **Redux Toolkit** - Predictable state management
- **Tailwind CSS** - Utility-first CSS framework
- **Vite** - Next-generation frontend build tool

### UI & Components
- **@headlessui/react** - Accessible, unstyled UI components
- **@heroicons/react** - Beautiful hand-crafted SVG icons
- **React Hot Toast** - Elegant notifications
- **Recharts** - Composable charting library
- **React Dropzone** - Drag-and-drop file uploads

### Forms & Validation
- **Formik** - Form state management
- **Yup** - Schema validation

### Data Fetching
- **Axios** - Promise-based HTTP client
- **@tanstack/react-query** - Powerful data synchronization

### Development Tools
- **Vite** - Next-generation frontend build tool
- **ESLint** - Code quality and consistency
- **Prettier** - Code formatting
- **PostCSS** - CSS transformations

---

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn** - Package manager
- **Git** - Version control

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yeasirahnaf/Vendrely.git
   cd Vendrely
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

### Environment Variables

Create a `.env` file in the root directory:

```env
# API Configuration (when backend is ready)
VITE_API_URL=http://localhost:5000/api

# Stripe (for payment integration)
VITE_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key

# Google Analytics (optional)
VITE_GA_TRACKING_ID=your_ga_tracking_id

# App Configuration
VITE_APP_NAME=Vendrely
VITE_APP_URL=http://localhost:3000
```

### Running the Application

1. **Start the development server**
   ```bash
   npm run dev
   ```
   The application will open at `http://localhost:5173`

2. **Build for production**
   ```bash
   npm run build
   ```

3. **Preview production build**
   ```bash
   npm run preview
   ```

---

## 📁 Project Structure

```
Vendrely/
├── public/                    # Static assets
│   ├── images/
│   └── favicon.ico
├── src/
│   ├── assets/               # Images, fonts, icons
│   ├── components/           # Reusable UI components
│   │   ├── common/           # Shared components
│   │   │   ├── Button.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Modal.tsx
│   │   │   └── Loader.tsx
│   │   ├── layout/           # Layout components
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   └── Sidebar.tsx
│   │   └── product/          # Product components
│   │       ├── ProductCard.tsx
│   │       ├── ProductGrid.tsx
│   │       ├── ProductFilters.tsx
│   │       └── ProductDetails.tsx
│   ├── pages/                # Page components
│   │   ├── customer/         # Customer-facing pages
│   │   │   ├── Home.tsx
│   │   │   ├── Products.tsx
│   │   │   ├── ProductDetail.tsx
│   │   │   ├── Cart.tsx
│   │   │   ├── Checkout.tsx
│   │   │   ├── Orders.tsx
│   │   │   └── OrderDetail.tsx
│   │   ├── vendor/           # Vendor dashboard
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Products.tsx
│   │   │   ├── AddProduct.tsx
│   │   │   ├── Orders.tsx
│   │   │   ├── Analytics.tsx
│   │   │   └── Profile.tsx
│   │   ├── admin/            # Admin panel
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Vendors.tsx
│   │   │   ├── Users.tsx
│   │   │   ├── Categories.tsx
│   │   │   └── Settings.tsx
│   │   └── auth/             # Authentication
│   │       ├── Login.tsx
│   │       ├── Register.tsx
│   │       └── ForgotPassword.tsx
│   ├── redux/                # Redux store
│   │   ├── store.ts
│   │   ├── hooks.ts
│   │   └── slices/
│   │       ├── authSlice.ts
│   │       ├── productSlice.ts
│   │       ├── cartSlice.ts
│   │       └── orderSlice.ts
│   ├── services/             # API services
│   │   ├── api.ts
│   │   ├── mockData.ts
│   │   ├── authService.ts
│   │   ├── productService.ts
│   │   └── orderService.ts
│   ├── types/                # TypeScript type definitions
│   │   ├── index.ts
│   │   ├── user.types.ts
│   │   ├── product.types.ts
│   │   ├── cart.types.ts
│   │   ├── order.types.ts
│   │   └── vendor.types.ts
│   ├── hooks/                # Custom React hooks
│   │   ├── useAuth.ts
│   │   ├── useCart.ts
│   │   └── useDebounce.ts
│   ├── utils/                # Helper functions
│   │   ├── formatters.ts
│   │   ├── validators.ts
│   │   └── constants.ts
│   ├── styles/               # Global styles
│   │   └── globals.css
│   ├── App.tsx               # Main app component
│   ├── main.tsx              # Entry point
│   └── router.tsx            # Route configuration
├── .env                      # Environment variables
├── .eslintrc.json           # ESLint configuration
├── .prettierrc              # Prettier configuration
├── tsconfig.json            # TypeScript configuration
├── tsconfig.node.json       # TypeScript config for Node
├── index.html               # HTML template
├── package.json             # Dependencies
├── postcss.config.js        # PostCSS configuration
├── tailwind.config.js       # Tailwind configuration
├── vite.config.ts           # Vite configuration
└── README.md                # This file
```

---

## 👥 User Interfaces

### 1. **Customer Portal**
The customer-facing interface provides:
- **Homepage** - Hero section, featured products, categories, testimonials
- **Product Catalog** - Grid/list view with filters and sorting
- **Product Details** - Image gallery, variants, reviews, related products
- **Shopping Cart** - Item management, quantity updates, price summary
- **Checkout** - Multi-step process (shipping, payment, review)
- **Order History** - Track orders and view details
- **User Profile** - Manage account, addresses, preferences

### 2. **Vendor Dashboard**
A comprehensive dashboard for vendors featuring:
- **Overview** - Sales metrics, recent orders, quick stats
- **Product Management** - CRUD operations with rich editor
- **Order Processing** - View and update order statuses
- **Analytics** - Revenue charts, top products, customer insights
- **Store Settings** - Customize store profile and branding
- **Inventory** - Stock tracking and low-stock alerts

### 3. **Admin Panel**
Platform administration interface including:
- **Dashboard** - Platform-wide KPIs and metrics
- **Vendor Management** - Approve/reject applications, monitor vendors
- **User Management** - View and manage all users
- **Category Management** - Organize product categories
- **Platform Settings** - Configure global settings
- **Reports** - Generate comprehensive reports

---

## 🔑 Key Features

### State Management
- **Redux Toolkit** for global state
- **React Query** for server state caching
- **Local Storage** persistence for cart and auth
- **Optimistic updates** for better UX

### Routing & Navigation
- **Protected routes** for authenticated users
- **Role-based routing** (customer, vendor, admin)
- **Lazy loading** for code splitting
- **Breadcrumb navigation**

### Forms & Validation
- **Formik** for form state management
- **Yup** schemas for validation
- **Real-time validation** feedback
- **Multi-step forms** for checkout

### UI/UX Features
- **Responsive design** - Mobile-first approach
- **Dark mode support** - Toggle theme preference
- **Skeleton loaders** - Better perceived performance
- **Infinite scroll** - Seamless product browsing
- **Image optimization** - Lazy loading and compression
- **Animations** - Smooth transitions and micro-interactions

### Search & Filtering
- **Debounced search** - Optimized API calls
- **Multi-criteria filters** - Category, price, rating, vendor
- **Sort options** - Price, popularity, newest
- **URL-based filters** - Shareable filtered views

### Shopping Experience
- **Quick view** - Preview products in modal
- **Variant selection** - Size, color options
- **Stock indicators** - Real-time availability
- **Price calculations** - Tax, shipping, discounts
- **Guest checkout** - No account required

---

## 🎨 Design System

### Color Palette
The application uses a modern, vibrant color scheme defined in Tailwind config:
- **Primary** - Emerald/Teal for main actions
- **Secondary** - Purple/Indigo for accents
- **Neutral** - Gray scale for text and backgrounds
- **Semantic** - Success, warning, error, info colors

### Typography
- **Headings** - Bold, clear hierarchy
- **Body** - Readable font sizes and line heights
- **Code** - Monospace for technical content

### Components
All components follow consistent design patterns:
- **Buttons** - Multiple variants (primary, secondary, outline, ghost)
- **Cards** - Elevated surfaces with hover effects
- **Inputs** - Clear labels, validation states
- **Modals** - Accessible dialogs with backdrop
- **Notifications** - Toast messages for feedback

---

## 🧪 Testing

### Running Tests
```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:coverage
```

### Test Structure
- **Unit tests** - Individual components and utilities
- **Integration tests** - Component interactions
- **E2E tests** - Complete user flows (Cypress/Playwright)

---

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

### Deploy to Vercel
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

### Deploy to Netlify
```bash
# Install Netlify CLI
npm i -g netlify-cli

# Deploy
netlify deploy --prod
```

### Environment Variables
Remember to set environment variables in your hosting platform:
- `VITE_API_URL`
- `VITE_STRIPE_PUBLISHABLE_KEY`
- `VITE_GA_TRACKING_ID`

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/AmazingFeature`)
3. **Commit your changes** (`git commit -m 'Add some AmazingFeature'`)
4. **Push to the branch** (`git push origin feature/AmazingFeature`)
5. **Open a Pull Request**

### Code Style
- Follow ESLint and Prettier configurations
- Use functional components with hooks
- Write meaningful component and variable names
- Add PropTypes or TypeScript types
- Write tests for new features

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 📧 Contact

**Yeasir Ahnaf**
- GitHub: [@yeasirahnaf](https://github.com/yeasirahnaf)
- Email: your.email@example.com
- LinkedIn: [Your LinkedIn Profile](https://linkedin.com/in/yourprofile)

**Project Link:** [https://github.com/yeasirahnaf/Vendrely](https://github.com/yeasirahnaf/Vendrely)

---

## 🙏 Acknowledgments

- [React Documentation](https://reactjs.org/)
- [Redux Toolkit](https://redux-toolkit.js.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Vite](https://vitejs.dev/)
- [Headless UI](https://headlessui.com/)

---

<div align="center">
  Made with ❤️ by Yeasir Ahnaf
</div>
