# 🛍️ Forever Store — Full-Stack E-Commerce Platform

A modern **full-stack e-commerce web application** built using the **MERN stack**. Forever Store provides a complete online shopping experience with separate interfaces for customers and administrators, backed by a Node.js/Express API and MongoDB database.

The project is organized into three major applications:

- **Frontend** — Customer-facing shopping website
- **Backend** — REST API, authentication, products, cart and orders
- **Admin** — Administrative dashboard for managing the store

🌐 **Live:** https://forever-ecommerce-swart.vercel.app/

📦 **Repository:** https://github.com/Neelaganes/Forever-Store

---

## ✨ Features

### 🛒 Customer Features

- Browse available products
- View product details
- Product category-based browsing
- Add products to shopping cart
- Update cart quantities
- Remove products from cart
- User authentication
- Secure user sessions using authentication tokens
- Place orders
- View order-related information
- Responsive shopping interface

### 👨‍💼 Admin Features

- Dedicated admin dashboard
- Admin authentication
- Product management
- Add new products
- Update existing products
- Remove products
- Manage product information
- View and manage customer orders
- Store administration through a separate interface

### ⚙️ Backend Features

- RESTful API architecture
- User authentication
- Protected API routes
- Product APIs
- Cart APIs
- Order APIs
- Admin authorization
- MongoDB database integration
- Middleware-based request authentication
- Image/file handling
- Centralized backend configuration

### 🎨 Frontend Features

- Modern React-based UI
- Responsive design
- Reusable React components
- Client-side routing
- API integration
- Dynamic product rendering
- Shopping cart state management
- User-friendly navigation

---

# 🧰 Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, JavaScript |
| Styling | CSS / Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JWT-based authentication |
| API Communication | Axios |
| Build Tool | Vite |
| Image Management | Cloudinary |
| Deployment | Vercel |

The repository follows the common MERN e-commerce architecture of separating the customer frontend, backend API and administrative dashboard.

---

# 🏗️ Project Architecture

```text
                         ┌─────────────────────┐
                         │       Customer      │
                         │      Browser        │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │      Frontend       │
                         │       React         │
                         │       Vite          │
                         └──────────┬──────────┘
                                    │
                              REST API / HTTP
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │       Backend       │
                         │   Node.js/Express   │
                         └───────┬───────┬─────┘
                                 │       │
                         ┌───────┘       └────────┐
                         ▼                         ▼
                ┌─────────────────┐      ┌─────────────────┐
                │     MongoDB     │      │    Cloudinary   │
                │    Database     │      │ Image Storage   │
                └─────────────────┘      └─────────────────┘

                         ▲
                         │
                    REST API / HTTP
                         │
                         ▼
                ┌─────────────────────┐
                │       Admin         │
                │    Dashboard       │
                │      React         │
                └─────────────────────┘
```

---

# 📁 Project Structure

```text
Forever-Store/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── admin/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
└── .gitignore
```

> The exact internal file list may evolve as the project is developed. The important architectural separation is `frontend`, `backend`, and `admin`, which is also visible in the repository structure.

---

# 🚀 Getting Started

## Prerequisites

Make sure the following are installed:

- [Node.js](https://nodejs.org/)
- npm
- MongoDB account/database
- Git
- Cloudinary account if image uploads are enabled

Check your Node.js and npm versions:

```bash
node -v
npm -v
```

---

# 📥 Installation

## 1. Clone the Repository

```bash
git clone https://github.com/Neelaganes/Forever-Store.git
```

Move into the project:

```bash
cd Forever-Store
```

---

## 2. Install Frontend Dependencies

```bash
cd frontend
npm install
```

---

## 3. Install Backend Dependencies

Open another terminal and run:

```bash
cd Forever-Store/backend
npm install
```

---

## 4. Install Admin Dependencies

Open another terminal:

```bash
cd Forever-Store/admin
npm install
```

---

# 🔐 Environment Variables

Create the required `.env` files according to the configuration expected by each application.

### Backend

Example:

```env
PORT=5000

MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

### Frontend

Example:

```env
VITE_BACKEND_URL=http://localhost:5000
```

### Admin

If your admin application uses an API base URL, configure it similarly:

```env
VITE_BACKEND_URL=http://localhost:5000
```

> **Important:** Never commit `.env` files containing passwords, API keys, JWT secrets, database credentials or other private credentials.

---

# ▶️ Running the Application

Because the project contains separate frontend, backend and admin applications, run each application independently.

## Start Backend

```bash
cd backend
npm run dev
```

The API will normally be available at:

```text
http://localhost:5000
```

---

## Start Frontend

Open another terminal:

```bash
cd frontend
npm run dev
```

Vite will display the local development URL in the terminal, commonly:

```text
http://localhost:5173
```

---

## Start Admin Dashboard

Open another terminal:

```bash
cd admin
npm run dev
```

Vite will display the admin application's local development URL.

---

# 💻 Usage

## Customer Workflow

A typical customer workflow is:

```text
Open Website
     │
     ▼
Browse Products
     │
     ▼
View Product Details
     │
     ▼
Add Product to Cart
     │
     ▼
Update Cart
     │
     ▼
Login / Register
     │
     ▼
Place Order
     │
     ▼
View Order Information
```

---

## Admin Workflow

```text
Admin Login
     │
     ▼
Admin Dashboard
     │
     ├───────────────┐
     ▼               ▼
Manage Products   Manage Orders
     │               │
     ├── Add         ├── View
     ├── Edit        └── Update
     └── Delete
```

---

# 🔌 API Architecture

The backend follows a REST API approach.

Typical API responsibilities include:

```text
/api
│
├── users
│   ├── Register
│   └── Login
│
├── products
│   ├── Create
│   ├── Read
│   ├── Update
│   └── Delete
│
├── cart
│   ├── Add item
│   ├── Update item
│   └── Remove item
│
└── orders
    ├── Create order
    ├── Retrieve orders
    └── Update order status
```

The frontend communicates with these backend endpoints using HTTP requests.

Example Axios request:

```javascript
import axios from "axios";

const response = await axios.get(
  `${import.meta.env.VITE_BACKEND_URL}/api/products`
);

console.log(response.data);
```

---

# 🔑 Authentication Flow

The application uses token-based authentication to protect user and administrative functionality.

```text
User Login
    │
    ▼
Backend validates credentials
    │
    ▼
Authentication token generated
    │
    ▼
Token returned to frontend
    │
    ▼
Frontend stores authentication state
    │
    ▼
Protected API requests include token
    │
    ▼
Backend middleware validates token
    │
    ▼
Authorized request processed
```

This approach allows protected routes such as user-specific cart/order operations and administrative operations to be separated from public product browsing.

---

# 🗄️ Database

MongoDB is used as the application's database layer.

The backend follows a model-based approach where application data is represented through database models.

Typical e-commerce entities include:

```text
User
 │
 ├── Authentication information
 └── User-specific shopping data

Product
 │
 ├── Product information
 ├── Category
 ├── Price
 └── Images

Cart
 │
 └── Products selected by the user

Order
 │
 ├── Customer information
 ├── Ordered products
 ├── Amount
 └── Order status
```

---

# 🖼️ Image Management

Product images can be managed through Cloudinary when configured in the backend.

Typical flow:

```text
Admin uploads image
        │
        ▼
Backend receives image
        │
        ▼
Cloudinary stores image
        │
        ▼
Cloudinary returns image URL
        │
        ▼
Product stores image reference
        │
        ▼
Frontend displays image
```

This prevents the application from having to store large image files directly inside the project repository.

---

# 🛡️ Security Considerations

The application should be configured carefully before production deployment.

### Environment Security

Never expose:

```text
MongoDB credentials
JWT secrets
Cloudinary API secrets
Payment credentials
Private API keys
```

through GitHub or frontend source code.

### Authentication

Protected backend routes should validate authentication tokens before processing requests.

### Admin Authorization

Administrative operations should only be accessible to authorized administrators.

### Production Configuration

For production:

- Use strong JWT secrets
- Use HTTPS
- Configure secure CORS rules
- Restrict database access
- Keep secrets in deployment environment variables
- Never commit `.env` files

---

# 🧪 Development Workflow

A recommended development workflow is:

```bash
# Clone
git clone https://github.com/Neelaganes/Forever-Store.git

# Enter project
cd Forever-Store

# Install dependencies
cd frontend && npm install
cd ../backend && npm install
cd ../admin && npm install
```

Then run the three services independently:

```bash
# Terminal 1
cd backend
npm run dev
```

```bash
# Terminal 2
cd frontend
npm run dev
```

```bash
# Terminal 3
cd admin
npm run dev
```

---

# 🧩 Key System Design Concepts

This project demonstrates several useful full-stack development concepts:

### 1. Client–Server Architecture

```text
React Frontend
      │
      │ HTTP / REST API
      ▼
Express Backend
      │
      ▼
MongoDB
```

### 2. REST API Design

The frontend and backend communicate through API endpoints rather than directly accessing the database.

### 3. Authentication & Authorization

Authentication identifies users while authorization determines which operations they are permitted to perform.

### 4. MVC-style Backend Organization

The backend separates responsibilities into concepts such as:

```text
Routes
  ↓
Controllers
  ↓
Models
  ↓
Database
```

### 5. Component-Based UI

React allows the interface to be divided into reusable components instead of implementing the entire application as one large page.

### 6. Role-Based Access

The separate admin application provides a dedicated interface for store-management operations.

---

# 🌐 Deployment

The repository includes a deployed version accessible through Vercel:

**Live Application:** https://forever-ecommerce-swart.vercel.app/

For production deployment, configure the required environment variables in the hosting platform and ensure that the frontend points to the deployed backend API.

A typical deployment architecture is:

```text
                   Internet
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
   Customer Frontend         Admin Dashboard
      (Vercel)                  (Vercel)
          │                       │
          └───────────┬───────────┘
                      ▼
                Backend API
                 (Node.js)
                      │
              ┌───────┴────────┐
              ▼                ▼
           MongoDB          Cloudinary
```

---

# 🤝 Contributing

Contributions are welcome.

## 1. Fork the Repository

Fork the project to your GitHub account.

## 2. Clone Your Fork

```bash
git clone https://github.com/your-username/Forever-Store.git
cd Forever-Store
```

## 3. Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
```

## 4. Make Your Changes

Implement your feature or fix.

## 5. Test Your Changes

Make sure:

- Frontend builds successfully
- Backend starts correctly
- API requests work
- Existing functionality is not broken
- Authentication still works
- Admin functionality remains protected

## 6. Commit Your Changes

```bash
git add .
git commit -m "Add: your feature description"
```

## 7. Push Your Branch

```bash
git push origin feature/your-feature-name
```

## 8. Create a Pull Request

Open a Pull Request against the main repository and describe:

- What was changed
- Why it was changed
- How it was tested
- Any additional configuration required

---

# 🐛 Reporting Issues

If you find a bug:

1. Check whether the issue has already been reported.
2. Create a GitHub Issue.
3. Clearly describe the problem.
4. Include reproduction steps.
5. Include relevant error messages.
6. Mention your environment and browser/runtime version where appropriate.

For feature requests, explain the proposed feature and the problem it would solve.

---

# 📞 Support / Contact

For project-related questions, issues or suggestions:

- **GitHub:** https://github.com/Neelaganes/Forever-Store
- **Issues:** https://github.com/Neelaganes/Forever-Store/issues
- **Live Application:** https://forever-ecommerce-swart.vercel.app/

For bugs or technical issues, creating a GitHub Issue is the preferred way to report them.

---

# 🔮 Future Enhancements

Potential improvements for the platform include:

- Online payment gateway integration
- Product reviews and ratings
- Wishlist functionality
- Discount/coupon system
- Advanced product search
- Product recommendations
- Email notifications
- Order tracking
- Improved admin analytics
- Sales dashboards and charts
- Inventory management
- Pagination and advanced filtering
- Automated testing
- CI/CD pipeline
- Enhanced security and rate limiting

---

# 📌 Project Highlights

| Area | Implementation |
|---|---|
| Architecture | Full-stack client/server architecture |
| Frontend | React |
| Backend | Node.js + Express |
| Database | MongoDB |
| Authentication | Token-based authentication |
| Admin | Dedicated React dashboard |
| API | REST-based |
| Images | Cloudinary integration |
| Development | Vite + npm |
| Deployment | Vercel |

---

# 📚 Learning Outcomes

By working with this project, developers can gain practical experience with:

- MERN stack development
- React component architecture
- REST API development
- Express.js middleware
- MongoDB data modeling
- Authentication and authorization
- Admin dashboard development
- API integration using Axios
- File/image upload workflows
- Environment-variable management
- Frontend/backend separation
- Full-stack application deployment

---

# ⭐ Show Your Support

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

Your feedback, issues and contributions are welcome!

---

## 📄 License

If a specific license file is added to the repository, refer to that license for the applicable usage and distribution terms.

If no license has been explicitly provided, the repository should not be assumed to grant broad permission to reuse or redistribute the source code.

---

## 👨‍💻 Author

**Neelaganes**

GitHub:  
https://github.com/Neelaganes

Project:  
https://github.com/Neelaganes/Forever-Store
