# NYU SWAP — Backend API

A REST API backend for **NYU SWAP**, a university marketplace where students can
buy, sell, and swap items within their campus community. Users can list products,
manage a shopping cart and saved/favorites list, follow other users, message each
other, and look up residence halls.

This repository contains the Flask API server, its MongoDB data layer, and a
React frontend prototype (`nyu-swap/`). The sections below focus on the backend.

> Built as a group project. See [`ProgressAndGoals.md`](ProgressAndGoals.md) for
> the original milestones and goals.

## Tech stack

- **Python 3.8+**
- **Flask** + **Flask-RESTX** — REST API and auto-generated Swagger docs
- **Flask-CORS** — cross-origin support for the frontend
- **MongoDB** (via **PyMongo**) — local instance or MongoDB Atlas in the cloud
- **Werkzeug** — password hashing (`scrypt`)
- **pytest** + **flake8** — testing and linting
- **Docker** — containerized runtime

## Project layout

```
.
├── server/              # Flask app — API endpoints
│   ├── endpoints.py     # All route definitions (Flask-RESTX Resources)
│   └── tests/           # Endpoint tests
├── data/                # Data-access layer (one module per concern)
│   ├── db_connect.py    # MongoDB connection + CRUD helpers
│   ├── users.py         # User accounts, cart, saved list
│   ├── add_product.py / get_product.py / delete_product.py
│   ├── add_followers.py / get_followers.py
│   ├── add_convo.py / get_convo.py / update_convo.py / delete_convo.py
│   ├── res_add.py       # Residence halls
│   ├── health_check.py  # DB connectivity check
│   └── tests/           # Data-layer tests
├── nyu-swap/            # React frontend prototype
├── Dockerfile
├── requirements.txt
├── requirements-dev.txt
├── makefile / common.mk # Lint + test + deploy targets
└── local.sh            # Run the server locally
```

## Architecture

The backend is split into two layers:

- **`server/endpoints.py`** defines the HTTP API using Flask-RESTX `Resource`
  classes. It handles request parsing, validation, and response codes.
- **`data/`** is the data-access layer. Each module exposes plain Python
  functions that talk to MongoDB through the shared helpers in
  `data/db_connect.py` (`insert_one`, `fetch_one`, `fetch_all`, `update_one`,
  `del_one`). Endpoints call into these modules rather than touching the database
  directly.

User passwords are hashed with `scrypt` (Werkzeug) before storage.

## Getting started

### Prerequisites

- Python 3.8 or newer
- MongoDB running locally (`mongodb://127.0.0.1:27017/`), **or** a MongoDB Atlas
  cluster for cloud mode

### 1. Install dependencies

```bash
pip install -r requirements.txt
pip install -r requirements-dev.txt   # adds pytest, flake8, etc.
```

### 2. Configure the database

By default the app connects to a **local** MongoDB instance. To use MongoDB in
the cloud (Atlas), set the following environment variables:

| Variable           | Description                                            |
| ------------------ | ------------------------------------------------------ |
| `CLOUD_MONGO`      | Set to `1` to use the cloud cluster (default `0`/local) |
| `MONGODB_PASSWORD` | Atlas database password (required when `CLOUD_MONGO=1`) |

The database name is `doprotoDB`.

### 3. Run the server

Locally (uses the helper script — serves on `http://127.0.0.1:8000`):

```bash
./local.sh
```

Or run Flask directly:

```bash
PYTHONPATH=$(pwd) FLASK_APP=server.endpoints flask run --debug --port=8000
```

Once running, interactive Swagger API docs are available at the server root
(`/`), courtesy of Flask-RESTX.

## Running with Docker

```bash
docker build -t nyu-swap-backend .
docker run -p 5000:5000 nyu-swap-backend
```

The image lints the code with `flake8` during build and serves the API on port
`5000`.

## Testing & linting

```bash
make tests      # runs lint + pytest for both server/ and data/
make lint       # flake8 on server/ and data/
make pytests    # pytest only
```

## API overview

All endpoints are defined in [`server/endpoints.py`](server/endpoints.py).

### Health

| Method | Endpoint         | Description                  |
| ------ | ---------------- | ---------------------------- |
| GET    | `/health_check`  | Check the MongoDB connection |

### Users

| Method | Endpoint                  | Description                       |
| ------ | ------------------------- | --------------------------------- |
| GET    | `/users`                  | List all users (developer view)   |
| POST   | `/users`                  | Create a new user                 |
| GET    | `/users/<username>`       | Get a user by username            |
| PUT    | `/users/<username>`       | Update a user's profile           |
| DELETE | `/users/delete/<username>`| Delete a user                     |
| POST   | `/users/login`            | Authenticate a user login         |

### Products

| Method | Endpoint                  | Description                       |
| ------ | ------------------------- | --------------------------------- |
| GET    | `/product`                | List all products                 |
| POST   | `/product`                | Create a new product              |
| GET    | `/product/<product_id>`   | Get a product by ID               |
| DELETE | `/product/<product_id>`   | Delete a product                  |
| PUT    | `/update_product`         | Update a product                  |
| GET    | `/get_product_form`       | Get the product submission form   |

### Shopping cart & saved items

| Method | Endpoint                  | Description                          |
| ------ | ------------------------- | ------------------------------------ |
| GET    | `/shopping_cart/<username>` | Get a user's shopping cart         |
| POST   | `/shopping_cart/<username>` | Add a product to the cart          |
| DELETE | `/shopping_cart/<username>` | Remove a product from the cart     |
| GET    | `/saved/<username>`       | Get a user's saved/favorited items   |
| POST   | `/saved/<username>`       | Add a product to the saved list      |
| DELETE | `/saved/<username>`       | Remove a product from the saved list |

### Followers

| Method | Endpoint          | Description                  |
| ------ | ----------------- | ---------------------------- |
| GET    | `/followers`      | List all followers           |
| POST   | `/add_followers`  | Add a follower for a user    |

### Messaging

| Method | Endpoint                       | Description                          |
| ------ | ------------------------------ | ------------------------------------ |
| GET    | `/messages/<user1>/<user2>`    | Get the conversation between users   |
| POST   | `/messages/<user1>/<user2>`    | Start/add to a conversation          |
| DELETE | `/messages/<user1>/<user2>`    | Delete a conversation                |

### Residence halls

| Method | Endpoint                     | Description                       |
| ------ | ---------------------------- | --------------------------------- |
| GET    | `/res_hall`                  | List all residence halls          |
| POST   | `/res_hall`                  | Add a residence hall              |
| GET    | `/res_hall/<res_hall>`       | Get a residence hall's address    |
| DELETE | `/res_hall/delete/<res_id>`  | Delete a residence hall           |

## Frontend

A React prototype lives in [`nyu-swap/`](nyu-swap/). To run it:

```bash
cd nyu-swap
npm install
npm start
```

## License

See [`LICENSE`](LICENSE).
