A Laravel project setup using **Filament v4.x** to build modern, powerful, and scalable admin panels with ease. This repository serves as a starter or reference for working with the latest Filament version.

## 🚀 Features

- Built with Filament v4.x
- Modern admin panel UI
- Resource-driven CRUD system
- Forms, tables, filters, and actions
- Fast development with Laravel & Livewire
- Clean and scalable architecture

## 🛠️ Tech Stack

- PHP (Laravel)
- Filament v4.x
- Livewire
- Blade
- MySQL / PostgreSQL (configurable)

## 📦 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/muhammadshehzadali021-ops/filament-4.x.git
````

2. Go to the project directory:

   ```bash
   cd filament-4.x
   ```
3. Install dependencies:

   ```bash
   composer install
   ```
4. Copy environment file:

   ```bash
   cp .env.example .env
   ```
5. Generate application key:

   ```bash
   php artisan key:generate
   ```
6. Configure database credentials in `.env`
7. Run migrations:

   ```bash
   php artisan migrate
   ```

## 🚀 Running the Project

```bash
php artisan serve
```

Open in browser:

```
http://localhost:8000/admin
```

## 📂 Project Structure

```
app/
├── Filament/
│   ├── Resources/
│   ├── Pages/
│   └── Widgets/
├── Models/
├── Policies/
```

## 🔐 Authentication

* Filament uses Laravel authentication
* You can create an admin user using:

  ```bash
  php artisan make:filament-user
  ```

## 🤝 Contributing

Contributions are welcome!
Feel free to submit issues or pull requests to improve this setup.

## 📄 License

This project is licensed under the **MIT License**.

```


bhi add karwa deta hoon 😎
```
