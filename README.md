# 🛍️ Mesh - E-Commerce Platform

Platform e-commerce full stack untuk promosi dan jual-beli online dengan frontend modern, backend API, dan admin panel.

## 📁 Struktur Proyek

```
mesh/
├── frontend/                 # Website Frontend (GitHub Pages)
│   ├── index.html
│   ├── products.html
│   ├── cart.html
│   ├── checkout.html
│   ├── css/
│   ├── js/
│   └── assets/
├── backend/                  # REST API Backend (Node.js/Express)
│   ├── server.js
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   ├── middleware/
│   ├── config/
│   ├── package.json
│   └── .env.example
├── admin/                    # Admin Dashboard
│   ├── index.html
│   ├── dashboard.html
│   ├── products.html
│   ├── orders.html
│   ├── users.html
│   ├── css/
│   ├── js/
│   └── assets/
├── database/
│   ├── schema.sql
│   └── ERD.md
├── docs/
│   ├── API.md
│   ├── SETUP.md
│   └── DATABASE.md
└── .gitignore
```

## 🚀 Fitur Utama

### Frontend
- ✅ Katalog produk responsif
- ✅ Search & filter produk
- ✅ Shopping cart
- ✅ Checkout payment gateway
- ✅ User authentication
- ✅ Order tracking
- ✅ Mobile responsive design

### Backend API
- ✅ REST API dengan Express.js
- ✅ Authentication (JWT)
- ✅ CRUD Operations (Products, Users, Orders)
- ✅ Image upload
- ✅ Payment processing
- ✅ Email notifications

### Admin Panel
- ✅ Dashboard analytics
- ✅ Product management
- ✅ User management
- ✅ Order management
- ✅ Sales reports
- ✅ Promo management

## 📊 Database Schema

### Entities
- **Users** - Data user/customer
- **Products** - Katalog produk
- **Categories** - Kategori produk
- **Orders** - Pesanan
- **OrderItems** - Item dalam pesanan
- **Cart** - Keranjang belanja
- **Payments** - Pembayaran
- **Reviews** - Review produk
- **Promotions** - Promo/diskon

## 🔧 Tech Stack

**Frontend:**
- HTML5, CSS3, JavaScript (Vanilla)
- Responsive Design (Mobile First)

**Backend:**
- Node.js + Express.js
- MySQL/PostgreSQL
- JWT Authentication
- Nodemailer

**Admin Panel:**
- HTML5, CSS3, JavaScript
- Chart.js untuk analytics
- Bootstrap untuk UI

## 🛠️ Setup & Installation

### Prerequisites
- Node.js v14+
- MySQL/PostgreSQL
- Git

### Installation

1. **Clone Repository**
```bash
git clone https://github.com/termux-dewi/mesh.git
cd mesh
```

2. **Setup Backend**
```bash
cd backend
npm install
cp .env.example .env
# Edit .env dengan kredensial database Anda
npm start
```

3. **Setup Frontend**
```bash
cd ../frontend
# Buka index.html di browser atau gunakan local server
python -m http.server 8000
```

4. **Setup Admin Panel**
```bash
cd ../admin
# Buka index.html di browser
python -m http.server 8001
```

## 📚 API Documentation

Lihat [API.md](./docs/API.md) untuk dokumentasi lengkap endpoint.

## 🗄️ Database

Lihat [DATABASE.md](./docs/DATABASE.md) dan [schema.sql](./database/schema.sql) untuk struktur database.

## 📝 Environment Variables

```
NODE_ENV=development
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=password
DB_NAME=mesh_ecommerce
JWT_SECRET=your_secret_key
API_URL=http://localhost:3000
```

## 👥 Contributors

- [@termux-dewi](https://github.com/termux-dewi)

## 📄 License

MIT License - Free to use!

## 📞 Support

Jika ada pertanyaan atau issue, silakan buat issue di GitHub.

---

**Happy Coding! 🎉**
