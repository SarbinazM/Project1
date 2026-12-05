<div align="center">

<img src="https://images.unsplash.com/photo-1521587760476-6c12a4b040da?auto=format&fit=crop&w=1400&q=85" width="100%" height="240" alt="Library Banner" />

# 📚 Library Management System
**Kotlin Book Catalog & 14-Day Loan Engine**

[![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![JVM](https://img.shields.io/badge/Runtime-JVM-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Status](https://img.shields.io/badge/Status-Active-10B981?style=for-the-badge)](#)

</div>

---

## ✨ Operations

| Action | Book Effect | Rule |
| :--- | :--- | :--- |
| ➕ **Add Book** | Adds `Book` or increases `totalCopies` | `totalCopies > 0` |
| 📖 **Borrow** | Creates `BorrowRecord` (`+14d`) | Checks stock & duplicate |
| ↩️ **Return** | Restores `availableCopies` | Min `0` (`coerceAtLeast`) |
| 🔎 **Search** | Finds by `title` or `author` | Case-insensitive |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[User / Main] --> B[Library Engine]
    B --> C{LibraryResult}
    C -->|Success| D[Book / BorrowRecord]
    C -->|Error| E[Error Message]
    B --> F[(Catalog)]
