# 🏡 ALX Listing App

An **Airbnb clone** project built with **Next.js**, **TypeScript**, and **Tailwind CSS**.  
The goal of this project is to create a well-structured, scalable, and maintainable codebase for a property listing application — starting with the listing page and reusable UI components.

---

## 🚀 Project Objective

This project sets up the **foundation** for the Airbnb clone by:
- Creating a **Next.js** application with **TypeScript** integration.
- Configuring **ESLint** for code consistency and quality.
- Setting up **Tailwind CSS** for styling and responsive design.
- Establishing a **clear folder structure** for scalability and maintainability.

---

## 🧱 Project Structure

Below is the main directory structure for this project:

```
alx-listing-app/
│
├── components/
│   └── common/
│       ├── Button.tsx        # Reusable button component (e.g., Book Now, Details)
│       └── Card.tsx          # Reusable card component for displaying property info
│
├── interfaces/
│   └── index.ts              # TypeScript interfaces (e.g., CardProps, ButtonProps)
│
├── constants/
│   └── index.ts              # Central location for constants (API URLs, config, etc.)
│
├── public/
│   └── assets/               # Stores images, icons, and SVGs for the app
│
├── pages/
│   └── index.tsx             # Entry point (homepage) of the Next.js app
│
├── styles/
│   └── globals.css           # Global styles and Tailwind imports
│
├── tailwind.config.js        # Tailwind CSS configuration
├── tsconfig.json             # TypeScript configuration
├── package.json              # Project dependencies and scripts
└── README.md                 # Project documentation
```

---

## ⚙️ Setup & Installation

Follow these steps to get the project running locally:

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/<your-username>/alx-listing-app.git
cd alx-listing-app
```

### 2️⃣ Install Dependencies
```bash
npm install
```

### 3️⃣ Run the Development Server
```bash
npm run dev
```

### 4️⃣ Open in Browser
Navigate to:
```
http://localhost:3000
```

If everything is set up correctly, your **Next.js app** should be running without errors.

---

## 🎨 Tailwind CSS Configuration

Ensure your **`tailwind.config.js`** file includes:

```js
module.exports = {
  content: [
    './pages/**/*.{ts,tsx}',
    './components/**/*.{js,ts,jsx,tsx}',
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

And your **`styles/globals.css`** should contain only:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

## 🧩 Components Overview

### `Card.tsx`
A reusable component for displaying property listings, including images, descriptions, and pricing.

### `Button.tsx`
A customizable button used throughout the app (e.g., for booking or viewing details).

---

## 🧠 Interfaces
Defined in `interfaces/index.ts`, these TypeScript interfaces (like `CardProps` and `ButtonProps`) help ensure strong typing and predictable component behavior.

---

## 🔧 Constants
Stored in `constants/index.ts`, constants like API URLs, configuration settings, and text labels are managed here for maintainability and consistency.

---

## 🖼️ Assets
All images, icons, and SVGs used across the project should be placed under:
```
public/assets/
```
Organize files logically (e.g., `/images`, `/icons`, `/logos`).

---

## ✅ Verification

Once setup is complete, verify your project runs successfully:
```bash
npm run dev
```
Then visit:
```
http://localhost:3000
```
You should see the default Next.js page confirming a successful setup.

---

## 📚 Technologies Used

- **Next.js** (Pages Router)
- **TypeScript**
- **Tailwind CSS**
- **ESLint**

---

## 📁 Repository

**GitHub Repository:**  
[https://github.com/<your-username>/alx-listing-app](https://github.com/<your-username>/alx-listing-app)

---

### 👨‍💻 Author
**Hopewell Olayinka Olaoluwa**  
_Email:_ [olayinkahopewell@gmail.com](mailto:olayinkahopewell@gmail.com)  
_Location:_ Lagos, Nigeria


This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/pages/api-reference/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `pages/index.tsx`. The page auto-updates as you edit the file.

[API routes](https://nextjs.org/docs/pages/building-your-application/routing/api-routes) can be accessed on [http://localhost:3000/api/hello](http://localhost:3000/api/hello). This endpoint can be edited in `pages/api/hello.ts`.

The `pages/api` directory is mapped to `/api/*`. Files in this directory are treated as [API routes](https://nextjs.org/docs/pages/building-your-application/routing/api-routes) instead of React pages.

This project uses [`next/font`](https://nextjs.org/docs/pages/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn-pages-router) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/pages/building-your-application/deploying) for more details.
