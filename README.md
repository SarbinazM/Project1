<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F52FF,50:3B82F6,100:06B6D4&height=220&section=header&text=Library%20Management%20System&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Kotlin%20Book%20Catalog%20%26%20Loan%20Engine&descAlignY=58&descSize=18" width="100%" alt="Library Banner" />

<br/>

[![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![JVM](https://img.shields.io/badge/Runtime-JVM-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Domain](https://img.shields.io/badge/Domain-Book%20Catalog%20%26%20Loans-0EA5E9?style=for-the-badge)](#system-architecture)
[![Status](https://img.shields.io/badge/Status-Active-10B981?style=for-the-badge)](#)

<br/>

<img src="https://images.unsplash.com/photo-1507842217343-583bb7270b66?auto=format&fit=crop&w=1200&q=80" width="85%" alt="Library Shelves" />

</div>

---

## ✨ Library Capabilities

| Icon | Operation | Book & Loan Logic | Safety Guardrails |
| :---: | :--- | :--- | :--- |
| 📥 | **Add & Restock** | Adds new `Book` (`ISBN`, title, author, `Genre`) or increases `totalCopies` | Rejects `totalCopies <= 0` |
| 📖 | **Borrow Book** | Creates `BorrowRecord` with a **14-day** `dueDate` & increments `borrowedCopies` | Blocks duplicate reader loans & `availableCopies <= 0` |
| 🔄 | **Return Book** | Removes active `BorrowRecord` & restores `availableCopies` | Prevents negative `borrowedCopies` via `coerceAtLeast(0)` |
| 🔍 | **Search Catalog** | Finds matching `Book` entries by title or author | Case-insensitive & trimmed query matching |

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A[User / Main] --> B[Library Engine]
    B --> C{LibraryResult}
    C -->|Success| D[Book / BorrowRecord]
    C -->|Error| E[Clear Error Message]
    B --> F[(In-Memory Catalog)]
