# 💸 FunPay – Digital Payment & Money Transfer Application

**FunPay** is a full-stack digital payment application designed to provide users with a simple and convenient platform for managing transactions and transferring money between accounts.

The application focuses on essential digital wallet functionalities, including user authentication, account management, balance tracking, and secure money transfers through an intuitive interface.

## ✨ Features

### 🔐 User Authentication
- User registration and login.
- Secure authentication using JWT.
- Protected routes for authenticated users.
- User-specific account access.

### 💰 Digital Wallet Management
- View available wallet balance.
- Access account information.
- Manage personal transaction activities.

### 💸 Money Transfer
- Transfer money between registered users.
- Search or select recipients.
- Validate transaction details.
- Update account balances after successful transactions.

### 📊 Transaction Management
- Maintain transaction records.
- Track money transfers.
- View transaction-related information.

### 🖥️ User Interface
- Clean and intuitive dashboard.
- Responsive user interface.
- Easy navigation between application features.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB |
| Authentication | JSON Web Token (JWT) |
| API Communication | Axios, REST APIs |
| Development Tools | VS Code, Git, GitHub |

## 🏗️ Application Architecture

FunPay follows a client-server architecture.

```text
       User
        |
        v
   React Frontend
        |
        v
    REST APIs
        |
        v
  Node.js + Express
        |
        v
     MongoDB
        |
        v
 User & Transaction Data
```

### Application Workflow

1. Users register or log in to their accounts.
2. The backend validates user credentials.
3. JWT is used to authenticate protected requests.
4. Authenticated users access their wallet dashboard.
5. Users initiate transactions by selecting a recipient and entering an amount.
6. The backend validates the transaction and processes the balance updates.
7. Transaction information is stored in the database.

## 📁 Project Structure

```text
FunPay/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   └── App.jsx
│   │
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── index.js
│
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Node.js
- npm
- MongoDB (local installation or MongoDB Atlas)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/PrashantNegi11/FunPay.git

cd FunPay
```

### 2. Backend Setup

```bash
cd backend

npm install
```

Create a `.env` file inside the backend directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

### 3. Start the Backend

```bash
npm run dev
```

Use the actual development script configured in your backend `package.json`.

### 4. Frontend Setup

Open another terminal:

```bash
cd frontend

npm install

npm run dev
```

The frontend will be accessible at the local URL displayed by Vite.

⭐ If you find this project interesting, consider giving the repository a star!
