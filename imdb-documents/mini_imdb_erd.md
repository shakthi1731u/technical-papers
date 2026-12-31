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

## 3. Entity Details

### 3.1 User

Stores the details of people who register with the application.

  Attribute     Type       Constraint    Description
  ------------- ---------- ------------- ------------------------
  id            Integer    Primary Key   Unique user identifier
  username      String     Unique        User's display name
  email         String     Unique        User's email address
  password      String     Not Null      Hashed password
  date_joined   DateTime   Not Null      Account creation date

### 3.2 Movie

Stores the movie information displayed in search results and movie
detail pages.

  Attribute      Type              Constraint    Description
  -------------- ----------------- ------------- -------------------------
  id             Integer           Primary Key   Unique movie identifier
  title          String            Not Null      Movie title
  description    Text              Optional      Movie synopsis
  release_date   Date              Optional      Movie release date
  genre          String            Optional      Movie genre
  poster         Image/File path   Optional      Movie poster reference
  created_at     DateTime          Not Null      Record creation date

### 3.3 Rating

Stores the rating submitted by a user for a movie.

  Attribute    Type       Constraint    Description
  ------------ ---------- ------------- ---------------------------------
  id           Integer    Primary Key   Unique rating identifier
  user_id      Integer    Foreign Key   User who submitted the rating
  movie_id     Integer    Foreign Key   Movie being rated
  score        Integer    Not Null      Rating value, for example 1--10
  created_at   DateTime   Not Null      Initial submission date
  updated_at   DateTime   Not Null      Last update date

**Relationships:** - One user can submit ratings for many movies. - One
movie can receive ratings from many users. - Each rating belongs to
exactly one user and one movie.

**Constraint:**

A user can submit only one rating for a particular movie.

Implement this with a database-level unique constraint on
`(user_id, movie_id)`.

The score must also be validated to stay within the selected rating
scale (1--10).

### 3.4 Comment

Stores comments and replies written by users about movies.

  -----------------------------------------------------------------------
  Attribute         Type              Constraint        Description
  ----------------- ----------------- ----------------- -----------------
  id                Integer           Primary Key       Unique comment
                                                        identifier

  user_id           Integer           Foreign Key       User who wrote
                                                        the comment

  movie_id          Integer           Foreign Key       Movie being
                                                        discussed

  parent_id         Integer           Nullable Foreign  Parent comment,
                                      Key               if this is a
                                                        reply

  content           Text              Not Null          Comment text

  created_at        DateTime          Not Null          Comment creation
                                                        date

  updated_at        DateTime          Not Null          Last update date
  -----------------------------------------------------------------------

**Relationships:** - One user can write many comments. - One movie can
have many comments. - A comment can have multiple replies. - A reply
belongs to one parent comment. - A top-level comment has
`parent_id = NULL`.

**One-level nesting rule:**

-   A top-level comment has no parent.
-   A reply has a top-level comment as its parent.
-   A reply cannot itself receive replies.

The one-level restriction must be enforced through application
validation. A normal foreign key alone does not prevent deeper nesting.

## 4. Relationship Summary

  -----------------------------------------------------------------------
  Relationship            Cardinality             Explanation
  ----------------------- ----------------------- -----------------------
  User -- Rating          One-to-Many             A user can submit
                                                  multiple ratings

  Movie -- Rating         One-to-Many             A movie can receive
                                                  multiple ratings

  User -- Comment         One-to-Many             A user can write
                                                  multiple comments

  Movie -- Comment        One-to-Many             A movie can have
                                                  multiple comments

  Comment -- Comment      One-to-Many             A top-level comment can
                          (self-referencing)      have multiple replies
  -----------------------------------------------------------------------

## 5. Important Database Constraints

1.  `User.username` must be unique.
2.  `User.email` should be unique if email-based account uniqueness is
    required.
3.  `Rating.user_id` and `Rating.movie_id` together must be unique.
4.  `Rating.score` must be between 1 and 10.
5.  `Comment.parent_id` must be nullable so top-level comments can
    exist.
6.  A comment's parent must belong to the same movie.
7.  A reply cannot have another reply.
8.  Users can update or delete only their own ratings and comments.

The last four rules require application-level validation and
authorization, in addition to the relevant database constraints.

## 6. Example Comment Records

    id   movie_id   user_id   parent_id content
  ---- ---------- --------- ----------- --------------------------------
     1         10         2        NULL Excellent movie.
     2         10         3           1 I agree with you.
     3         10         4           1 The soundtrack is excellent.
     4         10         5        NULL A great science-fiction movie.

In this example:

-   Comment `1` is a top-level comment.
-   Comments `2` and `3` are replies to comment `1`.
-   Comment `4` is another top-level comment.

## 7. Scope Decisions

This ERD intentionally keeps the initial database small:

-   No separate Genre table.
-   No separate Cast or Crew tables.
-   No likes or dislikes.
-   No user-following relationships.
-   No multiple levels of nested comments.
-   No user-created movie records.

These can be added later if they become explicit project requirements.

## 8. Implementation Notes for Django

Suggested Django model relationships:

-   `Rating.user` → `ForeignKey(User)`
-   `Rating.movie` → `ForeignKey(Movie)`
-   `Comment.user` → `ForeignKey(User)`
-   `Comment.movie` → `ForeignKey(Movie)`
-   `Comment.parent` → `ForeignKey("self", null=True, blank=True)`

Use Django model constraints for the unique user/movie rating
combination. Use model or form validation to enforce the rating range,
same-movie parent relationship, and one-level comment nesting.

The diagram is a logical starting point. Final field names and types
should be aligned with the Django models chosen during implementation.
