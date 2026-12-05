<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F52FF,50:3B82F6,100:06B6D4&height=220&section=header&text=Library%20Management%20System&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Modern%20Kotlin%20Domain-Driven%20Engine&descAlignY=58&descSize=18" width="100%" alt="Banner" />

<br/>

[![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![JVM](https://img.shields.io/badge/Runtime-JVM-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Architecture](https://img.shields.io/badge/Design-Clean%20OOP-0EA5E9?style=for-the-badge)](#architecture)
[![Status](https://img.shields.io/badge/Status-Active-10B981?style=for-the-badge)](#)

<br/>

<img src="https://images.unsplash.com/photo-1507842217343-583bb7270b66?auto=format&fit=crop&w=1200&q=80" width="85%" alt="Modern Library" />

</div>

---

## ✨ Key Capabilities

| Icon | Feature | Description | Safety & Rules |
| :---: | :--- | :--- | :--- |
| 📥 | **Add & Restock** | Register new books or increment existing copies | Rejects zero or negative copy counts |
| 📖 | **Borrow Flow** | Issue books with a default **14-day** return window | Prevents duplicate loans & empty-stock borrows |
| 🔄 | **Return Flow** | Process returns and restore availability safely | Clamps count cleanly with `coerceAtLeast(0)` |
| 🔍 | **Smart Search** | Case-insensitive lookup by title or author | Trims and normalizes user input |

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A[User / Main] --> B[Library Engine]
    B --> C{LibraryResult}
    C -->|Success| D[Book / BorrowRecord]
    C -->|Error| E[Clear Error Message]
    B --> F[(In-Memory Catalog)]
