# 🛒 Elecxo E-Commerce Platform

[![Ask DeepWiki](https://devin.ai/assets/askdeepwiki.png)](https://deepwiki.com/MaramAhmed18/E-Commerce-WebSite-main)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](package.json)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

Elecxo is a modern, full-featured e-commerce web application built with vanilla JavaScript and Firebase. It provides a comprehensive shopping experience with dedicated portals for users and administrators, featuring real-time updates, secure payments, and intuitive product management.

## 🌟 Key Highlights

- **🔐 Dual Authentication System** - Separate secure login portals for users and administrators
- **⚡ Real-time Updates** - Live product management and order notifications
- **💳 Secure Payments** - Integrated PayPal SDK for safe transactions
- **📱 Responsive Design** - Optimized for desktop, tablet, and mobile devices
- **🎨 Modern UI/UX** - Clean, intuitive interface with smooth animations
- **☁️ Cloud-Based** - Firebase backend with Supabase image storage

---

## 🚀 Live Demo

**Experience the application:** [👉 View Live Demo](https://ahmedshaban-blip.github.io/E-Commerce-WebSite/)

> **Note:** The live demo includes sample products and full functionality. You can create a test account to explore the user features.

---

## 🎯 Core Features

### 🔧 Administrator Dashboard

#### **Authentication & Security**
- Secure admin-only authentication system
- Session management with automatic logout
- Role-based access control

#### **Product Management (CRUD Operations)**
- ✅ **Create** - Add new products with comprehensive details
  - Product name, description, and pricing
  - Category selection and stock management
  - High-quality image uploads via Supabase
  - SEO-friendly product URLs
- 📋 **Read** - Advanced product dashboard
  - Grid and list view options
  - Real-time stock level indicators
  - Product performance metrics
- ✏️ **Update** - Edit existing product information
  - Bulk editing capabilities
  - Version history tracking
  - Image replacement functionality
- 🗑️ **Delete** - Safe product removal
  - Soft delete with recovery options
  - Confirmation dialogs for accidental deletions

#### **Advanced Features**
- **Smart Search & Filtering** - Find products instantly by name, category, or SKU
- **Inventory Management** - Real-time stock tracking with low-stock alerts
- **Order Management** - View and manage customer orders with status updates
- **Analytics Dashboard** - Sales reports and product performance insights
- **Bulk Operations** - Mass update pricing, categories, or stock levels

### 🛍️ Customer Experience

#### **User Authentication**
- Secure registration and login system
- Password strength validation
- Email verification for new accounts
- Social login options (coming soon)

#### **Product Discovery & Browsing**
- **Homepage Gallery** - Featured and trending products
- **Category Navigation** - Browse by product categories
- **Product Search** - Advanced search with filters
- **Product Details** - Comprehensive product pages with:
  - High-resolution image galleries
  - Detailed specifications and descriptions
  - Customer reviews and ratings
  - Related product suggestions
  - Stock availability indicators

#### **Shopping Cart & Checkout**
- **Persistent Cart** - Items saved across sessions
- **Real-time Updates** - Instant quantity and price calculations
- **Stock Validation** - Prevents overselling with live inventory checks
- **Flexible Quantity Management** - Easy increase/decrease controls
- **Secure Checkout** - PayPal integration for safe payments
- **Order Confirmation** - Detailed receipts and order tracking

#### **Additional User Features**
- **Wishlist** - Save products for later
- **Order History** - Track past purchases
- **Account Management** - Update profile and preferences
- **Responsive Design** - Seamless experience across all devices

---

## 💻 Technology Stack

### **Frontend Technologies**
| Technology | Version | Purpose |
|------------|---------|---------|
| **HTML5** | Latest | Semantic markup and structure |
| **CSS3** | Latest | Styling with Flexbox/Grid layouts |
| **JavaScript** | ES6+ | Core application logic and interactivity |
| **Animate.css** | 4.x | CSS animations and transitions |
| **AOS** | 2.x | Scroll-triggered animations |

### **Backend & Services**
| Service | Purpose | Features Used |
|---------|---------|---------------|
| **Firebase** | Backend-as-a-Service | Authentication, Firestore Database, Hosting |
| **Supabase** | Image Storage | Cloud storage for product images |
| **PayPal SDK** | Payment Processing | Secure payment gateway integration |

### **Development Tools**
- **ES6 Modules** - Modern JavaScript module system
- **Live Server** - Development server with hot reload
- **Firebase CLI** - Deployment and project management
- **Git** - Version control and collaboration

---

## 📁 Project Architecture

```
elecxo-ecommerce/
├── 📁 project js team/
│   ├── 📁 AdminPage/
│   │   ├── 📁 addproduct/
│   │   │   ├── addproduct.html
│   │   │   ├── addproduct.js
│   │   │   └── addproduct.css
│   │   ├── 📁 editproduct/
│   │   │   ├── editproduct.html
│   │   │   ├── editproduct.js
│   │   │   └── editproduct.css
│   │   ├── 📁 adminhome/
│   │   │   ├── adminhome.html
│   │   │   ├── adminhome.js
│   │   │   └── adminhome.css
│   │   └── 📁 orders/
│   │       ├── orders.html
│   │       ├── orders.js
│   │       └── orders.css
│   ├── 📁 UserPage/
│   │   ├── 📁 homepage/
│   │   │   ├── homepage.html
│   │   │   ├── homepage.js
│   │   │   └── homepage.css
│   │   ├── 📁 productdetails/
│   │   │   ├── productdetails.html
│   │   │   ├── productdetails.js
│   │   │   └── productdetails.css
│   │   ├── 📁 cart/
│   │   │   ├── cart.html
│   │   │   ├── cart.js
│   │   │   └── cart.css
│   │   └── 📁 checkout/
│   │       ├── checkout.html
│   │       ├── checkout.js
│   │       └── checkout.css
│   ├── 📁 LoginPage/
│   │   ├── login.html
│   │   ├── login.js
│   │   └── login.css
│   ├── 📁 RegisterPage/
│   │   ├── register.html
│   │   ├── register.js
│   │   └── register.css
│   ├── 📁 shared/
│   │   ├── 📁 components/
│   │   ├── 📁 utils/
│   │   └── 📁 assets/
│   └── 🔧 firebase-config.js
├── 📄 index.html
├── 📄 package.json
├── 📄 README.md
└── 📄 .gitignore
```

---

## 🚀 Quick Start Guide

### **Prerequisites**
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Code editor (VS Code recommended)
- Live Server extension or local web server
- Firebase account
- Supabase account

### **Installation Steps**

1. **Clone the Repository**
   ```bash
   git clone https://github.com/maramahmed18/e-commerce-website-main.git
   cd e-commerce-website-main
   ```

2. **Install Dependencies** (if using npm)
   ```bash
   npm install
   ```

3. **Configure Firebase** (see [Configuration](#-configuration) section)

4. **Configure Supabase** (see [Configuration](#-configuration) section)

5. **Start Development Server**
   ```bash
   # Using Live Server extension in VS Code
   # Right-click on index.html → "Open with Live Server"
   
   # Or using Python
   python -m http.server 8000
   
   # Or using Node.js
   npx serve .
   ```

6. **Access the Application**
   ```
   http://localhost:8000 (or your server's port)
   ```

---

## ⚙️ Configuration

### **1. Firebase Setup**

#### **Step 1: Create Firebase Project**
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Create a project"
3. Follow the setup wizard

#### **Step 2: Configure Authentication**
1. Navigate to **Authentication** → **Sign-in method**
2. Enable **Email/Password** provider
3. Optionally enable **Google** or other providers

#### **Step 3: Setup Firestore Database**
1. Go to **Firestore Database**
2. Create database in **production mode**
3. Choose your preferred location

#### **Step 4: Get Configuration Keys**
1. Go to **Project Settings** → **General** → **Your apps**
2. Add a new **Web app**
3. Copy the configuration object

#### **Step 5: Update Configuration**
```javascript
// project js team/firebase-config.js
const firebaseConfig = {
  apiKey: "your-api-key-here",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "your-app-id"
};
```

### **2. Supabase Setup**

#### **Step 1: Create Supabase Project**
1. Visit [Supabase](https://supabase.com/)
2. Sign up and create a new project
3. Wait for project initialization

#### **Step 2: Create Storage Bucket**
1. Navigate to **Storage** in the dashboard
2. Create a new **public** bucket named `images`
3. Configure bucket policies for public access

#### **Step 3: Get API Keys**
1. Go to **Settings** → **API**
2. Copy your **Project URL** and **anon public** key

#### **Step 4: Update Configuration**
```javascript
// In project js team/AdminPage/addproduct/addproduct.js
const supabaseUrl = 'https://your-project-ref.supabase.co';
const supabaseKey = 'your-anon-public-key-here';
```

### **3. PayPal Setup (Optional)**
1. Create a [PayPal Developer Account](https://developer.paypal.com/)
2. Create a new application
3. Get your Client ID
4. Update the PayPal configuration in checkout files

---

## 🎨 Features in Detail

### **Admin Panel Features**
- **Dashboard Analytics** - Sales overview, top products, recent orders
- **Product Management** - CRUD operations with image upload
- **Inventory Control** - Stock management with automated alerts
- **Order Processing** - View, update, and fulfill customer orders
- **User Management** - View registered customers (coming soon)

### **User Features**
- **Product Catalog** - Browse products with filtering and sorting
- **Shopping Cart** - Persistent cart with real-time updates
- **Secure Checkout** - PayPal integration for safe payments
- **Order Tracking** - Real-time order status updates
- **Account Management** - Profile updates and order history

---

## 🔒 Security Features

- **Input Validation** - Client and server-side validation
- **XSS Protection** - Sanitized user inputs
- **CSRF Protection** - Secure form submissions
- **Authentication** - JWT-based session management
- **Data Encryption** - Secure data transmission

---

## 📱 Browser Support

| Browser | Minimum Version | Notes |
|---------|----------------|-------|
| Chrome | 88+ | Full support |
| Firefox | 85+ | Full support |
| Safari | 14+ | Full support |
| Edge | 88+ | Full support |
| Mobile Safari | 14+ | Responsive design |
| Chrome Mobile | 88+ | Touch optimized |

---

## 🚀 Deployment

### **Firebase Hosting**
```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login to Firebase
firebase login

# Initialize hosting
firebase init hosting

# Deploy
firebase deploy
```

### **Netlify**
1. Connect your GitHub repository
2. Set build command: `# No build needed for vanilla JS`
3. Set publish directory: `/`
4. Deploy

---

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### **Development Workflow**
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📞 Support & Contact

- **Issues**: [GitHub Issues](https://github.com/maramahmed18/e-commerce-website-main/issues)
- **Discussions**: [GitHub Discussions](https://github.com/maramahmed18/e-commerce-website-main/discussions)
- **Email**: maram.ahmed18@example.com

---

## 🙏 Acknowledgments

- **Firebase Team** - For the excellent BaaS platform
- **Supabase Team** - For reliable image storage solutions
- **PayPal** - For secure payment processing
- **Open Source Community** - For inspiration and resources

---

## 🔄 Changelog

### **Version 1.0.0** (Current)
- Initial release with core e-commerce functionality
- Admin panel with CRUD operations
- User authentication and shopping cart
- PayPal payment integration
- Responsive design implementation

---

**Built with ❤️ by the Elecxo Team**
