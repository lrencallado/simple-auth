# Simple Auth (PHP, Laravel, Inertia, Vue)

A Laravel-based project that implements multi-Step registration flow

---

## ▶️ How to Run

1. Clone the repository
    ```bash
    git clone git@github.com:lrencallado/simple-auth.git
    ```
2. Navigate to the project directory
    ```bash
    cd simple-auth
    ```
3. Install dependencies using Composer
    ```bash
    composer install
    ```
4. Install node packages
    ```bash
    npm install
    ```
5. Copy the `.env.example` file to `.env`:
    ```bash
    cp .env.example .env
    ```
6. Update the `.env` file with your database credentials (if using MySQL):
    ```
    DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=your_database_name
    DB_USERNAME=your_database_user
    DB_PASSWORD=your_database_password
    ```
7. Generate the application key (if `APP_KEY` from `.env` is null):
    ```bash
    php artisan key:generate
    ```
8. Run migration:
    ```bash
    php artisan migrate
    ```
9. Run on local:
    ```bash
    composer run dev
    ```

---
