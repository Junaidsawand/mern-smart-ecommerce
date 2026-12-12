# MERN Smart E-Commerce

**Full-Stack E-Commerce Storefront with Content-Based Cosine-Similarity Recommendations**

---

## Overview

**MERN Smart E-Commerce** ("Nexus Tech" storefront prototype) is a full-stack web application built with MongoDB, Express, React, and Node.js. It pairs a React + Vite product storefront with an Express API that computes content-based product recommendations using tag-vector cosine similarity and runs an isolated in-memory MongoDB instance for zero-configuration local testing.

---

## Problem Statement

Traditional static e-commerce demos often display flat product catalogs without dynamic item-to-item recommendations, and setting up remote MongoDB clusters can block local evaluation on restricted networks. This project demonstrates a self-contained recommendation API backed by an in-memory MongoDB server (`mongodb-memory-server`) and vector similarity scoring.

---

## Key Features

- **Content-Based Recommendation Engine:** Builds a tag vocabulary across all catalog products, converts product tags into feature vectors, and ranks similar products using cosine similarity (`recommendationEngine.js`).
- **In-Memory MongoDB Server:** Uses `mongodb-memory-server` so the backend runs locally without external database configuration.
- **Interaction Logging:** Records product `view` events in the `Interaction` collection whenever recommendations are queried.
- **Seed Endpoint for Quick Testing:** Includes `GET /api/products/seed` to populate sample electronics catalog entries.
- **React + Vite Storefront:** Displays product details and dynamically updates recommended items on selection.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite, Axios |
| **Backend** | Node.js, Express 5, Mongoose 9, CORS, dotenv |
| **Database** | `mongodb-memory-server` (in-memory MongoDB) |
| **Recommendation Logic** | Custom JavaScript bag-of-tags vectorization & cosine similarity |

---

## Architecture

```text
[ React + Vite Storefront (localhost:5173) ]
            |
            |  GET /api/products
            |  GET /api/products/:id/recommendations
            v
[ Express 5 REST API (localhost:5000) ]
            |
            +--> [ Tag Vectorizer & Cosine Similarity Engine ]
            +--> [ Mongoose ODM ] ---> [ In-Memory MongoDB Server ]
```

---

## Repository Structure

```text
mern-smart-ecommerce/
├── mern-ecommerce-backend/
│   ├── models/
│   │   ├── Interaction.js            # Product interaction schema (view, cart, purchase)
│   │   └── Product.js                # Product catalog schema
│   ├── routes/
│   │   └── recommendationRoutes.js   # Seed, list, and recommendation endpoints
│   ├── utils/
│   │   └── recommendationEngine.js   # Vocabulary builder & cosine similarity ranking
│   ├── package.json
│   └── server.js                     # Express + mongodb-memory-server bootstrap
└── mern-ecommerce-frontend/
    ├── src/
    │   └── App.jsx                   # Storefront UI & recommendation fetcher
    └── package.json
```

---

## Installation & Usage

### Prerequisites

- Node.js (v18+ recommended) and npm

### 1. Clone the Repository

```bash
git clone https://github.com/Junaidsawand/mern-smart-ecommerce.git
cd mern-smart-ecommerce
```

### 2. Start the Backend API

```bash
cd mern-ecommerce-backend
npm install
npm start
```

The API starts on `http://localhost:5000`. Seed the in-memory catalog in your browser or via `curl`:

```bash
curl http://localhost:5000/api/products/seed
```

### 3. Start the Frontend Storefront

In a separate terminal:

```bash
cd mern-ecommerce-frontend
npm install
npm run dev
```

Open the Vite dev URL (typically `http://localhost:5173`). Note that the storefront expects the backend at `http://localhost:5000` and requires `/api/products/seed` to be triggered once after each backend restart.

---

## Screenshots

No local UI screenshots are committed to this repository yet. Product cards in the storefront currently reference stock photography URLs.

---

## Limitations

- **Ephemeral Data:** Because `mongodb-memory-server` runs in RAM, all seeded products and logged interactions reset whenever the backend server restarts.
- **No Authentication or Checkout Flow:** Search bar, cart counter, and user authentication are UI placeholders; `cart`/`purchase` interactions are defined in the Mongoose schema (`Interaction.js`) but not yet wired to frontend actions.
- **No Automated Tests:** Neither backend nor frontend currently includes an automated test suite.

---

## Future Improvements

- [ ] Support configurable persistent MongoDB URIs via `.env` alongside the in-memory fallback.
- [ ] Add collaborative filtering utilizing the `Interaction` history alongside content-based tag similarity.
- [ ] Add interactive search, cart state management, and automated API/UI tests.
- [ ] Add a repository `LICENSE` file.

---

## Author

**Junaid Ahmed** — [@Junaidsawand](https://github.com/Junaidsawand) · [LinkedIn](https://www.linkedin.com/in/junaidsawand/)
