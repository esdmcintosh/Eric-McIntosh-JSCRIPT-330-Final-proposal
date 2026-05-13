# Final Project Proposal: Middle-earth Explorer API

---

# 1. Project Context / Subject Matter

The **Middle-earth Explorer API** is a Lord of the Rings themed RESTful API designed for fans of Tolkien’s universe. It allows users to explore, save, and manage information about characters, books, movies, and quotes from *The Lord of the Rings* universe.

The project is built around fandom and media discovery, giving users a centralized backend service to interact with Lord of the Rings data while also allowing personalized user-generated content such as favorites and reviews.

The application will integrate with the external [The One API](https://the-one-api.dev/) to pull official LOTR data.

---

# 2. Problem the Project Solves

Lord of the Rings fans often use multiple websites to:

- search for characters
- look up quotes
- track favorite characters
- save memorable scenes
- organize personal collections

This project solves that problem by creating a **single backend platform** where users can:

- search LOTR content
- save favorite characters or quotes
- create personal notes/reviews
- organize their own “Middle-earth collection”

This adds value by combining **official external LOTR data** with **personalized user data**.

---

# 3. Technical Components

## Tech Stack
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Jest / Supertest for testing

---

## Authentication / Authorization
Users will:
- register
- login
- receive JWT tokens
- access protected routes

Routes:
- `POST /auth/register`
- `POST /auth/login`

Authorization:
- only authenticated users can create/update/delete personal resources

---

## CRUD Route Set #1: Favorites

Users can manage favorite LOTR items.

Routes:
- `GET /favorites`
- `POST /favorites`
- `GET /favorites/:id`
- `PUT /favorites/:id`
- `DELETE /favorites/:id`

Example favorite:
```json
{
  "userId": "...",
  "itemType": "character",
  "itemId": "5cd99d4bde30eff6ebccfc15",
  "name": "Gandalf"
}
````

---

## CRUD Route Set #2: Reviews / Notes

Users can create personal reviews or notes.

Routes:

* `GET /reviews`
* `POST /reviews`
* `GET /reviews/:id`
* `PUT /reviews/:id`
* `DELETE /reviews/:id`

Example:

```json
{
  "userId": "...",
  "title": "Best LOTR character",
  "content": "Samwise is the true hero."
}
```

---

## External Data Routes

Proxy routes that consume The One API:

* `GET /lotr/characters`
* `GET /lotr/characters/:id`
* `GET /lotr/movies`
* `GET /lotr/books`
* `GET /lotr/quotes`

These routes will fetch live data from:
[The One API Documentation](https://the-one-api.dev/documentation)

---

## MongoDB Data Models

### User

```javascript
{
  username: String,
  email: String,
  passwordHash: String
}
```

Indexes:

* unique email
* unique username

---

### Favorite

```javascript
{
  userId: ObjectId,
  itemType: String,
  itemId: String,
  name: String
}
```

Indexes:

* compound index `(userId, itemId)` for uniqueness

---

### Review

```javascript
{
  userId: ObjectId,
  title: String,
  content: String,
  rating: Number
}
```

Text index:

* `title`
* `content`

Used for text search.

---

## Advanced Database Feature

Requirement:
“At least one of text search, aggregations, or lookups”

Planned feature:

### Text Search

Route:
`GET /reviews/search?q=samwise`

This will allow users to search reviews using MongoDB text indexes.

Possible stretch goal:
Aggregation for average review ratings.

---

# 4. How Project Requirements Will Be Met

| Requirement               | How it will be met                     |
| ------------------------- | -------------------------------------- |
| Express API               | Full Node/Express backend              |
| Authentication            | JWT register/login                     |
| Authorization             | Protected user routes                  |
| 2 CRUD sets               | Favorites + Reviews                    |
| Indexes                   | unique email + compound favorite index |
| Advanced Mongo feature    | text search                            |
| External API              | The One API                            |
| Testing > 80%             | Jest + Supertest                       |
| Useful real-world project | LOTR fan utility                       |
| Demo ready                | Postman collection                     |

---

# 5. Timeline / Task Breakdown

## Week 6 (Current Week)

Project setup:

* create GitHub repo
* initialize Express app
* connect MongoDB
* setup folder structure
* create README proposal

Deliverable:
✅ Proposal complete

---

## Week 7

Authentication implementation:

* User model
* register route
* login route
* JWT middleware
* auth tests

Deliverable:
JWT auth complete

---

## Week 8

Core CRUD:

* Favorites model/routes
* Reviews model/routes
* ownership authorization
* CRUD tests

Deliverable:
Proof of concept ready

---

## Week 9

External API integration:

* connect The One API
* proxy routes
* text search route
* indexes
* additional tests

Deliverable:
Feature complete

---

## Week 10

Final polish:

* improve documentation
* Postman collection
* ensure >80% coverage
* bug fixes
* presentation prep

Deliverable:
Final submission + demo

---

# Stretch Goals (if time allows)

* character recommendation endpoint
* favorite count leaderboard
* simple Angular frontend
* deploy to Render or Railway
