# Sales & Inventory Management System — Complete Build Guide

A full record of how this project was built, from zero to a live, deployed full-stack application — including every setup step, the actual code, and every issue encountered along the way. Written for review and learning.

**Live links:**
- Frontend: https://sales-inventory-frontend-sigma.vercel.app
- Backend API: https://sales-inventory-backend-eygx.onrender.com

**Stack:** React (Vite) + Tailwind CSS v4 · Node.js + Express · MongoDB Atlas · JWT auth · Deployed on Vercel (frontend) + Render (backend)

---

## Table of Contents

1. [Project Planning](#1-project-planning)
2. [Environment Setup (Node.js, VSCode)](#2-environment-setup)
3. [Backend: Project Scaffolding](#3-backend-project-scaffolding)
4. [Backend: Full Source Code](#4-backend-full-source-code)
5. [MongoDB Setup — The Full Troubleshooting Saga](#5-mongodb-setup--the-full-troubleshooting-saga)
6. [Testing the Backend API](#6-testing-the-backend-api)
7. [Backend: Git & GitHub](#7-backend-git--github)
8. [Frontend: Project Scaffolding](#8-frontend-project-scaffolding)
9. [Frontend: Full Source Code](#9-frontend-full-source-code)
10. [Running Frontend + Backend Together](#10-running-frontend--backend-together)
11. [Frontend: Git & GitHub](#11-frontend-git--github)
12. [Deployment](#12-deployment)
13. [Key Lessons Learned](#13-key-lessons-learned)

---

## 1. Project Planning

**Goal:** Build a second portfolio project (separate from the capstone) as a BSIS student targeting general IT/Computer Studies roles.

**Why this project:** As an Information Systems student, the aim was to lean into business process modeling and decision support — not just app-building. A Sales & Inventory system with reporting reflects real ERP concepts (order entry → stock deduction → sales reporting) covered in coursework.

**Scope decision:** Rather than building 4 separate projects "to have more," the plan was narrowed to 2 deep, well-documented projects (this one + a future analytics dashboard) plus the existing capstone — reasoning: 2-3 polished projects beat 4 shallow ones for recruiter attention.

**Tech stack decisions:**
- **MongoDB** (NoSQL) — deliberately chosen over MySQL (used in the capstone) to show range and get NoSQL experience
- **React + Node.js/Express** — modern, in-demand stack distinct from the capstone's tech
- **1-2 week timeline** for the MVP

**Core features scoped (MVP):**
- Product/inventory management (CRUD, stock levels, categories)
- Sales/order entry with automatic stock deduction
- Low-stock alerts
- Sales history/reports
- Role-based login (admin vs staff)

---

## 2. Environment Setup

### Installing Node.js
1. Downloaded the Node.js installer from nodejs.org
2. Ran through Custom Setup — kept all default components checked:
   - Node.js runtime
   - corepack manager
   - npm package manager
   - **Add to PATH** (critical — lets you run `node`/`npm` from any terminal)
3. Declined the optional Chocolatey/native-build-tools checkbox — not needed since this project only uses pure-JavaScript packages (notably `bcryptjs` instead of `bcrypt`, specifically to avoid needing native compilation)
4. Verified install in a terminal:
   ```
   node -v
   npm -v
   ```
   Result: `v24.18.0` and `11.16.0` — confirmed working.

**Note:** VSCode doesn't need any special build tools itself — it just runs the same `node`/`npm` commands through its integrated terminal.

### Working in VSCode
- Used VSCode's integrated terminal (`` Ctrl+` ``) throughout, rather than switching to separate Command Prompt windows
- Later, added both the backend and frontend folders to one **multi-root workspace** (`File → Add Folder to Workspace`) so both projects show in one sidebar, with two separate terminal tabs (one running the backend, one running the frontend) — avoids juggling multiple VSCode windows

---

## 3. Backend: Project Scaffolding

Folder structure created:
```
sales-inventory-backend/
├── config/
│   └── db.js
├── controllers/
│   ├── authController.js
│   ├── productController.js
│   └── saleController.js
├── middleware/
│   └── authMiddleware.js
├── models/
│   ├── User.js
│   ├── Product.js
│   └── Sale.js
├── routes/
│   ├── authRoutes.js
│   ├── productRoutes.js
│   └── saleRoutes.js
├── server.js
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

### package.json
```json
{
  "name": "sales-inventory-backend",
  "version": "1.0.0",
  "description": "Backend API for Sales & Inventory Management System",
  "main": "server.js",
  "type": "module",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "bcryptjs": "^2.4.3",
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^8.5.1"
  },
  "devDependencies": {
    "nodemon": "^3.1.4"
  }
}
```

### .env (local — never committed to Git)
```
PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/sales_inventory?retryWrites=true&w=majority
JWT_SECRET=<any long random string>
```

**Important gotcha hit here:** the variable name must be exactly `MONGO_URI` — an earlier version accidentally used `MONGODB_URI` (extra "DB"), which caused `process.env.MONGO_URI` to silently return `undefined` rather than throwing a clear error. Environment variable names must match *exactly* between `.env` and the code reading them.

### .gitignore
```
node_modules/
.env
*.log
```

---

## 4. Backend: Full Source Code

### config/db.js — MongoDB connection
```javascript
import mongoose from "mongoose";

const connectDB = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGO_URI);
    console.log(`MongoDB connected: ${conn.connection.host}`);
  } catch (error) {
    console.error(`Error connecting to MongoDB: ${error.message}`);
    process.exit(1);
  }
};

export default connectDB;
```

### models/User.js — user schema with password hashing
```javascript
import mongoose from "mongoose";
import bcrypt from "bcryptjs";

const userSchema = new mongoose.Schema(
  {
    name: { type: String, required: true, trim: true },
    email: { type: String, required: true, unique: true, lowercase: true, trim: true },
    password: { type: String, required: true, minlength: 6 },
    role: { type: String, enum: ["admin", "staff"], default: "staff" },
  },
  { timestamps: true }
);

// Hash password before saving
userSchema.pre("save", async function (next) {
  if (!this.isModified("password")) return next();
  const salt = await bcrypt.genSalt(10);
  this.password = await bcrypt.hash(this.password, salt);
  next();
});

// Compare entered password with hashed password
userSchema.methods.matchPassword = async function (enteredPassword) {
  return await bcrypt.compare(enteredPassword, this.password);
};

const User = mongoose.model("User", userSchema);
export default User;
```

### models/Product.js — product schema with low-stock virtual field
```javascript
import mongoose from "mongoose";

const productSchema = new mongoose.Schema(
  {
    name: { type: String, required: true, trim: true },
    sku: { type: String, required: true, unique: true, trim: true },
    category: { type: String, required: true, trim: true },
    price: { type: Number, required: true, min: 0 },
    costPrice: { type: Number, required: true, min: 0 },
    stockQuantity: { type: Number, required: true, default: 0, min: 0 },
    lowStockThreshold: { type: Number, default: 10 },
    unit: { type: String, default: "pcs" },
  },
  { timestamps: true }
);

// Virtual field: is this product low on stock? (computed on read, not stored,
// so it can never go stale if stockQuantity changes)
productSchema.virtual("isLowStock").get(function () {
  return this.stockQuantity <= this.lowStockThreshold;
});

productSchema.set("toJSON", { virtuals: true });
productSchema.set("toObject", { virtuals: true });

const Product = mongoose.model("Product", productSchema);
export default Product;
```

### models/Sale.js — sale schema with embedded line items
```javascript
import mongoose from "mongoose";

const saleItemSchema = new mongoose.Schema(
  {
    product: { type: mongoose.Schema.Types.ObjectId, ref: "Product", required: true },
    productName: { type: String, required: true },
    quantity: { type: Number, required: true, min: 1 },
    unitPrice: { type: Number, required: true },
    subtotal: { type: Number, required: true },
  },
  { _id: false }
);

const saleSchema = new mongoose.Schema(
  {
    items: [saleItemSchema],
    totalAmount: { type: Number, required: true },
    soldBy: { type: mongoose.Schema.Types.ObjectId, ref: "User", required: true },
    customerName: { type: String, default: "Walk-in" },
  },
  { timestamps: true }
);

const Sale = mongoose.model("Sale", saleSchema);
export default Sale;
```

### middleware/authMiddleware.js — JWT verification + role check
```javascript
import jwt from "jsonwebtoken";
import User from "../models/User.js";

// Verify JWT and attach user to request
export const protect = async (req, res, next) => {
  let token;
  if (req.headers.authorization?.startsWith("Bearer")) {
    try {
      token = req.headers.authorization.split(" ")[1];
      const decoded = jwt.verify(token, process.env.JWT_SECRET);
      req.user = await User.findById(decoded.id).select("-password");
      next();
    } catch (error) {
      res.status(401).json({ message: "Not authorized, invalid token" });
    }
  } else {
    res.status(401).json({ message: "Not authorized, no token provided" });
  }
};

// Restrict route to admin-only
export const adminOnly = (req, res, next) => {
  if (req.user && req.user.role === "admin") {
    next();
  } else {
    res.status(403).json({ message: "Access denied: Admins only" });
  }
};
```

### controllers/authController.js — register & login
```javascript
import jwt from "jsonwebtoken";
import User from "../models/User.js";

const generateToken = (id) => jwt.sign({ id }, process.env.JWT_SECRET, { expiresIn: "7d" });

export const registerUser = async (req, res) => {
  try {
    const { name, email, password, role } = req.body;
    const userExists = await User.findOne({ email });
    if (userExists) return res.status(400).json({ message: "User already exists" });

    const user = await User.create({ name, email, password, role });
    res.status(201).json({
      _id: user._id, name: user.name, email: user.email, role: user.role,
      token: generateToken(user._id),
    });
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};

export const loginUser = async (req, res) => {
  try {
    const { email, password } = req.body;
    const user = await User.findOne({ email });
    if (!user || !(await user.matchPassword(password))) {
      return res.status(401).json({ message: "Invalid email or password" });
    }
    res.json({
      _id: user._id, name: user.name, email: user.email, role: user.role,
      token: generateToken(user._id),
    });
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};
```

### controllers/productController.js — inventory CRUD
```javascript
import Product from "../models/Product.js";

export const getProducts = async (req, res) => {
  try {
    const products = await Product.find().sort({ createdAt: -1 });
    if (req.query.lowStock === "true") {
      return res.json(products.filter((p) => p.stockQuantity <= p.lowStockThreshold));
    }
    res.json(products);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};

export const getProductById = async (req, res) => {
  try {
    const product = await Product.findById(req.params.id);
    if (!product) return res.status(404).json({ message: "Product not found" });
    res.json(product);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};

export const createProduct = async (req, res) => {
  try {
    const product = await Product.create(req.body);
    res.status(201).json(product);
  } catch (error) {
    res.status(400).json({ message: error.message });
  }
};

export const updateProduct = async (req, res) => {
  try {
    const product = await Product.findByIdAndUpdate(req.params.id, req.body, {
      new: true, runValidators: true,
    });
    if (!product) return res.status(404).json({ message: "Product not found" });
    res.json(product);
  } catch (error) {
    res.status(400).json({ message: error.message });
  }
};

export const deleteProduct = async (req, res) => {
  try {
    const product = await Product.findByIdAndDelete(req.params.id);
    if (!product) return res.status(404).json({ message: "Product not found" });
    res.json({ message: "Product deleted" });
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};
```

### controllers/saleController.js — the core business logic
This is the most technically important file: it uses a **MongoDB transaction** so that creating a sale and deducting stock either both succeed or both fail together — preventing inventory from ever going out of sync if something fails partway through.

```javascript
import mongoose from "mongoose";
import Sale from "../models/Sale.js";
import Product from "../models/Product.js";

export const createSale = async (req, res) => {
  const { items, customerName } = req.body;
  if (!items || items.length === 0) {
    return res.status(400).json({ message: "Sale must include at least one item" });
  }

  const session = await mongoose.startSession();
  session.startTransaction();

  try {
    let totalAmount = 0;
    const saleItems = [];

    for (const item of items) {
      const product = await Product.findById(item.productId).session(session);
      if (!product) throw new Error(`Product not found: ${item.productId}`);
      if (product.stockQuantity < item.quantity) {
        throw new Error(
          `Insufficient stock for "${product.name}". Available: ${product.stockQuantity}, requested: ${item.quantity}`
        );
      }

      product.stockQuantity -= item.quantity;
      await product.save({ session });

      const subtotal = product.price * item.quantity;
      totalAmount += subtotal;

      saleItems.push({
        product: product._id, productName: product.name,
        quantity: item.quantity, unitPrice: product.price, subtotal,
      });
    }

    const sale = await Sale.create(
      [{ items: saleItems, totalAmount, soldBy: req.user._id, customerName: customerName || "Walk-in" }],
      { session }
    );

    await session.commitTransaction();
    session.endSession();
    res.status(201).json(sale[0]);
  } catch (error) {
    await session.abortTransaction();
    session.endSession();
    res.status(400).json({ message: error.message });
  }
};

export const getSales = async (req, res) => {
  try {
    const { from, to } = req.query;
    const filter = {};
    if (from || to) {
      filter.createdAt = {};
      if (from) filter.createdAt.$gte = new Date(from);
      if (to) filter.createdAt.$lte = new Date(to);
    }
    const sales = await Sale.find(filter).populate("soldBy", "name email").sort({ createdAt: -1 });
    res.json(sales);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};

export const getSalesSummary = async (req, res) => {
  try {
    const startOfToday = new Date();
    startOfToday.setHours(0, 0, 0, 0);

    const todaySales = await Sale.find({ createdAt: { $gte: startOfToday } });
    const todayTotal = todaySales.reduce((sum, s) => sum + s.totalAmount, 0);

    const topProducts = await Sale.aggregate([
      { $unwind: "$items" },
      { $group: { _id: "$items.productName", totalSold: { $sum: "$items.quantity" }, revenue: { $sum: "$items.subtotal" } } },
      { $sort: { totalSold: -1 } },
      { $limit: 5 },
    ]);

    res.json({ todayTotalSales: todayTotal, todayTransactionCount: todaySales.length, topProducts });
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};
```

### routes/ — wiring endpoints to controllers

**routes/authRoutes.js**
```javascript
import express from "express";
import { registerUser, loginUser } from "../controllers/authController.js";

const router = express.Router();
router.post("/register", registerUser);
router.post("/login", loginUser);
export default router;
```

**routes/productRoutes.js**
```javascript
import express from "express";
import { getProducts, getProductById, createProduct, updateProduct, deleteProduct } from "../controllers/productController.js";
import { protect, adminOnly } from "../middleware/authMiddleware.js";

const router = express.Router();
router.route("/").get(protect, getProducts).post(protect, adminOnly, createProduct);
router.route("/:id").get(protect, getProductById).put(protect, adminOnly, updateProduct).delete(protect, adminOnly, deleteProduct);
export default router;
```

**routes/saleRoutes.js**
```javascript
import express from "express";
import { createSale, getSales, getSalesSummary } from "../controllers/saleController.js";
import { protect } from "../middleware/authMiddleware.js";

const router = express.Router();
router.get("/summary", protect, getSalesSummary);
router.route("/").post(protect, createSale).get(protect, getSales);
export default router;
```

### server.js — entry point
```javascript
import express from "express";
import dotenv from "dotenv";
import cors from "cors";
import connectDB from "./config/db.js";
import authRoutes from "./routes/authRoutes.js";
import productRoutes from "./routes/productRoutes.js";
import saleRoutes from "./routes/saleRoutes.js";

dotenv.config();
connectDB();

const app = express();
app.use(cors());
app.use(express.json());

app.get("/", (req, res) => res.json({ message: "Sales & Inventory API is running" }));
app.use("/api/auth", authRoutes);
app.use("/api/products", productRoutes);
app.use("/api/sales", saleRoutes);

app.use((req, res) => res.status(404).json({ message: "Route not found" }));
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ message: "Something went wrong on the server" });
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

---

## 5. MongoDB Setup — The Full Troubleshooting Saga

This was, by far, the longest and most frustrating part of the whole build — documented in full because the debugging process itself was the real learning experience.

### Attempt 1: Local MongoDB install
Installed MongoDB Community Server on Windows. The Windows service failed to start with:
```
Error 1053: The service did not respond to the start or control request in a timely fashion.
```

**Diagnosis process:**
1. Ran `mongod.exe` directly (bypassing the Windows service wrapper) to see the real error instead of a generic timeout:
   ```
   & "C:\Program Files\MongoDB\Server\8.3\bin\mongod.exe" --dbpath="C:\data\db"
   ```
   Result: returned instantly with **zero output** — not even an error message.

2. Checked the exit code immediately after:
   ```
   $LASTEXITCODE
   ```
   Result: `-1073741511` — which is Windows' `STATUS_DLL_NOT_FOUND` (0xC0000135). This meant the executable was failing to even launch, due to a missing dependency.

3. Checked whether the Visual C++ Redistributable (a common MongoDB dependency) was installed:
   ```
   Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\VisualStudio\14.0\VC\Runtimes\X64" -ErrorAction SilentlyContinue
   ```
   It WAS installed — so that wasn't the missing piece either.

4. Checked Windows Event Viewer for a clearer crash log:
   ```
   Get-WinEvent -LogName Application -MaxEvents 20 | Where-Object {$_.LevelDisplayName -eq "Error"} | Select-Object TimeCreated, Message | Format-List
   ```
   Nothing useful — no crash was even logged for mongod, suggesting the process died before Windows could log it properly.

5. Did a full clean uninstall + reinstall, this time running the installer **as Administrator** from an elevated PowerShell:
   ```
   cd "C:\Users\<username>\Downloads"
   msiexec /i "mongodb-windows-x86_64-8.3.4-signed.msi"
   ```
   Even fully elevated, the installer still failed at the same step with: *"Service 'MongoDB Server (MongoDB)' failed to start. Verify that you have sufficient privileges to start system services."*

**Suspected root cause:** Windows Defender or antivirus silently interfering with `mongod.exe` — a known category of issue with MongoDB on Windows. Rather than continue chasing this indefinitely, the decision was made to pivot to a cloud-hosted database instead.

**Lesson:** when a process fails silently (no error text, no log entry), check the **exit code** — it often reveals more than the application's own error reporting does. `-1073741511` pointed straight at a missing/blocked DLL that no amount of permission-fixing would resolve.

### Attempt 2: MongoDB Atlas (cloud) — the fix
Created a free-tier (M0) cluster on MongoDB Atlas instead of running MongoDB locally. This sidesteps the entire local-install problem, and it's what a deployed backend would need anyway (a live server can't connect to "localhost" on a personal PC).

Setup steps:
1. Created account at mongodb.com/cloud/atlas
2. Created a free M0 cluster (Singapore region)
3. Created a database user with username + password (saved immediately, since Atlas only shows it once)
4. Set Network Access to "Allow access from anywhere" (`0.0.0.0/0`) for development
5. Got the connection string via **Connect → Drivers → Node.js**

### Issue: `.env` variable name mismatch
After switching to Atlas:
```
Error connecting to MongoDB: The "uri" parameter to openUri() must be a string, got "undefined"
```
**Cause:** `.env` had `MONGODB_URI` but the code reads `process.env.MONGO_URI`. Fixed by renaming the variable to match exactly.

### Issue: DNS SRV lookup failure
Next error:
```
Error connecting to MongoDB: querySrv ECONNREFUSED _mongodb._tcp.cluster0.xxxxx.mongodb.net
```

**Diagnosis:** the `mongodb+srv://` connection format requires a DNS SRV record lookup. Tested manually with Google's DNS:
```
nslookup -type=SRV _mongodb._tcp.cluster0.xxxxx.mongodb.net 8.8.8.8
```
This **succeeded** — proving the SRV record itself was fine, and the problem was specifically with the default system DNS resolver (likely ISP-related) not handling this lookup type properly.

**Fix attempt 1:** Changed Windows network adapter DNS settings manually to `8.8.8.8` / `8.8.4.4`:
- Settings → Network & Internet → (active connection) → Edit DNS settings → Manual → IPv4 → Preferred `8.8.8.8`, Alternate `8.8.4.4`

This worked immediately — but broke again after a system restart in a later session. Oddly, running `nslookup` from the command line still succeeded post-restart (confirming DNS itself was fine at the OS level), yet Node.js still couldn't resolve the same record. This pointed to Node's DNS resolution behaving differently from the OS's own tools, rather than a DNS configuration problem per se.

**Fix attempt 2 (the one that stuck):** Rather than keep chasing why Node's resolver disagreed with the command line, the SRV lookup was avoided entirely by switching to Atlas's **standard (non-SRV) connection string** — which lists the three shard hostnames directly, plus a `replicaSet` parameter, and needs no DNS SRV lookup at all:

```
mongodb://<username>:<password>@ac-xxxxxxx-shard-00-00.xxxxx.mongodb.net:27017,ac-xxxxxxx-shard-00-01.xxxxx.mongodb.net:27017,ac-xxxxxxx-shard-00-02.xxxxx.mongodb.net:27017/sales_inventory?ssl=true&replicaSet=atlas-xxxxxx-shard-0&authSource=admin&retryWrites=true&w=majority&appName=Cluster0
```

(Retrieved from Atlas by toggling **off** "SRV Connection String" on the Connect screen, which reveals this standard format instead.)

### Issue: bad auth
```
Error connecting to MongoDB: bad auth : authentication failed
```
**Cause:** the `.env` file still had the literal placeholder text `<db_password>` from Atlas's connection string template, not the actual password. Fixed by regenerating the database user's password in Atlas (**Database Access → Edit → Edit Password → Autogenerate**) and pasting the real value in.

### Final result
```
Server running on port 5000
MongoDB connected: ac-xxxxxxx-shard-00-00.xxxxx.mongodb.net
```

---

## 6. Testing the Backend API

Used the **Thunder Client** VSCode extension (a Postman-like tool built into the editor) to test each endpoint before building the frontend.

**1. Register a user**
```
POST http://localhost:5000/api/auth/register
Content-Type: application/json

{
  "name": "Susaine Rico",
  "email": "susaine@test.com",
  "password": "test123456",
  "role": "admin"
}
```
Returns a JWT `token` — used as `Authorization: Bearer <token>` on all subsequent requests.

**2. Create a product**
```
POST http://localhost:5000/api/products
Authorization: Bearer <token>

{
  "name": "Bond Paper A4",
  "sku": "BP-A4-001",
  "category": "Office Supplies",
  "price": 250,
  "costPrice": 180,
  "stockQuantity": 50,
  "lowStockThreshold": 10,
  "unit": "ream"
}
```

**3. Create a sale (tests the transaction logic)**
```
POST http://localhost:5000/api/sales
Authorization: Bearer <token>

{
  "customerName": "Test Customer",
  "items": [{ "productId": "<product _id>", "quantity": 5 }]
}
```

**4. Verify stock deducted**
```
GET http://localhost:5000/api/products/<product _id>
Authorization: Bearer <token>
```
Confirmed `stockQuantity` dropped from 50 → 45 after the 5-unit sale — proving the atomic transaction logic worked correctly.

---

## 7. Backend: Git & GitHub

```
git init
git add .
git commit -m "Initial commit: backend with auth, products, and sales"
git branch -M main
git remote add origin https://github.com/SusaineRico/sales-inventory-backend.git
git push -u origin main
```

(The `.gitignore` correctly excluded `node_modules/` and `.env` — confirmed no secrets were committed by checking the commit's file list before pushing.)

---

## 8. Frontend: Project Scaffolding

```
npm create vite@latest sales-inventory-frontend -- --template react
cd sales-inventory-frontend
npm install
npm install -D tailwindcss @tailwindcss/vite
npm install react-router-dom axios recharts lucide-react
```

**Note on Tailwind v4:** the older `npx tailwindcss init -p` command (used to generate `tailwind.config.js` in Tailwind v3) fails in v4 with `could not determine executable to run` — Tailwind v4 uses a completely different setup: no JS config file, configuration lives directly in CSS via an `@theme` block, and it plugs into Vite through a dedicated `@tailwindcss/vite` plugin rather than PostCSS.

### vite.config.js
```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
  server: {
    proxy: {
      '/api': 'http://localhost:5000',
    },
  },
})
```

### Folder structure
```
sales-inventory-frontend/
├── src/
│   ├── api/
│   │   ├── client.js       # axios instance + auth token injection
│   │   ├── auth.js
│   │   ├── products.js
│   │   └── sales.js
│   ├── context/
│   │   └── AuthContext.jsx
│   ├── components/
│   │   ├── Layout.jsx      # sidebar navigation shell
│   │   └── ProtectedRoute.jsx
│   ├── pages/
│   │   ├── Login.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Products.jsx    # inventory CRUD
│   │   ├── Sales.jsx       # point-of-sale + receipt
│   │   └── SalesHistory.jsx
│   ├── index.css           # Tailwind v4 theme tokens
│   ├── App.jsx              # routes
│   └── main.jsx
├── vite.config.js
└── package.json
```

---

## 9. Frontend: Full Source Code

### Design direction
Rather than a generic SaaS dashboard look, the visual language draws from physical retail artifacts — receipt paper, ledger sheets, price tags:
- **Palette:** ink navy, warm paper white, amber/mustard accent, sage green (positive states), rust (warnings)
- **Type:** monospace (JetBrains Mono) for all numeric data (prices, SKUs, quantities); Space Grotesk for UI labels
- **Signature element:** completing a sale renders an actual perforated-edge receipt card, not a generic toast notification

### src/index.css — theme tokens (Tailwind v4 CSS-first config)
```css
@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap');
@import "tailwindcss";

@theme {
  --font-sans: 'Space Grotesk', ui-sans-serif, system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', ui-monospace, monospace;

  --color-ink: #1a2332;
  --color-ink-light: #2d3b52;
  --color-paper: #faf8f3;
  --color-paper-dim: #f0ede4;
  --color-amber: #d4a12e;
  --color-amber-dark: #b8871f;
  --color-sage: #5c7a5c;
  --color-sage-light: #7d9a7d;
  --color-rust: #b5533c;
  --color-line: #ddd7c8;
}

body {
  background-color: var(--color-paper);
  color: var(--color-ink);
  font-family: var(--font-sans);
}

.receipt-edge { position: relative; }
.receipt-edge::before, .receipt-edge::after {
  content: '';
  position: absolute;
  left: 0; right: 0; height: 12px;
  background-image: radial-gradient(circle, var(--color-paper) 5px, transparent 5.5px);
  background-size: 16px 16px;
  background-position: 0 -4px;
}
.receipt-edge::before { top: -6px; }
.receipt-edge::after { bottom: -6px; transform: rotate(180deg); }
```
**Gotcha:** `@import` statements must come before all other CSS rules (aside from `@charset`/`@layer`) — the Google Fonts import originally came after the Tailwind import and triggered a build warning; fixed by reordering.

### src/api/client.js — axios instance with auth + environment-aware base URL
```javascript
import axios from "axios";

// In development, requests to /api are proxied to localhost:5000 (see vite.config.js).
// In production, set VITE_API_URL to the deployed backend's full URL.
const baseURL = import.meta.env.VITE_API_URL
  ? `${import.meta.env.VITE_API_URL}/api`
  : "/api";

const client = axios.create({ baseURL });

client.interceptors.request.use((config) => {
  const token = localStorage.getItem("token");
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

client.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem("token");
      localStorage.removeItem("user");
      window.location.href = "/login";
    }
    return Promise.reject(error);
  }
);

export default client;
```

### src/api/auth.js, products.js, sales.js
```javascript
// auth.js
import client from "./client";
export const login = (email, password) => client.post("/auth/login", { email, password }).then((res) => res.data);
export const register = (name, email, password, role) => client.post("/auth/register", { name, email, password, role }).then((res) => res.data);
```
```javascript
// products.js
import client from "./client";
export const getProducts = (lowStock = false) => client.get("/products", { params: lowStock ? { lowStock: true } : {} }).then((res) => res.data);
export const getProduct = (id) => client.get(`/products/${id}`).then((res) => res.data);
export const createProduct = (data) => client.post("/products", data).then((res) => res.data);
export const updateProduct = (id, data) => client.put(`/products/${id}`, data).then((res) => res.data);
export const deleteProduct = (id) => client.delete(`/products/${id}`).then((res) => res.data);
```
```javascript
// sales.js
import client from "./client";
export const createSale = (data) => client.post("/sales", data).then((res) => res.data);
export const getSales = (from, to) => client.get("/sales", { params: { from, to } }).then((res) => res.data);
export const getSalesSummary = () => client.get("/sales/summary").then((res) => res.data);
```

### src/context/AuthContext.jsx — global auth state
```jsx
import { createContext, useContext, useState } from "react";
import * as authApi from "../api/auth";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(() => {
    const stored = localStorage.getItem("user");
    return stored ? JSON.parse(stored) : null;
  });

  const login = async (email, password) => {
    const data = await authApi.login(email, password);
    const { token, ...userData } = data;
    localStorage.setItem("token", token);
    localStorage.setItem("user", JSON.stringify(userData));
    setUser(userData);
    return userData;
  };

  const logout = () => {
    localStorage.removeItem("token");
    localStorage.removeItem("user");
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ user, login, logout, isAdmin: user?.role === "admin" }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  return useContext(AuthContext);
}
```

### src/components/ProtectedRoute.jsx
```jsx
import { Navigate } from "react-router-dom";
import { useAuth } from "../context/AuthContext";

export default function ProtectedRoute({ children, adminOnly = false }) {
  const { user, isAdmin } = useAuth();
  if (!user) return <Navigate to="/login" replace />;
  if (adminOnly && !isAdmin) return <Navigate to="/" replace />;
  return children;
}
```

### src/App.jsx — routing
```jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";
import { AuthProvider } from "./context/AuthContext";
import ProtectedRoute from "./components/ProtectedRoute";
import Layout from "./components/Layout";
import Login from "./pages/Login";
import Dashboard from "./pages/Dashboard";
import Products from "./pages/Products";
import Sales from "./pages/Sales";
import SalesHistory from "./pages/SalesHistory";

function withLayout(page) {
  return <ProtectedRoute><Layout>{page}</Layout></ProtectedRoute>;
}

export default function App() {
  return (
    <AuthProvider>
      <BrowserRouter>
        <Routes>
          <Route path="/login" element={<Login />} />
          <Route path="/" element={withLayout(<Dashboard />)} />
          <Route path="/products" element={withLayout(<Products />)} />
          <Route path="/pos" element={withLayout(<Sales />)} />
          <Route path="/history" element={withLayout(<SalesHistory />)} />
        </Routes>
      </BrowserRouter>
    </AuthProvider>
  );
}
```

> **Full page components** (`Layout.jsx`, `Login.jsx`, `Dashboard.jsx`, `Products.jsx`, `Sales.jsx`, `SalesHistory.jsx`) are lengthy — the complete, current versions live in the `sales-inventory-frontend` GitHub repo under `src/components/` and `src/pages/`. In summary:
> - **Layout.jsx** — dark navy sidebar with nav links (Dashboard, Inventory, New Sale, Sales History), user name/role display, logout button
> - **Login.jsx** — email/password form calling `AuthContext.login`
> - **Dashboard.jsx** — stat cards (today's sales, transaction count, low-stock count) + a Recharts horizontal bar chart of top-selling products + a low-stock list
> - **Products.jsx** — table of all products with a modal form for add/edit (admin-only), delete with confirmation
> - **Sales.jsx** — product search/grid on the left, running cart on the right, and on checkout renders the perforated-edge receipt card (the design's signature element)
> - **SalesHistory.jsx** — table of past sales with date-range filtering

---

## 10. Running Frontend + Backend Together

1. Added both project folders to one VSCode workspace: **File → Add Folder to Workspace**
2. Opened two terminal tabs in the integrated terminal panel (the `+` icon)
3. Terminal 1 (backend folder): `npm run dev`
4. Terminal 2 (frontend folder): `npm install` (first time only), then `npm run dev`
5. Frontend runs at `http://localhost:5173`, proxying `/api` calls to the backend at `http://localhost:5000` per the `vite.config.js` proxy setting

---

## 11. Frontend: Git & GitHub

Pushed as a **separate repo** from the backend (a "polyrepo" approach — standard practice, since frontend and backend deploy independently, have separate dependencies, and this makes each repo focused and easy for recruiters to browse):

```
git init
git add .
git commit -m "Initial commit: React frontend with dashboard, inventory, POS, and sales history"
git branch -M main
git remote add origin https://github.com/SusaineRico/sales-inventory-frontend.git
git push -u origin main
```

---

## 12. Deployment

### Backend → Render
1. Signed up at render.com with GitHub
2. **New +** → **Web Service** → connected the `sales-inventory-backend` repo
3. Config: Build command `npm install`, Start command `npm start`, Free instance type, Singapore region
4. Added environment variables manually (Render can't see the gitignored `.env`): `MONGO_URI`, `JWT_SECRET`, `PORT`
5. Deployed — confirmed via logs:
   ```
   Server running on port 5000
   MongoDB connected: ac-xxxxxxx-shard-00-00.xxxxx.mongodb.net
   Your service is live 🎉
   ```
6. Live at: `https://sales-inventory-backend-eygx.onrender.com`

**Note:** Render's free tier spins down after 15 minutes of inactivity — the first request after idle time takes 30-60 seconds to "wake up." Worth mentioning in the portfolio so it doesn't look broken.

### Frontend → Vercel
1. Signed up at vercel.com with GitHub
2. **Add New → Project** → imported `sales-inventory-frontend`
3. Vercel auto-detected the Vite preset — defaults kept (build command `npm run build`, output `dist`)
4. Added environment variable: `VITE_API_URL` = `https://sales-inventory-backend-eygx.onrender.com`
5. Deployed

### Issue: Login failed after first deploy
Browser console showed requests going to `sales-inventory-frontend-sigma.vercel.app/api/...` (404) instead of the Render backend — meaning `VITE_API_URL` wasn't actually being used.

**Root cause:** the `client.js` code change (adding the `import.meta.env.VITE_API_URL` logic) had been written locally but never actually committed and pushed to GitHub before the Vercel build ran — so Vercel built the old hardcoded-`/api` version regardless of the environment variable being set correctly in its dashboard.

**Fix:** confirmed via GitHub's file view that `client.js` still showed the old code, made the edit again locally, then:
```
git add src/api/client.js
git commit -m "Support configurable API URL for production deployment"
git push
```
Vercel auto-redeployed on the new push (GitHub-connected projects redeploy automatically on every push to `main`) — login worked on the next attempt.

**Lesson:** Vite environment variables are baked in at *build time*, not runtime — so both the code that reads them AND the platform-side variable must be in place *before* the build runs. Always verify the actual deployed code (e.g., by checking the file on GitHub) rather than assuming a local edit made it through.

### Final live URLs
- Frontend: `https://sales-inventory-frontend-sigma.vercel.app`
- Backend: `https://sales-inventory-backend-eygx.onrender.com`

---

## 13. Key Lessons Learned

1. **Check exit codes, not just error text.** When a process fails silently, `$LASTEXITCODE` in PowerShell can reveal the real cause (e.g., `-1073741511` = missing DLL) even when the application itself gives no useful output.

2. **Environment variable names must match exactly.** A single extra word (`MONGODB_URI` vs `MONGO_URI`) causes a variable to silently be `undefined` rather than erroring clearly — always double-check spelling against the code that reads it.

3. **Command-line tools and application runtimes can behave differently**, even for the same operation (e.g., `nslookup` succeeding while Node.js's own DNS resolution failed for the same record). When debugging, test from *both* angles.

4. **Cloud/managed services can be faster to get working than local installs**, especially for anything service-related on Windows, where permission and antivirus interference are common blockers.

5. **Always verify what's actually deployed**, not just what's written locally. A code change that isn't committed and pushed doesn't exist as far as a deployment platform is concerned — check the live file (e.g., on GitHub) if something behaves like an old version is still running.

6. **Framework major versions can break tutorials silently.** Tailwind v3 → v4 changed the entire configuration approach (JS config file → CSS-first `@theme`) — always check the installed version against the instructions being followed.

7. **Separate repos for frontend/backend (polyrepo) is standard** for projects that deploy independently — keeps each repo focused and each deployment pipeline simple.

8. **MongoDB transactions matter for data integrity.** The sale-creation logic deliberately uses a session/transaction so that stock deduction and sale-record creation either both succeed or both roll back — preventing the classic "sale recorded but stock never updated" bug.
