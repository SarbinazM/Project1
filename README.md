<div align="center">

<img src="https://images.unsplash.com/photo-1521587760476-6c12a4b040da?auto=format&fit=crop&w=1400&q=85" width="100%" height="260" style="object-fit: cover; border-radius: 12px;" alt="Library Management System" />

# 📚 Library Management System
### *Kotlin Book Catalog, 14-Day Loan Flow & Sealed Result Engine*

[![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![JVM](https://img.shields.io/badge/Runtime-JVM-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Domain](https://img.shields.io/badge/Domain-Book%20Catalog%20%26%20Loans-0EA5E9?style=for-the-badge)](#system-architecture)
[![Status](https://img.shields.io/badge/Status-Active-10B981?style=for-the-badge)](#)

<br/>

<img src="https://images.unsplash.com/photo-1507842217343-583bb7270b66?auto=format&fit=crop&w=1200&q=80" width="85%" alt="Library Shelves" />

</div>

---

## ✨ Book & Loan Operations

| Icon | Action | How It Works on Books | Guardrail |
| :---: | :--- | :--- | :--- |
| ➕ | **Add Book** | Registers a `Book` (`isbn`, `title`, `author`, `genre`) or adds to `totalCopies` | Blocks `totalCopies <= 0` |
| 📖 | **Borrow Book** | Issues a copy, creates `BorrowRecord` (`14` days `dueDate`), increases `borrowedCopies` | Blocks `availableCopies <= 0` & duplicate reader loan |
| ↩️ | **Return Book** | Closes `BorrowRecord` and restores `availableCopies` | Clamps `borrowedCopies` with `coerceAtLeast(0)` |
| 🔎 | **Find Book** | Searches `In-Memory Catalog` by book `title` or `author` | Case-insensitive & trimmed lookup |

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A["User / Main<br/>(Add / Borrow / Return / Search)"] --> B["Library Engine<br/>(Book & Loan Rules)"]
    B --> C{"LibraryResult<br/>(Book / Borrow Validation)"}
    C -->|Success| D["Book / BorrowRecord<br/>(Updated Copies & 14d Due Date)"]
    C -->|Error| E["Clear Error Message<br/>(No Stock / Duplicate / Not Found)"]
    B <--> F[("In-Memory Catalog<br/>(Books & Active Loans)")]
