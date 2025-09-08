# 📰 Laravel Modern Blog

A simple yet modern blog application built with **Laravel 10** and **Bootstrap 5**.  
The project includes a clean and responsive design inspired by **Pinterest-style Masonry layout**.

---

## 🚀 Features
- Create, edit, delete and view blog posts.
- Upload and display images for posts.
- Responsive **Masonry grid layout** for posts (Pinterest-like).
- Pagination with Bootstrap styling.
- Elegant UI with hover effects and rounded cards.
- Placeholder image support if no image is uploaded.
- Display post metadata (title, content, publish date).
- User-friendly form for creating new posts.

---

## 🛠️ Tech Stack
- **Backend:** Laravel 10, PHP 8+
- **Frontend:** Bootstrap 5, Masonry JS
- **Database:** MySQL / SQLite
- **Other:** Blade templates, Laravel Storage

---

## 📷 Screenshots
### Homepage (Posts Index)
Modern card-based design with Masonry layout.

### Create Post
Simple form with title, content, and image upload.

---

## ⚙️ Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Solimansorks/mini-blog


Install dependencies:

composer install
npm install && npm run dev

Set up your .env file and database:

cp .env.example .env
php artisan key:generate
php artisan migrate

Run the development server:

php artisan serve

