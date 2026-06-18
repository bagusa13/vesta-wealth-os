# VESTA | Wealth Operating System 🪙

**VESTA** is a premium, futuristic personal wealth and portfolio management application. It features a sleek dark-themed interface designed to track assets, manage Dollar Cost Averaging (DCA), monitor debts, plan financial goals, and visualize portfolio distributions with dynamic glowing charts.

---

## 🌟 Premium Features

*   **👁️ Incognito Mode (Mask Balances)**: Instantly mask all financial statistics, portfolio values, transaction amounts, and chart labels with a single click. (Public market tickers in the header remain visible for reference).
*   **💱 Global Currency Switcher**: Toggle dynamically between **Rupiah (IDR)** and **US Dollar (USD)** across all tables, cards, stats, and charts using real-time API exchange rates.
*   **📈 Bitcoin DCA Assistant**: Accurately track recurring crypto investments. Features a **Smart Buy Recommendation** widget that suggests increasing allocation multipliers during market drawdowns, with interactive visual impact simulations.
*   **💼 Unified Portfolio Tracker**: Automatically merges manual spot crypto/gold allocations with DCA logs to calculate accurate unified averages, ROI, and asset weighting distributions.
*   **🔔 Live Active Notification Center**: Computes real-time warnings for overdue/upcoming debts, milestone updates on financial goals (e.g. 75% or 100% completion), and market DCA buying opportunities.
*   **📊 Cyberpunk Laser Glow Charts**: Customized Recharts components rendering responsive Area, Bar, Line, and Pie allocations with premium glowing SVG filters.
*   **📱 Progressive Web App (PWA)**: Fully installable as a native app on mobile or desktop devices with service worker offline assets caching.
*   **💾 Accidental Delete Safeguards**: Confirmation prompts on all destructive actions to protect user portfolio history.

---

## 🛠️ Tech Stack

*   **Framework**: Next.js (App Router)
*   **Styling**: Tailwind CSS & Vanilla CSS custom modules
*   **Animations**: Motion (Framer Motion)
*   **Database & Auth**: Firebase (Authentication & Cloud Firestore)
*   **Charts**: Recharts (Custom SVG Layering)
*   **Icons**: Lucide React
*   **Date Formatting**: date-fns

---

## 🚀 Setup & Installation

Follow these steps to run the project locally:

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/vesta-wealth-os.git
cd vesta-wealth-os
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure Environment Variables
Copy the template environment file to create your local config:
```bash
cp .env.example .env.local
```
Open `.env.local` and enter your Firebase project credentials. (If left blank, the app will run in fallback simulation mode with demo data).

### 4. Run the Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser to explore the dashboard.

### 5. Build for Production
```bash
npm run build
npm start
```
