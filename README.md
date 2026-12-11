 ins# LumBarong - Authentic Filipino E-Commerce

LumBarong is a premium e-commerce platform dedicated to Filipino artisans, specializing in Barong Tagalog, Filipiniana dresses, and local heritage crafts.

## 🚀 System Overview
This project has been migrated to a modern **Laravel** architecture, providing a robust backend, secure authentication, and a dynamic frontend using Blade and Alpine.js.

### Tech Stack
- **Backend**: Laravel 11 (PHP)
- **Frontend**: Blade Templates, Alpine.js, Tailwind CSS
- **Database**: MySQL (XAMPP)
- **Asset Bundling**: Vite

---

## 🛠️ Installation & Setup

### 1. Prerequisites
- **PHP 8.2+**
- **Composer**
- **Node.js & NPM**
- **XAMPP** (for Apache and MySQL)

### 2. Project Setup
1. **Move to the application directory**:
   ```bash
   cd backend-laravel
   ```
2. **Install Dependencies**:
   ```bash
   composer install
   npm install
   ```
3. **Environment Configuration**:
   Copy `.env.example` to `.env` and set your local database credentials.
4. **Generate App Key**:
   ```bash
   php artisan key:generate
   ```
5. **Database Setup**:
   Create the `lumbarong` database, then run the migrations and seeders:
   ```bash
   php artisan migrate --seed
   ```

---

## 💻 Running the Application

### Option A: Using XAMPP (Recommended for Windows)
1. Point your XAMPP Apache virtual host to the `backend-laravel/public` directory.
2. Start Apache and MySQL in the XAMPP Control Panel.
3. Access the site via your configured local URL (e.g., `http://localhost/Capstone-projct-main/backend-laravel/public`).

### Option B: Using Artisan Serve (Windows / XAMPP)

1. **Terminal 1: Start Backend Server**
   ```powershell
   cd backend-laravel ; C:\xampp\php\php.exe artisan serve
   ```

2. **Terminal 2: Start Frontend Assets (Vite)**
   ```powershell
   cd backend-laravel ; npm run dev
   ```

---

## 📂 Directory Structure
- `backend-laravel/`: The core Laravel application (Models, Views, Controllers).
- `docs/`: System documentation and walkthroughs.
- `backend-laravel/database/migrations/`: Database schema migrations.
- `backend-laravel/database/seeders/`: Development seed data.

---

## 🛡️ Security Note
Never commit `.env` files, production credentials, database exports, or user-uploaded payment and identity documents. Keep local secrets out of version control and rotate any credentials that may have been exposed.
