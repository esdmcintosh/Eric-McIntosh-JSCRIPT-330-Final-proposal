# Final Project Proposal: Middle-earth Explorer API

---

# 1. Project Context / Subject Matter

The **Middle-earth Explorer API** is a Lord of the Rings themed RESTful API designed for fans of Tolkien’s universe. It allows users to explore, save, and manage information about characters, books, movies, and quotes from *The Lord of the Rings* universe.

The project is built around fandom and media discovery, giving users a centralized backend service to interact with Lord of the Rings data while also allowing personalized user-generated content such as favorites and reviews.

The application will integrate with the external [The One API](https://the-one-api.dev/) to pull LOTR data.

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
