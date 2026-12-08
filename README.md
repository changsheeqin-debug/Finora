# Finora – Personal Finance Management System

A full-stack personal finance management web application designed to help users track their income and expenses, monitor spending habits, and manage personal savings goals.

Finora provides an interactive dashboard that gives users a clearer overview of their financial activities through visual summaries and transaction records.

## Features

- **Dashboard** – View financial summaries and visualise income, expenses, and spending breakdowns.
- **Transaction Management** – Add, edit, delete, and manage income and expense records.
- **Savings Goals** – Create savings goals, monitor progress, and track target amounts.
- **User Authentication** – Register, log in, and manage user accounts.
- **Password Reset** – Reset forgotten passwords through email verification links.
- **Account Management** – Manage user profiles and account settings.
- **Theme Customisation** – Switch between light and dark modes.
- **Responsive Interface** – Access the application through different screen sizes.

## Screenshots

_Add screenshots of your application here._

| Dashboard | Transactions |
|---|---|
| Add dashboard screenshot | Add transactions screenshot |

| Savings Goals | Settings |
|---|---|
| Add savings screenshot | Add settings screenshot |

## Technology Stack

**Frontend**
- React.js
- JavaScript
- HTML5
- CSS3

**Backend**
- Node.js
- Express.js
- RESTful APIs

**Database**
- MySQL

**Tools**
- Git
- GitHub
- Visual Studio Code
- MySQL Workbench

## System Architecture

Finora follows a client-server architecture:

1. **Frontend:** React handles the user interface and user interactions.
2. **Backend:** Node.js and Express.js process requests and provide RESTful API endpoints.
3. **Database:** MySQL stores user accounts, transactions, savings goals, and related information.

## Installation and Setup

### Prerequisites
- Node.js and npm
- MySQL Server
- Git

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
cd finora
```

### 2. Install dependencies

Install the frontend and backend dependencies separately:

```bash
cd frontend
npm install
```

```bash
cd ../backend
npm install
```

_Change the folder names above if your actual project structure is different._

### 3. Configure environment variables

Create the required `.env` files for the frontend and backend.

Configure your database connection and other required settings according to the backend configuration.

For password reset functionality, configure:

```env
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASSWORD=
SMTP_FROM=
FRONTEND_URL=http://localhost:5173
```

Do not commit actual credentials or passwords to GitHub.

### 4. Set up the database

Create the Finora MySQL database and import the database schema.

Apply the password reset migration:

```sql
SOURCE database/migrations/20261104_create_password_reset_tokens.sql;
```

### 5. Run the application

Start the frontend and backend using the development scripts defined in their respective `package.json` files.

## Future Improvements

- Budget planning and spending limits.
- Monthly and yearly financial reports.
- Export transaction records.
- More detailed spending analytics.
- Improved financial insights and recommendations.

## Project Purpose

This project was developed to strengthen my practical experience in full-stack web development, including frontend development, backend API integration, database management, authentication, and responsive user interface design.

---

**Developed by:** [Your Name]  
**Project:** Finora – Personal Finance Management System
