# Mini IMDb -- Entity Relationship Diagram (ERD)

## 1. Overview

The Mini IMDb application uses four core entities:

1.  **User** -- stores registered user accounts.
2.  **Movie** -- stores movie information.
3.  **Rating** -- stores a user's rating for a movie.
4.  **Comment** -- stores comments and one-level replies about movies.

## 2. Entity Relationship Diagram

``` mermaid
erDiagram
    USER ||--o{ RATING : submits
    MOVIE ||--o{ RATING : receives

    USER ||--o{ COMMENT : writes
    MOVIE ||--o{ COMMENT : has

    COMMENT o|--o{ COMMENT : "has replies"

    USER {
        int id PK
        string username UK
        string email UK
        string password
        datetime date_joined
    }

    MOVIE {
        int id PK
        string title
        text description
        date release_date
        string genre
        string poster
        datetime created_at
    }

    RATING {
        int id PK
        int user_id FK
        int movie_id FK
        int score
        datetime created_at
        datetime updated_at
    }

    COMMENT {
        int id PK
        int user_id FK
        int movie_id FK
        int parent_id FK "nullable"
        text content
        datetime created_at
        datetime updated_at
    }
```
