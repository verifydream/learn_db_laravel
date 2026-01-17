# Learn Database with Laravel

Repository untuk belajar implementasi database dengan Laravel menggunakan 3 pendekatan berbeda:

## 🎯 Project Overview

Ini adalah learning project untuk memahami perbedaan implementasi database di Laravel dengan membuat 3 versi dari aplikasi yang sama:

1. **DompetKu-ORM** - Laravel + Eloquent ORM + MySQL
2. **DompetKu-QueryBuilder** - Laravel + Query Builder/Raw SQL + MySQL  
3. **DompetKu-NoSQL** - Laravel + MongoDB

## 📚 Current Status

### ✅ DompetKu-ORM (In Progress)
- **Framework**: Laravel 12 + PHP 8.4
- **Database**: MySQL with Eloquent ORM
- **Status**: Spec completed, ready for implementation
- **Location**: `.kiro/specs/dompetku-orm/`

### 🔜 DompetKu-QueryBuilder (Planned)
- **Framework**: Laravel 12 + PHP 8.4
- **Database**: MySQL with Query Builder/Raw SQL
- **Status**: Not started

### 🔜 DompetKu-NoSQL (Planned)
- **Framework**: Laravel 12 + PHP 8.4
- **Database**: MongoDB
- **Status**: Not started

## 🚀 Project Features (All Versions)

Personal Expense Tracker dengan fitur:
- User Authentication (Register/Login)
- Category Management (CRUD)
- Transaction Management (Income/Expense)
- Balance Calculation
- Dashboard Analytics
- Transaction Filtering & Search
- Data Export (CSV)

## 📖 Documentation

Setiap project memiliki dokumentasi lengkap di folder `.kiro/specs/`:
- `requirements.md` - Functional requirements dan acceptance criteria
- `design.md` - Technical design dan architecture
- `tasks.md` - Implementation plan dan task breakdown

## 🎓 Learning Objectives

- Memahami perbedaan ORM vs Raw SQL vs NoSQL
- Menguasai Laravel Eloquent relationships
- Belajar query optimization dan performance
- Memahami trade-offs dari setiap pendekatan database
- API-first development dengan Laravel Sanctum

## 🛠️ Tech Stack

- **Laravel 12** (Latest version)
- **PHP 8.4**
- **MySQL 8.0+** (untuk ORM dan QueryBuilder)
- **MongoDB** (untuk NoSQL version)
- **Laravel Sanctum** (API Authentication)
- **PHPUnit 11+** (Testing)

## 📝 Development Approach

Project ini menggunakan **Spec-Driven Development** methodology:
1. Requirements gathering
2. Design documentation
3. Implementation planning
4. Incremental development with testing

## 🤝 Contributing

Ini adalah personal learning project, tapi feedback dan saran selalu welcome!

## 📄 License

MIT License - Feel free to use for learning purposes
