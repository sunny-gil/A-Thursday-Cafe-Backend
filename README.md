# A Thursday Cafe - Backend API

![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-black?style=for-the-badge&logo=socket.io&badgeColor=010101)

This is the backend API for **A Thursday Cafe**, designed for handling user authentication, product management, orders, cart functionalities, contact interactions, and real-time notifications. It provides a robust, fast, and optimized server foundation for the cafe's ecosystem.

**Created by: Sunny** 👨‍💻

---

## 🚀 Features & Optimizations

- **Security**: Built-in HTTP header protections using `helmet`.
- **Performance**: Automated payload response compression with `compression`.
- **Real-Time Capabilities**: Integrated `Socket.io` for live order tracking and admin notifications.
- **Robust Routing**: Dedicated modular routes covering all functionalities (auth, products, categories, cart, orders, etc.).
- **Efficient Logging**: Real-time HTTP request logging using `morgan`.
- **Database**: Connects seamlessly with MySQL using connection pooling for optimized query execution.

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed on your machine:
- **Node.js** (v16.x or higher)
- **MySQL Server**
- **Git** (optional, for cloning)

---

## 🛠️ Installation & Setup

1. **Clone the repository** (or download the source code):
   ```bash
   git clone <repository_url>
   cd A-Thursday-Cafe-Backend
   ```

2. **Install dependencies**:
   Run the following command to install all the required Node modules.
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   There is a file named `.env.example` in the root directory. Copy its contents into a new file named `.env` and fill in your actual credentials.
   ```bash
   cp .env.example .env
   ```
   **Important Variables:**
   - `PORT`: (Default: `5000`) The port the server runs on.
   - `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`: Your MySQL connection credentials.
   - `JWT_SECRET`, `JWT_EXPIRES`: Secrets for user authentication.
   - `EMAIL_USER`, `EMAIL_PASS`: SMTP credentials for Nodemailer.

4. **Database Setup**:
   - Ensure your MySQL server is running.
   - Create a database in MySQL matching the `DB_NAME` specified in your `.env` file (e.g., `athursday`).
   - Import the `database/athursday.sql` file into your database to set up all tables and predefined data.

---

## 🏃 Running the Application

### Development Mode
To start the server with automatic restarts on code changes (using `nodemon`):
```bash
npm run dev
```
*The server will start and output: `🚀 A Thursday server running on port 5000`*

### Production Mode
To start the server for production:
```bash
npm start
```

---

## 📁 Project Structure

```text
├── database/            # Contains SQL dump file for DB setup
├── src/
│   ├── assets/          # Static files/uploads
│   ├── config/          # Database and external service configurations
│   ├── controllers/     # Route request handlers
│   ├── middlewares/     # Custom express middlewares (auth, validation)
│   ├── routes/          # API route definitions
│   ├── services/        # Reusable logic, third-party API integrations
│   ├── utils/           # Helper functions
│   └── app.js           # Express App setup, middlewares, routing
├── .env.example         # Template for environment variables
├── package.json         # Project metadata and dependencies
└── server.js            # Main entry point, Http server & Socket.io init
```

---

## 🤝 Contribution & Maintenance
Maintain code quality by ensuring proper API documentation is updated when adding new routes.

**Developer / Creator:** Sunny
