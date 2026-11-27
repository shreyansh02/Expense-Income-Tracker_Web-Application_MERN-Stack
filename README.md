# 💰 Expense & Income Tracker

A full-stack web application built using the **MERN Stack (MongoDB, Express.js, React.js, and Node.js)** to help users manage, track, and monitor their income and expenses.

The application provides a centralized platform for recording financial transactions and keeping track of personal finances.

## 🚀 Features

- **Income Management:** Record and manage income transactions.
- **Expense Management:** Add, update, and manage daily expenses.
- **Transaction Tracking:** Maintain a record of financial transactions.
- **Category Management:** Organize financial transactions into categories.
- **Financial Overview:** Monitor income and expenses to understand spending patterns.
- **Responsive Interface:** Access the application through a user-friendly web interface.
- **RESTful APIs:** Backend APIs for handling application operations and data management.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| MongoDB | NoSQL database |
| Express.js | Backend web framework |
| React.js | Frontend user interface |
| Node.js | Backend runtime environment |
| JavaScript | Application development |

## 📁 Project Structure

```text
Expense-Income-Tracker/
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── config/
│   └── server.js
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   └── App.js
│   └── package.json
│
└── README.md
```

*Note: The directory structure above is illustrative. Adjust it to match the actual source folders.*

## ⚙️ Installation & Setup

Follow these steps to run the application locally.

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- [MongoDB](https://www.mongodb.com/)
- npm (Node Package Manager)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/shreyansh02/Expense-Income-Tracker_Web-Application_MERN-Stack.git
```

Navigate to the project directory:

```bash
cd Expense-Income-Tracker_Web-Application_MERN-Stack
```

### 2. Setup Backend

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Configure the environment variables in a `.env` file according to your backend configuration.

Example:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

Start the backend server:

```bash
npm start
```

### 3. Setup Frontend

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend application:

```bash
npm start
```

The frontend and backend should now be running locally.

*Note: The start commands and environment variable names should be verified against the respective package.json and backend configuration files.*

## 🔌 API Overview

The backend exposes RESTful APIs to support application functionality, including:

- Managing income transactions.
- Managing expense transactions.
- Retrieving financial records.
- Updating and deleting transactions.

## 🔮 Future Enhancements

- Interactive financial analytics and visualizations.
- Monthly and yearly expense reports.
- Budget planning and spending limits.
- Export financial reports in CSV/PDF format.
- Improved authentication and user management.

## 🤝 Contributing

Contributions, suggestions, and feature requests are welcome.

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

## 👨‍💻 Author

**Shreyansh Tripathi**

- GitHub: [@shreyansh02](https://github.com/shreyansh02)

---

⭐ If you find this project useful, consider giving it a star!
