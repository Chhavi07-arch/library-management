# 📚 Library Management System

A Spring Boot web application to manage **Books** and **Authors** — built as a BITS Pilani assignment.

---

## ✨ Features

- **Authors** — Add, view, search, and edit authors
- **Books** — Add, view, and edit books with author assignment
- **Inner Join Query** — Book list page fetches data via a custom JPQL INNER JOIN between Books and Authors
- **Validation** — Server-side field validation with inline error messages
- **Duplicate Detection** — Prevents duplicate emails (authors) and duplicate ISBNs (books)
- **Sample Data** — 10 authors + 10 books seeded automatically on startup
- **39 Unit Tests** — Repository tests (`@DataJpaTest`) + Service tests (Mockito)

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Spring Boot 3.3.5, Spring MVC |
| ORM | Spring Data JPA + Hibernate |
| Database | H2 (in-memory) |
| View | JSP + JSTL + Spring Form tags |
| Testing | JUnit 5 + Mockito |
| Build | Maven (wrapper included) |

---

## 🚀 Running the App

**Requirements:** Java 17+

```bash
# Clone the repo
git clone <your-repo-url>
cd library-management

# Run
./mvnw spring-boot:run
```

Then open **http://localhost:8080** in your browser.

> H2 Console available at http://localhost:8080/h2-console  
> JDBC URL: `jdbc:h2:mem:librarydb` | User: `sa` | Password: *(blank)*

---

## 🧪 Running Tests

```bash
./mvnw test
```

All **39 tests** should pass across 4 test classes.

---

## 📁 Project Structure

```
src/
├── main/
│   ├── java/com/bits/library/
│   │   ├── entity/          # Author, Book (JPA entities)
│   │   ├── repository/      # JpaRepository + custom JPQL queries
│   │   ├── service/         # Business logic interfaces + implementations
│   │   ├── controller/      # Spring MVC controllers
│   │   ├── dto/             # BookAuthorDTO (inner join result)
│   │   └── exception/       # Custom exceptions + GlobalExceptionHandler
│   ├── resources/
│   │   └── application.properties
│   └── webapp/WEB-INF/views/
│       ├── home.jsp
│       ├── authors/         # list, form, view
│       └── books/           # list, form, view
└── test/
    └── java/com/bits/library/
        ├── repository/      # AuthorRepositoryTest, BookRepositoryTest
        └── service/         # AuthorServiceTest, BookServiceTest
```

---

## 🔗 Entity Relationship

```
Author (1) ──────── (Many) Book
  - id              - id
  - name            - title
  - email (unique)  - genre
  - nationality     - publishedYear
  - birthYear       - isbn (unique)
                    - author_id (FK)
```

---

*BITS Pilani — WILP Assignment | Spring Boot + JPA + JSP*
