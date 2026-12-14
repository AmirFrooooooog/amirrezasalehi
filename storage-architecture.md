# Activity 7 – Storage Architecture

## 1. Purpose

This document defines the proposed storage architecture for the Task Management API. It separates permanent application records from temporary cached data and explains the choice of storage technologies.

The API manages Users and Tasks. Each User can own multiple Tasks (one-to-many relationship), and Tasks contain structured fields such as title, status, due date, and user_id.

## 2. Recommended Architecture

- **PostgreSQL (SQL):** primary database and source of truth for all permanent application data.
- **Redis:** optional cache for frequently requested or temporary data.
- **MongoDB:** not selected for the current requirements.

PostgreSQL is recommended for the production relational database. If the project is currently running with SQLite during development, SQLite can remain a lightweight local option; the logical data model and SQL choice remain the same.

## 3. Persistent Data – SQL Database

The SQL database stores data that must not be lost when the application restarts.

### Users
- id
- name
- email
- created_at

### Tasks
- id
- title
- description
- status (todo, in_progress, done)
- due_date
- user_id (foreign key referencing Users.id)
- created_at

### Why SQL / PostgreSQL?

- Users and Tasks have a clear one-to-many relationship.
- Foreign keys help maintain referential integrity.
- Transactions help keep related changes consistent.
- SQL supports filtering, sorting, joins, and pagination required by the API.
- PostgreSQL provides a reliable path for a production deployment and future growth.

## 4. Temporary Data – Redis Cache

Redis is proposed as an additional cache, not as the primary database.

Possible cached items:
- Frequently requested task lists.
- Frequently accessed task or user details.
- Short-lived session or rate-limit information, if required by the authentication design.

Cache rules:
- Cached values must have a suitable expiration time (TTL).
- The SQL database remains the source of truth.
- When a task or user is created, updated, or deleted, related cache entries must be invalidated or refreshed.
- If a cache entry is missing or expired, the API reads the latest data from PostgreSQL and may repopulate Redis.

Redis is optional in the first version. It should be added when usage or performance measurements show that caching is useful.

## 5. Why MongoDB Is Not Selected

MongoDB is a document-oriented NoSQL database. It can be useful when an application stores flexible, nested documents or has rapidly changing document structures.

The current API has a defined User and Task structure and a clear relationship between them. A relational SQL database handles these requirements directly. Choosing MongoDB now would add a second data-modeling approach without a clear benefit.

## 6. High-Level Data Flow

```mermaid
flowchart TD
    Client[Client] --> API[FastAPI]
    API --> Logic[Application / Service Layer]
    Logic -->|Read cache first when applicable| Redis[(Redis Cache)]
    Redis -->|Cache miss| SQL[(PostgreSQL - Primary Database)]
    Logic -->|Create / Update / Delete| SQL
    Logic -->|Invalidate or refresh cache| Redis
```

For reads that use caching, the API checks Redis first. On a cache miss, it loads the record from PostgreSQL and can store the result in Redis with a TTL. All permanent writes go to PostgreSQL; the related cache entry is then invalidated or refreshed.

## 7. Technology Comparison

| Technology | Data model | Main responsibility | Decision |
|---|---|---|---|
| PostgreSQL (SQL) | Relational tables | Permanent Users and Tasks data | Selected |
| Redis | Key-value / in-memory data structures | Temporary cache | Optional / future |
| MongoDB | Documents | Flexible document storage | Not selected |

## 8. Conclusion

The recommended design uses PostgreSQL as the primary persistent SQL database and Redis as an optional cache for frequently accessed or temporary information. MongoDB is not required for the current structured User–Task model.

This separation protects permanent records, allows temporary data to expire safely, and provides a straightforward path to improve performance when needed.
