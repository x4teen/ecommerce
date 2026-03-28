# E-Commerce Web Application
### Stack: FastAPI · React · MongoDB · JWT Auth

---

## Overview

A full-stack e-commerce web application for general retail products. Built with a Python FastAPI backend, React frontend, and MongoDB database. Features include product listings, shopping cart, user authentication, and an admin panel for inventory management.

---

## Project Structure

```
ecommerce/
├── backend/
│   ├── main.py                  # FastAPI app entry point, CORS, router registration
│   ├── database.py              # Motor async MongoDB connection and db handle
│   ├── models.py                # Pydantic models for request/response validation
│   ├── auth.py                  # JWT token creation, hashing, and verification
│   ├── dependencies.py          # Reusable FastAPI dependencies (get_current_user, admin_only)
│   ├── requirements.txt         # Python dependencies
│   ├── .env                     # Environment variables (not committed to git)
│   └── routes/
│       ├── products.py          # Product CRUD endpoints
│       ├── cart.py              # Cart add/remove/view endpoints
│       ├── auth.py              # Register, login, logout endpoints
│       └── admin.py             # Admin-only product and inventory management
│
└── frontend/
    ├── package.json
    ├── public/
    │   └── index.html
    └── src/
        ├── index.js             # React DOM entry point
        ├── App.js               # Root component, React Router setup
        ├── api/
        │   └── axios.js         # Axios instance with base URL and auth headers
        ├── context/
        │   ├── AuthContext.js   # Global auth state (user, token, login, logout)
        │   └── CartContext.js   # Global cart state (items, add, remove, total)
        ├── pages/
        │   ├── Home.js          # Landing page with featured products
        │   ├── Products.js      # Product listing with search and category filter
        │   ├── ProductDetail.js # Single product view with Add to Cart button
        │   ├── Cart.js          # Shopping cart with quantity controls and checkout
        │   ├── Login.js         # Login form
        │   ├── Register.js      # Registration form
        │   └── Admin.js         # Admin panel for product and inventory management
        └── components/
            ├── Navbar.js        # Top navigation with cart icon and auth links
            ├── ProductCard.js   # Reusable product card component
            ├── ProtectedRoute.js # Route wrapper that checks auth before rendering
            └── AdminRoute.js    # Route wrapper that checks admin role before rendering
```

---

## MongoDB Collections

### Collection: `users`
```json
{
  "_id": "ObjectId (auto)",
  "name": "string (required)",
  "email": "string (required, unique)",
  "password": "string (required, bcrypt hashed)",
  "role": "string (enum: 'user' | 'admin', default: 'user')",
  "created_at": "datetime"
}
```

### Collection: `products`
```json
{
  "_id": "ObjectId (auto)",
  "name": "string (required)",
  "brand": "string (required)",
  "category": "string (required)",
  "description": "string (optional)",
  "price": "float (required, > 0)",
  "stock": "int (required, >= 0)",
  "image_url": "string (optional)",
  "created_at": "datetime"
}
```

### Collection: `carts`
```json
{
  "_id": "ObjectId (auto)",
  "user_id": "ObjectId (ref: users)",
  "items": [
    {
      "product_id": "ObjectId (ref: products)",
      "name": "string",
      "price": "float",
      "quantity": "int"
    }
  ],
  "updated_at": "datetime"
}
```

---

## API Endpoints

### Auth — `/api/auth`
| Method | Endpoint    | Description              | Auth Required |
|--------|-------------|--------------------------|---------------|
| POST   | /register   | Create new user account  | No            |
| POST   | /login      | Login and return JWT     | No            |
| GET    | /me         | Get current user profile | Yes           |

### Products — `/api/products`
| Method | Endpoint    | Description                          | Auth Required |
|--------|-------------|--------------------------------------|---------------|
| GET    | /           | List all products (filter, search)   | No            |
| GET    | /{id}       | Get single product by ID             | No            |
| POST   | /           | Create new product                   | Admin only    |
| PUT    | /{id}       | Update product details               | Admin only    |
| DELETE | /{id}       | Delete product                       | Admin only    |

### Cart — `/api/cart`
| Method | Endpoint        | Description                  | Auth Required |
|--------|-----------------|------------------------------|---------------|
| GET    | /               | Get current user's cart      | Yes           |
| POST   | /add            | Add item to cart             | Yes           |
| PUT    | /update/{id}    | Update item quantity         | Yes           |
| DELETE | /remove/{id}    | Remove item from cart        | Yes           |
| DELETE | /clear          | Clear entire cart            | Yes           |

### Admin — `/api/admin`
| Method | Endpoint         | Description               | Auth Required |
|--------|------------------|---------------------------|---------------|
| GET    | /products        | List all products         | Admin only    |
| PUT    | /stock/{id}      | Update product stock      | Admin only    |
| GET    | /users           | List all users            | Admin only    |

---

## Environment Variables

### `backend/.env`
```
MONGO_URI=mongodb://localhost:27017
DB_NAME=ecommerce
SECRET_KEY=your_jwt_secret_key_here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
```

### `frontend/.env`
```
REACT_APP_API_URL=http://localhost:8000
```

---

## Setup Instructions

### Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

### Frontend
```bash
cd frontend
npm install
npm start
```

### requirements.txt
```
fastapi
uvicorn
motor
pymongo
python-jose[cryptography]
passlib[bcrypt]
python-dotenv
pydantic[email]
```

---

## Key Implementation Details

### Authentication Flow
1. User registers → password is bcrypt hashed → stored in `users` collection
2. User logs in → password verified → JWT token returned
3. Frontend stores token in `localStorage`
4. Axios instance attaches token to every request via `Authorization: Bearer <token>` header
5. FastAPI `dependencies.py` decodes token and injects current user into protected routes
6. Admin routes additionally check `role == "admin"` before allowing access

### Cart Logic
- Cart is stored in MongoDB per user (one cart document per user)
- Adding an existing product increments quantity rather than creating a duplicate
- Stock is not decremented until checkout (checkout not in scope — extend if needed)

### Product Listing (Products.js)
- Fetches all products on mount
- Client-side filtering by category using dropdown
- Client-side search by product name using text input
- Each product renders as a `ProductCard` component

### Admin Panel (Admin.js)
- Only accessible to users with `role: "admin"` via `AdminRoute` component
- Displays all products in a table
- Inline stock update input per product
- Add new product form
- Delete product button

---

## LLM Build Instructions

When building this project from scratch, follow this order:

1. **Set up MongoDB** — start `mongod` locally, create the `ecommerce` database
2. **Build `database.py`** — Motor async client, expose `db` handle
3. **Build `models.py`** — Pydantic models for User, Product, Cart, Token
4. **Build `auth.py`** — `hash_password`, `verify_password`, `create_access_token`, `decode_token`
5. **Build `dependencies.py`** — `get_current_user`, `require_admin` as FastAPI `Depends`
6. **Build `routes/auth.py`** — register and login endpoints
7. **Build `routes/products.py`** — full product CRUD
8. **Build `routes/cart.py`** — cart endpoints using `user_id` from JWT
9. **Build `routes/admin.py`** — admin-only stock and user management
10. **Build `main.py`** — register all routers, configure CORS for `http://localhost:3000`
11. **Bootstrap React app** — `npx create-react-app frontend`
12. **Build `api/axios.js`** — Axios instance with base URL and token interceptor
13. **Build `AuthContext.js`** — store user and token in state, expose login/logout
14. **Build `CartContext.js`** — store cart items, expose add/remove/total
15. **Build `Navbar.js`** — links to pages, cart item count badge, login/logout toggle
16. **Build `ProtectedRoute.js` and `AdminRoute.js`** — redirect to `/login` if not authorized
17. **Build pages in order:** `Login` → `Register` → `Products` → `ProductDetail` → `Cart` → `Admin`
18. **Wire `App.js`** — React Router with all routes, wrap in `AuthContext` and `CartContext` providers

---

## Notes
- CORS is configured in `main.py` to allow `http://localhost:3000`
- All MongoDB `_id` fields are converted to `str` in Pydantic using `json_encoders`
- Passwords are never returned in any API response
- JWT tokens expire after 60 minutes by default (configurable in `.env`)
