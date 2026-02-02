# 🛍️ Forever – Full Stack E-Commerce Web Application

A **full-stack MERN e-commerce application** with a modern UI, complete shopping flow, admin dashboard, and payment gateway integration.

🔗 **Project Repository:**  
https://github.com/vedantPankar/Forever-Ecomm-Project

---

## 🚀 Features

### 👤 User Side
- Browse products by **category & type**
- Product listing & product detail pages
- Select **size variants**
- Add / remove items from cart
- Dynamic cart total & shipping calculation
- Checkout with delivery information
- Multiple payment options:
  - 💳 Stripe
  - 💰 Razorpay
  - 🚚 Cash on Delivery
- Responsive & clean UI

### 🛠️ Admin Panel
- Secure admin dashboard
- Add new products with:
  - Multiple images
  - Category & sub-category
  - Sizes
  - Price
  - Bestseller option
- View all products
- Delete products
- View orders (extendable)

---

## 🧩 Tech Stack

### Frontend
- React.js
- Vite
- React Router
- Context API
- CSS / Modern UI

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose

### Payments
- Stripe
- Razorpay

### Tools & Services
- Cloudinary (image upload)
- JWT Authentication
- REST APIs

---

## 📸 Screenshots

<img width="800" height="533" alt="image" src="https://github.com/user-attachments/assets/aa609950-9f1e-44cc-b20e-caa5c16608ca" />


---

## 📂 Project Structure

│
├── admin/ # Admin Panel (React)
├── frontend/ # User Frontend (React)
├── backend/ # Node + Express API
│ ├── models/
│ ├── routes/
│ ├── controllers/
│ ├── middleware/
│ └── config/
│
└── README.md

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

git clone https://github.com/vedantPankar/Forever-Ecomm-Project.git

cd Forever-Ecomm-Project

---

### 2️⃣ Backend Setup
cd backend
npm install

Create a `.env` file:
PORT=5000
MONGO_URI=your_mongodb_url
JWT_SECRET=your_jwt_secret
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_key
CLOUDINARY_API_SECRET=your_secret
STRIPE_SECRET_KEY=your_stripe_key
RAZORPAY_KEY_ID=your_razorpay_id
RAZORPAY_KEY_SECRET=your_razorpay_secret

Run backend:

---

### 3️⃣ Frontend Setup
cd frontend
npm install
npm run dev

---

### 4️⃣ Admin Panel Setup
cd admin
npm install
npm run dev

---

## 🧠 Learning Outcomes
- Built a **real-world MERN stack project**
- Implemented **secure authentication**
- Integrated **multiple payment gateways**
- Designed **admin & user architecture**
- Improved **project scalability & structure**

---

## ✨ Future Enhancements
- User authentication (login/signup)
- Order history for users
- Admin order status management
- Product reviews & ratings
- Wishlist feature

---

## 👨‍💻 Author

**Vedant Pankar**  
- MERN Stack Developer  
- GitHub: https://github.com/vedantPankar  
- Email: vedantpankar2@gmail.com

---

## ⭐ Support

If you like this project, don’t forget to **star ⭐ the repository**!

