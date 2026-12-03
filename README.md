# Fin-Habit-Project
fintech personal-finance wealth-tracker habit-tracker reactjs nodejs expressjs tailwindcss mongodb postgresql chartjs full-stack
# 💰 FinHabit — Financial Habit Builder & Wealth Growth Tracker

**FinHabit** is a full-stack personal finance and behavioral wealth-building web application designed specifically for **students and young professionals** starting their financial journey. 

While traditional finance apps focus solely on expense logging or stock charts, **FinHabit** bridges the gap between **daily financial discipline** (habit streaks, XP rewards, smart reminders, 50/30/20 budgeting) and **long-term wealth growth** (savings milestones and compounding projections).

---

## ✨ Key Features

### 👤 User Flow (Student & Young Professional Portal)
- **Authentication (Register / Login):** Secure onboarding flow for new and returning users with multi-currency support (`₹ INR`, `$ USD`, `€ EUR`).
- **Financial Profile Setup:** Personalizes life stage (University Student, Early-Career Professional, Freelancer), monthly income baseline, starting net wealth, target savings rate, and investment risk profile.
- **Income & Expense Tracker (50/30/20 Rule):** Log inflows and outflows categorized into **Needs (50%)**, **Wants (30%)**, and **Savings/Investments (20%)** with real-time ledger filtering.
- **Financial Habit Builder:** Create daily, weekly, or monthly money habits with reminder schedules, streak counters, and Builder XP progression.
- **Savings Goals & Milestones:** Set target amounts and deadlines for emergency funds, upskilling, or index portfolios with instant deposit boosts.
- **Interactive Dashboard & Progress Charts:** Real-time visualizations for **Net Wealth Growth & Compounding Projections**, **50/30/20 Budget Allocation**, and **Weekly Habit Consistency (%)**.
- **Support & Feedback Submission:** In-app ticketing to submit feature requests or report sync issues directly to administrators.

### 🛡️ Admin Flow (Operations & Governance Console)
- **Manage Users:** Search registered accounts, view net worth and habit streaks, and activate or suspend user accounts.
- **Monitor Financial Tracking Activity:** Real-time audit log tracking income entries, expense logs, habit completions, and goal updates across the platform.
- **Generate Usage Analytics:** Interactive cohort distribution and engagement charts with one-click **CSV Analytics Export**.
- **Handle Feedback & Issues:** Review, respond to, and resolve user-submitted support tickets and bug reports.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript (ES6+), React.js, Tailwind CSS, Chart.js, Lucide Icons
- **Backend:** Node.js, Express.js (RESTful API architecture)
- **Database:** PostgreSQL / MongoDB
- **Media & Report Storage:** AWS S3 / Cloud Storage (for downloadable CSV/JSON financial & analytics reports)
- **Deployment:** Vercel / Render / AWS

---

## 📂 Recommended Repository Structure

```text
finhabit-wealth-tracker/
├── client/                     # React.js + Tailwind CSS Frontend
│   ├── public/
│   │   └── index.html          # Standalone interactive prototype
│   ├── src/
│   │   ├── components/         # Dashboard, HabitTracker, CashFlow, Goals, AdminConsole
│   │   ├── context/            # Auth & Currency state management
│   │   ├── App.jsx             # Main React application
│   │   └── main.jsx
│   └── package.json
├── server/                     # Node.js + Express.js Backend
│   ├── config/                 # DB connection (PostgreSQL / MongoDB)
│   ├── controllers/            # Auth, Transactions, Habits, Goals, Admin logic
│   ├── models/                 # User, Transaction, Habit, Goal, Ticket schemas
│   ├── routes/                 # /api/auth, /api/transactions, /api/habits, /api/admin
│   └── server.js
├── .env.example                # Environment variable template
└── README.md[projectu1.html](https://github.com/user-attachments/files/35823015/projectu1.html)
