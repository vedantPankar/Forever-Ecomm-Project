# Interview Preparation: Forever Full-Stack E-Commerce Project

Use this doc to explain the project, architecture, and technical decisions in an interview.

---

## 1. Project Overview (30-second pitch)

**What it is:** A full-stack e-commerce web application with a **customer storefront**, **admin panel**, and **REST API backend**. Customers browse products, add to cart, and checkout with COD, Stripe, or Razorpay. Admins manage products and orders.

**Tech stack:**
- **Backend:** Node.js, Express, MongoDB (Mongoose), JWT auth, Cloudinary, Stripe, Razorpay
- **Frontend (store):** React 18, Vite, React Router, Tailwind CSS, Axios, React Toastify
- **Admin:** Same frontend stack (React, Vite, Tailwind), separate app

---

## 2. Architecture & Structure

### Monorepo layout
```
forever-full-stack/
├── backend/          # Express API (port 4000)
├── frontend/         # Customer store (port 5173)
└── admin/            # Admin dashboard (port 5174)
```

### Backend (Express)
- **Entry:** `server.js` — connects MongoDB + Cloudinary, mounts routes, CORS, `express.json()`
- **Routes:** `/api/user`, `/api/product`, `/api/cart`, `/api/order`
- **Layers:** Routes → Controllers → Models; middleware for auth (user + admin) and file upload (Multer)

### Frontend (React)
- **Routing:** React Router — Home, Collection, About, Contact, Product, Cart, Login, PlaceOrder, Orders, Verify
- **State:** `ShopContext` — products, cart, token, search; cart synced with backend when user is logged in
- **API base URL:** `VITE_BACKEND_URL` from `.env`

### Admin
- **Pages:** Login, Add Product, List Products, Orders
- **Auth:** Admin login with email/password from env; JWT payload is `email+password`; `adminAuth` middleware validates that payload

---

## 3. Data Models (MongoDB / Mongoose)

| Model   | Key fields |
|--------|------------|
| **User** | `name`, `email`, `password` (bcrypt), `cartData` (object: `{ productId: { size: quantity } }`) |
| **Product** | `name`, `description`, `price`, `image` (array of URLs), `category`, `subCategory`, `sizes` (array), `bestseller`, `date` |
| **Order** | `userId`, `items`, `amount`, `address`, `status`, `paymentMethod`, `payment` (boolean), `date` |

**Design choices:**
- Cart stored on user document (`cartData`) — no separate Cart collection; cart is keyed by product id and size.
- Product images are Cloudinary URLs stored in an array (up to 4 per product).
- Order stores snapshot of `items` and `address`; `payment` tracks whether online payment succeeded.

---

## 4. Authentication & Authorization

### User auth
- **Register:** Validate email (validator), password length ≥ 8, bcrypt hash (salt 10), save user, return JWT.
- **Login:** Find user by email, `bcrypt.compare`, return JWT.
- **JWT:** Signed with `JWT_SECRET`; payload `{ id: user._id }`.
- **Usage:** Sent in `token` header; `authUser` middleware verifies and sets `req.body.userId`.

### Admin auth
- **Login:** Compare `email` and `password` to `ADMIN_EMAIL` and `ADMIN_PASSWORD` from env; no DB. Token = `jwt.sign(email+password, JWT_SECRET)`.
- **Middleware:** `adminAuth` verifies JWT and checks decoded value equals `ADMIN_EMAIL + ADMIN_PASSWORD`; used on product add/remove and order list/status.

### Security points to mention
- Passwords hashed with bcrypt (user only; admin is env-based).
- Sensitive config in `.env` (MongoDB URI, JWT secret, Cloudinary, Stripe, Razorpay, admin creds).
- Protected routes: cart and order APIs use `authUser`; product add/remove and order admin APIs use `adminAuth`.

---

## 5. API Endpoints (summary)

| Area    | Method | Endpoint | Auth   | Purpose |
|---------|--------|----------|--------|---------|
| User    | POST   | `/api/user/register` | — | Register |
| User    | POST   | `/api/user/login`    | — | Login |
| User    | POST   | `/api/user/admin`    | — | Admin login |
| Product | GET    | `/api/product/list`   | — | List all products |
| Product | POST   | `/api/product/single` | — | Get one product (body: `productId`) |
| Product | POST   | `/api/product/add`    | Admin | Add product (multipart: images + body) |
| Product | POST   | `/api/product/remove` | Admin | Delete product (body: `id`) |
| Cart    | POST   | `/api/cart/get`      | User | Get cart |
| Cart    | POST   | `/api/cart/add`      | User | Add item (body: `itemId`, `size`) |
| Cart    | POST   | `/api/cart/update`   | User | Update quantity |
| Order   | POST   | `/api/order/place`   | User | COD order |
| Order   | POST   | `/api/order/stripe`  | User | Create Stripe checkout |
| Order   | POST   | `/api/order/razorpay`| User | Create Razorpay order |
| Order   | POST   | `/api/order/verifyStripe`  | User | Confirm Stripe payment |
| Order   | POST   | `/api/order/verifyRazorpay`| User | Confirm Razorpay payment |
| Order   | POST   | `/api/order/userorders`   | User | Get my orders |
| Order   | POST   | `/api/order/list`    | Admin | All orders |
| Order   | POST   | `/api/order/status`  | Admin | Update order status |

---

## 6. Payment Flow

- **COD:** Order created with `payment: false`, no gateway.
- **Stripe:** Order created → Stripe Checkout Session with line items (products + delivery) → redirect to Stripe → success/cancel redirect to `/verify?success=true|false&orderId=...` → frontend calls `verifyStripe`; on success, set `payment: true` and clear cart.
- **Razorpay:** Order created → Razorpay order created (amount in paise) → frontend completes payment → frontend calls `verifyRazorpay` with `razorpay_order_id`; backend fetches order from Razorpay, if `status === 'paid'` then update order and clear cart.

**Interview tip:** You can say you integrated two payment gateways (Stripe and Razorpay) and handled success/failure and cart cleanup consistently.

---

## 7. File Upload (Products)

- **Multer:** `diskStorage` with `filename: file.originalname`; used with `upload.fields([image1, image2, image3, image4])`.
- **Cloudinary:** In `addProduct`, each file is uploaded via `cloudinary.uploader.upload(item.path)`; `secure_url` stored in product `image` array.
- **Flow:** Admin submits product form (multipart) → `adminAuth` → `upload.fields` → `addProduct` reads `req.files` and `req.body`, uploads to Cloudinary, saves product with image URLs.

---

## 8. Frontend Highlights

- **ShopContext:** Central state for products, cart, token, search; `getProductsData()` on load; when token exists (or from localStorage), `getUserCart(token)` syncs cart from API; `addToCart` / `updateQuantity` update local state and call API when logged in.
- **Cart structure:** Same as backend: `cartItems[productId][size] = quantity`; totals computed by iterating and matching product price from `products`.
- **Env:** Frontend uses `VITE_BACKEND_URL` for all API calls (e.g. `axios.get(backendUrl + '/api/product/list')`).

---

## 9. Deployment / Run

- **Local:** Backend first (`npm run server` in backend), then frontend (`npm run dev` in frontend), then admin (`npm run dev` in admin). Backend default port 4000; frontend 5173; admin 5174.
- **Backend env:** `MONGODB_URI`, `JWT_SECRET`, Cloudinary (name, key, secret), optional Stripe/Razorpay, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `PORT`.
- **Vercel:** `backend/vercel.json` suggests serverless deployment for the API.

---

## 10. Possible Interview Questions & Answers

**Q: How did you implement authentication?**  
JWT for both users and admin. Users: register/login with bcrypt-hashed passwords; token payload is user id; sent in `token` header. Admin: credentials from env; token payload is email+password string; middleware verifies JWT and that decoded value matches env.

**Q: Where is the cart stored?**  
Cart is stored on the User document as `cartData` — an object mapping productId to `{ size: quantity }`. Frontend keeps a copy in context and syncs with backend when the user is logged in.

**Q: How do you secure admin routes?**  
Admin login returns a JWT whose payload is the concatenated admin email and password. `adminAuth` middleware verifies the JWT and checks that the decoded payload equals the same concatenation from env; only then are product add/remove and order list/status allowed.

**Q: How does Stripe integration work?**  
We create an order with `payment: false`, then create a Stripe Checkout Session with line items (products + delivery). User is redirected to Stripe; on return we use the `success` query param and call `verifyStripe` to set `payment: true` and clear the cart, or delete the order on failure.

**Q: Why MongoDB / Mongoose?**  
Document model fits the product (flexible schema for sizes, images, categories) and cart (nested object). Mongoose gives schema validation, middleware, and a clean API; we use it for User, Product, and Order.

**Q: How is the frontend connected to the backend?**  
React apps call the backend via Axios using `VITE_BACKEND_URL`. Auth is done by sending the JWT in the `token` header. ShopContext handles loading products and cart and calling the relevant endpoints.

**Q: How do you handle product images?**  
Admin uploads up to 4 images via multipart form; Multer saves temporarily; we upload each file to Cloudinary and store the returned `secure_url` in the product’s `image` array in MongoDB.

---

## 11. What You Could Improve (shows critical thinking)

- **Admin auth:** Store admin users in DB with hashed passwords and a role flag instead of env comparison; or use a proper payload (e.g. `{ id, role: 'admin' }`) instead of signing email+password.
- **Cart for guests:** Persist cart in localStorage and merge with user cart on login so guests don’t lose cart.
- **Validation:** Use something like express-validator or Zod for request body validation and consistent error messages.
- **Error handling:** Central error middleware and structured error responses (code + message).
- **Stripe/Razorpay:** Stripe webhooks for payment confirmation instead of relying only on redirect; similar server-side verification for Razorpay where applicable.
- **Product removal:** When deleting a product, consider clearing references in user carts or handling missing products in cart/order display.

Use this document to walk through the project end-to-end and to answer architecture, auth, payments, and data-model questions confidently.
