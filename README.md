<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F52FF,50:3B82F6,100:06B6D4&height=220&section=header&text=Library%20Management%20System&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Modern%20Kotlin%20Domain-Driven%20Engine&descAlignY=58&descSize=18" width="100%" alt="Banner" />

<br/>

[![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![JVM](https://img.shields.io/badge/Runtime-JVM-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Design](https://img.shields.io/badge/Design-Clean%20OOP-0EA5E9?style=for-the-badge)](#key-capabilities)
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

## 💻 Kotlin Code

```kotlin
import java.time.LocalDate

enum class Genre {
    BADIIY,
    ILMIY,
    DASTURLASH,
    TARIX
}

data class Book(
    val isbn: String,
    val title: String,
    val author: String,
    val genre: Genre,
    val totalCopies: Int,
    val borrowedCopies: Int = 0
) {
    val availableCopies: Int
        get() = totalCopies - borrowedCopies
}

data class BorrowRecord(
    val readerName: String,
    val bookIsbn: String,
    val borrowedDate: LocalDate = LocalDate.now(),
    val dueDate: LocalDate = LocalDate.now().plusDays(14)
)

sealed interface LibraryResult<out T> {
    data class Success<T>(val data: T) : LibraryResult<T>
    data class Error(val message: String) : LibraryResult<Nothing>
}

class Library {
    private val books = linkedMapOf<String, Book>()
    private val activeLoans = mutableListOf<BorrowRecord>()

    fun addBook(book: Book): LibraryResult<Book> {
        if (book.totalCopies <= 0) {
            return LibraryResult.Error("Kitob nusxalari soni 0 dan katta bo‘lishi kerak.")
        }
        val existing = books[book.isbn]
        val saved = if (existing != null) {
            existing.copy(totalCopies = existing.totalCopies + book.totalCopies)
        } else {
            book
        }
        books[book.isbn] = saved
        return LibraryResult.Success(saved)
    }

    fun borrowBook(isbn: String, readerName: String): LibraryResult<BorrowRecord> {
        val cleanReader = readerName.trim()
        if (cleanReader.isEmpty()) {
            return LibraryResult.Error("Kitobxon ismi bo‘sh bo‘lishi mumkin emas.")
        }

        val book = books[isbn]
            ?: return LibraryResult.Error("ISBN '$isbn' bo‘yicha kitob topilmadi.")

        if (book.availableCopies <= 0) {
            return LibraryResult.Error("'${book.title}' kitobidan
