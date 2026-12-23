# Finance Dashboard

Finance Dashboard is a modern, responsive, and full-stack personal finance application built to help users seamlessly manage their wallets, track transactions, and monitor invoices. It features a premium user interface with robust dark mode support, built carefully using the latest Next.js 16, React 19, and Tailwind CSS tools.

## ✨ Features

- **Personalized Dashboard:** A high-level overview of working capital, total balance, total spending, and accumulated income.
- **Dynamic Data Visualization:** Interactive Area Charts (powered by Recharts) that visualize income versus expenses across multiple timeframes (7 days, 30 days, 365 days).
- **Wallet Management:** Complete user-tied wallet architecture built on top of MongoDB to track balances safely in different currencies.
- **Transaction Logs:** Track everyday income and expenses, seamlessly integrated with search and filtering for easy tracking.
- **Invoice Tracking:** Manage client invoices with `pending`, `paid`, and `unpaid` statuses. Easily keep track of scheduled or upcoming inbound transfers natively linked to transactions.
- **Secure Authentication:** Complete authentication system implemented with `next-auth` and secure `bcryptjs` hashing.
- **Premium UI & Responsiveness:** Built on `shadcn/ui` with highly responsive mobile-friendly skeleton loaders, optimized layouts, and a meticulously crafted Dark Mode experience.

## 🛠️ Technology Stack

- **Framework:** [Next.js 16](https://nextjs.org/) (App Directory structure)
- **Library:** [React 19](https://react.dev/)
- **Database:** [MongoDB](https://www.mongodb.com/) & [Mongoose](https://mongoosejs.com/)
- **Authentication:** [NextAuth.js](https://next-auth.js.org/)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/) & [Lucide Icons](https://lucide.dev/)
- **Components:** [shadcn/ui](https://ui.shadcn.com/) (Radix Primitives)
- **Charts:** [Recharts](https://recharts.org/)
- **Forms & Validation:** `react-hook-form` & `zod`
- **Drag & Drop:** `@dnd-kit/core`

## 📂 Project Structure

- `/app`: Contains all Next.js App Router endpoints, API routes, and full-page layouts (Authorized wrappers, dashboards, transactions pages, etc.). 
- `/components`: Includes custom UI elements, layout wrappers, and robust reusable `shadcn/ui` components.
- `/models`: Mongoose schemas defining our foundational models (`User`, `Wallet`, `Transaction`, `Invoice`).
- `/lib`: Helper functions, MongoDB connection configurations, and middleware (e.g., wallet redirection logic).
- `/types`: Contains TypeScript declarations and definitions (like extended NextAuth types).
- `/hooks`: Custom React hooks (like responsive layout listeners).

## 🚀 Getting Started

Follow these steps to run the application locally.

### Prerequisites

Ensure you have [Node.js](https://nodejs.org/) installed along with `npm`, `yarn`, or `pnpm`.
You will also need a running **MongoDB** database (Atlas or local).

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/finance-dashboard.git
   cd finance-dashboard
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. Setup your environment variables:
   Create a `.env.local` file in the root directory and configure the appropriate keys based on your environment needs:
   ```env
   MONGODB_URI=your_mongodb_connection_string
   NEXTAUTH_SECRET=your_super_secret_auth_string
   NEXTAUTH_URL=http://localhost:3000
   ```

4. Start the development server using Turbopack:
   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. Open your browser and navigate to [http://localhost:3000](http://localhost:3000) to view the application.

## 🤝 Contributing

Contributions are always welcome. Please ensure that you map any database schema additions properly to the `models` folder and adhere to the strict typing guidelines inside `types`.