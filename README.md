# Novella — Curated Home & Décor E-Commerce Atelier

**Novella** is a full-stack MERN (MongoDB, Express.js, React, Node.js) e-commerce web application built for a luxury, warm-minimalist home décor and furniture brand. It features dynamic catalog browsing, room-by-room space inspiration, an AI-powered Design Curator shopping assistant, Razorpay & Cash-on-Delivery checkout, verified-buyer review moderation, a dynamic CMS, and a comprehensive Admin Console.

> **Course:** IT645 — Web Technologies / MERN Stack Course Project  
> **Repository:** [github.com/Manushri3080/Novella](https://github.com/Manushri3080/Novella)  
> **Live Application URL:** `[Add Deployed Frontend URL Here — e.g., Vercel]`  
> **Backend API URL:** `[Add Deployed Backend URL Here — e.g., Render / Railway]`

---

## Team Members & Contributions

The project modules were divided equally between the two team members across frontend, backend, and API testing, while the **AI Shopping Assistant (Design Curator)** module was engineered collaboratively by both members.

| Member | Student ID | Primary Modules Owned | Collaborative Module |
| :--- | :--- | :--- | :--- |
| **Manushri Thakkar** | `202512122` | • Authentication & Security (JWT Cookies, Google OAuth, Password Reset via SMTP, Helmet & Rate Limiting)<br>• User Profile & Address Book Management<br>• Product Catalog CRUD, Dynamic Taxonomy (Categories, Subcategories, Collections) & Cloudinary Media Uploads<br>• Verified-Buyer Review System & Admin Review Moderation | **AI Design Curator** (Gemini 3.1 Flash Lite backend context injection, structured filter extraction & interactive floating chat UI) |
| **Ruchita Patadiya** | `202512070` | • Shopping Bag (`CartContext`), Wishlist (`WishlistContext`) & Multi-Step Checkout<br>• Razorpay Payment Gateway & Cash-on-Delivery Order Lifecycle (Tracking, Cancellation, Returns, Refunds)<br>• Promo Code Engine & Server-Side Pricing Validation<br>• Editorial Storefront, Spaces, About, Contact Enquiry System, CMS Settings, Community Showcases, Store Analytics & Admin Dashboard | **AI Design Curator** (Gemini 3.1 Flash Lite backend context injection, structured filter extraction & interactive floating chat UI) |

---

## Project Description & Features

### Customer-Facing Storefront
- **Editorial Homepage & Dynamic CMS**: Hero banner, category showcase, editorial promo break, shop-by-space highlights, interactive *Shop the Look* hotspots, live best-sellers, verified customer reviews, and brand perks driven by database-backed CMS settings (`CmsSetting`).
- **Catalog Filtering, Search & Taxonomy**: Real-time search overlay (`SearchOverlay`), multi-criteria filtering by category, subcategory, room space, collection, price range, and sorting (`bestsellers`, `newest`, `price-asc`, `price-desc`).
- **Curated Spaces & Collections**: Dedicated pages for aesthetic collections (*Modern Minimalist*, *Luxury Living*, *Scandinavian*, *Boho Chic*, *New Arrivals*, *Best Sellers*) and room spaces (*Living Room*, *Bedroom*, *Dining Room*, *Home Office*, *Outdoor*).
- **AI Design Curator (`POST /api/assistant/chat`)**: Powered by Google's **Gemini 3.1 Flash Lite** API, injected with live MongoDB product catalog context to provide interior styling guidance and automatically extract structured search/price/category/space/color-exclusion filters into `/shop` URL query parameters, with persistent `localStorage` multi-session chat history.
- **Authentication & Account Management**: Email/password registration with complexity validation and `bcryptjs` hashing, HTTP-only JWT cookie sessions (`30d` expiry), Google Sign-In (`google-auth-library` & `@react-oauth/google`), 10-minute SHA-256 password reset via Gmail SMTP (`nodemailer`), and a multi-address book.
- **Shopping Bag, Wishlist & Checkout**: Persistent user-scoped cart and wishlist with stock validation, promo code engine (`WELCOME10`, `ATELIER15`, `NOVELLA20`), CMS-configurable shipping/COD thresholds, **Razorpay** online checkout, COD option, and automated HTML order confirmation emails.
- **Order Lifecycle & Verified Reviews**: Public non-PII order tracking (`/api/orders/track/:orderId`), detailed order timeline, self-service cancellation (processing orders) with automatic stock restoration, 30-day return requests, and verified-buyer-only product reviews with Mongoose rating aggregation.
- **Contact & Support**: Validated contact enquiry form persisted to MongoDB (`ContactMessage`) alongside dynamic CMS FAQs.

### Admin Atelier Console
- **Store Analytics**: Live revenue totals, order status distribution, inventory stock alerts (low/out-of-stock & stock valuation), 6-month revenue trend, and top 5 best-selling products.
- **Order & Refund Management**: Order search/filtering, status transitions (`Processing`, `Shipped`, `Delivered`, `Cancelled`, `Return Requested`, `Returned`) with automatic stock adjustments, and simulated refund processing.
- **Catalog, Taxonomy & Media**: Create/edit/delete products with HTML sanitization (`sanitize-html` & `DOMPurify`), drag-and-drop image upload to **Cloudinary** (with local `/uploads` fallback), and full CRUD for categories, subcategories, and collections.
- **Moderation, Promotions, Enquiries & CMS**: Approve/reject reviews, create/delete promo codes, manage customer enquiry statuses (`New`, `Read`, `Replied`, `Archived`), curate community showcases (*Styled by You*), and update live CMS sections.

---

## Tech Stack

- **Frontend**: React 19, Vite 8, React Router v7, Tailwind CSS v4 (`@tailwindcss/vite`), Axios, Lucide React, `@react-oauth/google`, `dompurify`
- **Backend**: Node.js (ES Modules), Express v5, Mongoose v9, JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, `cookie-parser`, `cors`, `helmet`, `express-rate-limit`, `multer`, `sanitize-html`, `joi`
- **Database**: MongoDB (Atlas / Local)
- **Third-Party APIs & Services**:
  - **Google Gemini API** (`gemini-3.1-flash-lite`) — AI shopping assistant
  - **Razorpay API** (`razorpay`) — Payment order creation & payment detail lookup
  - **Google Identity / OAuth 2.0** (`google-auth-library`) — Social login verification
  - **Cloudinary API** (`cloudinary`) — Cloud image storage & CDN
  - **Gmail SMTP** (`nodemailer`) — Transactional order confirmation & password reset emails

---

## Project Structure

```text
Novella/
├── backend/
│   ├── migrate_to_cloudinary.js         # Utility script to migrate local /uploads URLs to Cloudinary
│   ├── package.json
│   └── src/
│       ├── app.js                       # Express app, Helmet, CORS, rate limiters, static /uploads & routes
│       ├── server.js                    # Entry point, dotenv & IPv4 DNS setup, DB connection, server listen
│       ├── config/
│       │   ├── cloudinary.js            # Cloudinary SDK setup with local storage fallback check
│       │   └── db.js                    # MongoDB connection & default seeding (promos, CMS, taxonomy, showcases)
│       ├── controllers/
│       │   ├── analyticsController.js   # Public stats & Admin analytics aggregations
│       │   ├── assistantController.js   # Gemini 3.1 Flash Lite AI Design Curator handler
│       │   ├── authControllers.js       # Register, login, logout, profile, password reset, address book
│       │   ├── cmsController.js         # Dynamic CMS settings read/upsert
│       │   ├── oauthControllers.js      # Google OAuth ID token verification
│       │   ├── orderControllers.js      # Order creation, Razorpay, tracking, cancel, return, refund, emails
│       │   ├── productControllers.js    # Product CRUD, pagination, review submission & admin moderation
│       │   ├── promoControllers.js      # Promo code validation & admin management
│       │   └── showcaseControllers.js   # Community showcase CRUD
│       ├── middleware/
│       │   └── authMiddleware.js        # JWT cookie verification (`protect`) & admin role check (`admin`)
│       ├── models/
│       │   ├── Category.js              # Category schema
│       │   ├── CmsSetting.js            # Key-value CMS schema
│       │   ├── Collection.js            # Curated collection schema
│       │   ├── ContactMessage.js        # Contact enquiry schema
│       │   ├── Order.js                 # Order, shipping, billing, payment & pricing breakdown schema
│       │   ├── Product.js               # Product catalog schema with integer ID & ratings
│       │   ├── PromoCode.js             # Promo discount schema
│       │   ├── Review.js                # Product review schema with rating aggregation hooks
│       │   ├── Showcase.js              # Community room showcase schema
│       │   ├── Subcategory.js           # Subcategory schema
│       │   └── User.js                  # User schema with bcrypt pre-save hashing & address book
│       ├── routes/
│       │   ├── analyticsRoutes.js       # /api/analytics
│       │   ├── assistantRoutes.js       # /api/assistant
│       │   ├── authRoutes.js            # /api/auth
│       │   ├── categoryRoutes.js        # /api/categories
│       │   ├── cmsRoutes.js             # /api/cms
│       │   ├── collectionRoutes.js      # /api/collections
│       │   ├── contactRoutes.js         # /api/contact
│       │   ├── orderRoutes.js           # /api/orders
│       │   ├── productRoutes.js         # /api/products
│       │   ├── promoRoutes.js           # /api/promos
│       │   ├── showcaseRoutes.js        # /api/showcases
│       │   └── subcategoryRoutes.js     # /api/subcategories
│       └── utils/
│           └── mailer.js                # Nodemailer Gmail SMTP transporter (IPv4 DNS lookup)
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vercel.json                      # SPA rewrite rules for Vercel deployment
│   ├── vite.config.js                   # Vite + React + Tailwind v4 configuration
│   └── src/
│       ├── App.jsx                      # Top-level application layout & routes
│       ├── main.jsx                     # React root & BrowserRouter mount
│       ├── assets/                      # Brand logos & hero media
│       ├── components/
│       │   ├── about/                   # AboutHero, MeetTheTeam, OurPromise, OurStory, OurValues, TheNumbers
│       │   ├── cart/                    # CartDrawer, CartItem, CartSummary
│       │   ├── collection/              # CollectionGrid, FeaturedCollection, StyleQuizBanner, TrendingNow, etc.
│       │   ├── common/                  # AtelierHero, ErrorBoundary, Footer, Navbar, ProductCard, ProtectedRoute, Skeleton
│       │   ├── contact/                 # ContactForm, ContactHero, FaqStrip, QuickHelpCards, StudioVisitBanner
│       │   ├── home/                    # BestSellers, BrandStrip, CategorySection, CustomerReviews, Herosection, ShopTheLook, etc.
│       │   ├── search/                  # SearchOverlay
│       │   ├── shop/                    # AIAssistant, GlobalAIAssistant, ShopCategories, ShopFilterBar, Shopproductgrid
│       │   └── space/                   # Chooseyourspace, FeaturedSpace, InspirationGallery, ShopTheLook, StyledByYou, WabiSabiGuide
│       ├── context/
│       │   ├── AuthContext.jsx          # Authentication, Google OAuth & Address Book state
│       │   ├── CartContext.jsx          # User-scoped shopping bag state with stock checks
│       │   ├── ProductContext.jsx       # Product catalog fetch & admin CRUD state
│       │   └── WishlistContext.jsx      # User-scoped wishlist state
│       ├── pages/
│       │   ├── About/AboutPage.jsx
│       │   ├── Admin/AdminPage.jsx
│       │   ├── Cart/CartPage.jsx
│       │   ├── Checkout/CheckoutPage.jsx
│       │   ├── Collection/{CollectionPage,CollectionDetailPage}.jsx
│       │   ├── Contact/ContactPage.jsx
│       │   ├── ForgotPassword/ForgotPasswordPage.jsx
│       │   ├── Home/Home.jsx
│       │   ├── Login/LoginPage.jsx
│       │   ├── Order/OrderDetailPage.jsx
│       │   ├── OrderSuccess/OrderSuccessPage.jsx
│       │   ├── Product/ProductDetailPage.jsx
│       │   ├── Profile/ProfilePage.jsx
│       │   ├── Register/RegisterPage.jsx
│       │   ├── ResetPassword/ResetPasswordPage.jsx
│       │   ├── Shop/ShopPage.jsx
│       │   ├── ShopCategory/ShopCategoryPage.jsx
│       │   ├── Space/{SpacePage,SpaceDetailPage}.jsx
│       │   └── Wishlist/WishlistPage.jsx
│       ├── services/
│       │   └── api.js                   # Configured Axios instance (`withCredentials: true`)
│       └── utils/
│           ├── mockData.js              # Catalog fallback / helper cache
│           └── spaceData.js             # Static room space definitions & styling tips
├── uploads/                             # Local fallback storage for uploaded product images
├── .gitignore                           # Ignores node_modules, .env, .env.*, dist, build, logs
├── PROJECT_REPORT.md                    # IT645 Course Project Report
└── README.md
```

---

## Environment Variable Requirements

Create a `.env` file inside `backend/` (ignored by `.gitignore`) and optionally inside `frontend/`. Never commit `.env` files to version control.

### Backend (`backend/.env`)

| Variable | Required | Description | Example |
| :--- | :--- | :--- | :--- |
| `PORT` | Optional | Port for the Express server (defaults to `5000`) | `5000` |
| `NODE_ENV` | Optional | Environment mode (`development` or `production`) | `development` |
| `MONGODB_URI` | **Yes** | MongoDB connection string | `mongodb+srv://<user>:<pass>@cluster.mongodb.net/novella` |
| `JWT_SECRET` | **Yes** | Secret key for signing JWT authentication cookies | `your_super_secret_jwt_key` |
| `FRONTEND_URL` | Optional | Allowed CORS origin for deployed frontend | `https://novella.vercel.app` |
| `GOOGLE_CLIENT_ID` | Optional | Google OAuth 2.0 Client ID for Google Sign-In | `123456-abc.apps.googleusercontent.com` |
| `GEMINI_API_KEY` | Optional | Google Gemini API key (`gemini-3.1-flash-lite`); falls back to sandbox mode if omitted | `AIzaSy...` |
| `RAZORPAY_KEY_ID` | Optional | Razorpay Sandbox/Live Key ID for online payments | `rzp_test_...` |
| `RAZORPAY_KEY_SECRET` | Optional | Razorpay Sandbox/Live Key Secret | `your_razorpay_secret` |
| `CLOUDINARY_CLOUD_NAME` | Optional | Cloudinary cloud name (falls back to local `/uploads` if omitted) | `novella-cloud` |
| `CLOUDINARY_API_KEY` | Optional | Cloudinary API key | `123456789012345` |
| `CLOUDINARY_API_SECRET` | Optional | Cloudinary API secret | `your_cloudinary_secret` |
| `SMTP_USER` | Optional | Gmail address for order confirmation & password reset emails | `atelier@gmail.com` |
| `SMTP_PASS` | Optional | Gmail App Password for Nodemailer SMTP | `abcd efgh ijkl mnop` |

### Frontend (`frontend/.env`)

| Variable | Required | Description | Example |
| :--- | :--- | :--- | :--- |
| `VITE_API_URL` | Optional | Base URL of the backend API (defaults to `http://localhost:5000/api`) | `http://localhost:5000/api` |

---

## Installation & Execution Instructions

### Prerequisites
- **Node.js** (v18+ recommended) and **npm**
- **MongoDB** (local instance or MongoDB Atlas cluster)

### 1. Clone the Repository
```bash
git clone https://github.com/Manushri3080/Novella.git
cd Novella
```

### 2. Setup & Run the Backend
```bash
cd backend
npm install
```
Create `backend/.env` with your environment variables (at minimum `MONGODB_URI` and `JWT_SECRET`), then start the server:
```bash
# Development mode (with nodemon)
npm run dev

# Production mode
npm start
```
The backend starts on `http://localhost:5000` (or `PORT`), connects to MongoDB, and automatically seeds default promo codes, CMS settings, categories, collections, subcategories, and community showcases if empty.

### 3. Setup & Run the Frontend
Open a second terminal from the repository root:
```bash
cd frontend
npm install
npm run dev
```
The Vite dev server runs at `http://localhost:5173`.

To build for production:
```bash
npm run build
npm run preview
```

---

## REST API Endpoints Reference

Base URL: `http://localhost:5000` (all API routes are prefixed with `/api`).

### Health & Static Assets
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Public | API health check (`"API RUNNING"`) |
| `GET` | `/uploads/:filename` | Public | Serves static uploaded images via `express.static` |

### Authentication & User Profile (`/api/auth`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | Register a new user, validate password complexity, set JWT HTTP-only cookie |
| `POST` | `/api/auth/login` | Public | Authenticate with email & password, set JWT cookie |
| `POST` | `/api/auth/logout` | Public | Clear authentication `token` cookie |
| `POST` | `/api/auth/google` | Public | Authenticate or register via Google ID token |
| `POST` | `/api/auth/forgot-password` | Public | Generate 10-minute reset token & send reset email via SMTP |
| `PUT` | `/api/auth/reset-password/:token` | Public | Verify reset token & update user password |
| `GET` | `/api/auth/profile` | Protected | Fetch logged-in user profile & migrated address book |
| `PUT` | `/api/auth/profile` | Protected | Update user profile details or password |
| `GET` | `/api/auth/profile/addresses` | Protected | Get user's saved address book |
| `POST` | `/api/auth/profile/addresses` | Protected | Add a new saved shipping address |
| `PUT` | `/api/auth/profile/addresses/:addressId` | Protected | Update a saved address or default flag |
| `DELETE` | `/api/auth/profile/addresses/:addressId` | Protected | Delete a saved address |

### Products & Reviews (`/api/products`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/products` | Public | Get all products, or paginated via `?page=1&limit=12` |
| `GET` | `/api/products/:id` | Public | Get single product by integer `id` |
| `POST` | `/api/products` | Admin | Create product (auto-increment `id`, HTML sanitization) |
| `PUT` | `/api/products/:id` | Admin | Update product by integer `id` |
| `DELETE` | `/api/products/:id` | Admin | Delete product by integer `id` |
| `POST` | `/api/products/upload` | Admin | Upload image via Multer (`jpeg/jpg/png/webp`) to Cloudinary or `/uploads` |
| `GET` | `/api/products/reviews/recent` | Public | Get latest 6 approved reviews |
| `GET` | `/api/products/:id/reviews` | Public | Get approved reviews for a product |
| `POST` | `/api/products/:id/reviews` | Protected | Submit review (restricted to verified buyers with Delivered order) |
| `GET` | `/api/products/:id/review-eligibility` | Protected | Check if user is eligible to review product `:id` |
| `GET` | `/api/products/admin/reviews` | Admin | List all reviews for moderation (supports `?page=&limit=`) |
| `PUT` | `/api/products/reviews/:reviewId/approve` | Admin | Approve review & recalculate product rating |
| `DELETE` | `/api/products/reviews/:reviewId` | Admin | Reject/delete review & recalculate product rating |

### Orders & Payments (`/api/orders`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/orders/track/:orderId` | Public | Public non-PII order status & item tracking |
| `POST` | `/api/orders` | Protected | Create order (server price/shipping/promo check, stock decrement, email receipt) |
| `POST` | `/api/orders/razorpay` | Protected | Create Razorpay order transaction in INR paise |
| `GET` | `/api/orders/myorders` | Protected | Get logged-in user's order history |
| `GET` | `/api/orders/admin` | Admin | Get all store orders with customer details |
| `GET` | `/api/orders/:orderId` | Protected | Get full order details (order owner or admin only) |
| `PUT` | `/api/orders/:orderId/status` | Admin | Update order status & manage stock restoration/deduction |
| `PUT` | `/api/orders/:orderId/cancel` | Protected | Cancel a `Processing` order (owner only) & restore stock |
| `PUT` | `/api/orders/:orderId/return` | Protected | Request return for a `Delivered` order within 30 days |
| `PUT` | `/api/orders/:orderId/refund` | Admin | Process refund on a `Cancelled` or `Returned` order |

### Promo Codes (`/api/promos`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/promos/validate` | Protected | Validate promo code, expiry & minimum purchase threshold |
| `GET` | `/api/promos/admin` | Admin | List all promo codes |
| `POST` | `/api/promos` | Admin | Create a new promo code |
| `DELETE` | `/api/promos/:id` | Admin | Delete a promo code by MongoDB `_id` |

### Taxonomy: Categories, Subcategories & Collections
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/categories` | Public | List active categories (`?all=true` for all) |
| `GET` | `/api/categories/:slug` | Public | Get category by slug |
| `POST` | `/api/categories` | Admin | Create category |
| `PUT` | `/api/categories/:slug` | Admin | Update category |
| `DELETE` | `/api/categories/:slug` | Admin | Delete category |
| `GET` | `/api/subcategories` | Public | List active subcategories (`?all=true`, `?category=<slug>`) |
| `GET` | `/api/subcategories/:slug` | Public | Get subcategory by slug |
| `POST` | `/api/subcategories` | Admin | Create subcategory |
| `PUT` | `/api/subcategories/:slug` | Admin | Update subcategory |
| `DELETE` | `/api/subcategories/:slug` | Admin | Delete subcategory |
| `GET` | `/api/collections` | Public | List active collections (`?all=true` for all) |
| `GET` | `/api/collections/:slug` | Public | Get collection by slug |
| `POST` | `/api/collections` | Admin | Create collection |
| `PUT` | `/api/collections/:slug` | Admin | Update collection |
| `DELETE` | `/api/collections/:slug` | Admin | Delete collection |

### CMS, Showcases, Contact, Analytics & AI Assistant
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/cms` | Public | Get all CMS configuration settings as key-value map |
| `GET` | `/api/cms/:key` | Public | Get a specific CMS setting by key |
| `PUT` | `/api/cms/:key` | Admin | Create or update a CMS setting |
| `GET` | `/api/showcases` | Public | List all community room showcases |
| `POST` | `/api/showcases` | Admin | Create a new showcase |
| `DELETE` | `/api/showcases/:id` | Admin | Delete a showcase |
| `POST` | `/api/contact` | Public | Submit a customer contact enquiry |
| `GET` | `/api/contact/admin` | Admin | List all contact enquiries |
| `PUT` | `/api/contact/:id/status` | Admin | Update enquiry status (`New`, `Read`, `Replied`, `Archived`) |
| `DELETE` | `/api/contact/:id` | Admin | Delete a contact enquiry |
| `GET` | `/api/analytics/public-stats` | Public | Live aggregated store metrics for the About page |
| `GET` | `/api/analytics/admin` | Admin | Revenue, order counts, inventory alerts, 6-month trend & best sellers |
| `POST` | `/api/assistant/chat` | Protected | Gemini 3.1 Flash Lite AI Design Curator chat & filter extraction |
