# Express Movies API

A REST API for a movie catalogue, built with Node.js and Express and designed with secure defaults: strict input validation, security headers with a Content Security Policy, CORS locked to one origin, a request-size limit, generic error responses and optional HTTPS.

Movies are stored in memory, so the API runs without a database and resets when the server restarts.

## Highlights

- **Layered structure:** routes, controllers and middleware live in separate modules.
- **Input validation:** every field is required and must be text, lengths are bounded, the format comes from an allow-list, and unknown fields are dropped before the controller sees the request.
- **Safe route parameters:** a movie id must match `^[a-zA-Z0-9-]+$`, so a malformed id is rejected with a 400 before any lookup.
- **Security headers:** Helmet with a Content Security Policy and a same-site Cross-Origin-Resource-Policy, and no `X-Powered-By` header.
- **Restricted CORS:** browsers may call the API only from the configured frontend origin.
- **Request limits:** JSON bodies are capped at 10 KB.
- **No leaked internals:** a catch-all error handler logs the real error on the server and sends the client a generic message.
- **Configuration from the environment:** settings come from `.env`, and `.env` and certificates are kept out of Git.

## Tech Stack

Node.js · Express 4 · Helmet · cors · dotenv

## Getting Started

You need Node.js 18 or later.

```bash
git clone https://github.com/LEA-GO/express-movies-api.git
cd express-movies-api
npm install
npm start
```

The API listens on <http://localhost:4000>. To change a setting, copy `.env.example` to `.env` and edit it.

| Variable | Purpose | Default |
| --- | --- | --- |
| `PORT` | Port the server listens on | `4000` |
| `APP_NAME` | Name returned by the root route | `SecureAPI` |
| `NODE_ENV` | Environment name, such as `development` or `production` | not set |
| `CLIENT_ORIGIN` | The only origin CORS allows | `http://localhost:5173` |
| `USE_HTTPS` | Set to `true` to serve over HTTPS | `false` |
| `SSL_KEY_PATH`, `SSL_CERT_PATH` | Private key and certificate for HTTPS | `certs/localhost-key.pem`, `certs/localhost-cert.pem` |

### HTTPS

Put a private key and a certificate for `localhost` in `certs/`, for example with [mkcert](https://github.com/FiloSottile/mkcert):

```bash
mkdir certs
mkcert -install
mkcert -key-file certs/localhost-key.pem -cert-file certs/localhost-cert.pem localhost
```

Then set `USE_HTTPS=true` in `.env` and restart the server.

## Endpoints

| Method | Endpoint | Description | Success |
| --- | --- | --- | --- |
| GET | `/` | API name and status | 200 |
| GET | `/health` | Health check that reports whether HTTP or HTTPS is in use | 200 |
| GET | `/api/movies` | List all movies, with summary fields only | 200 |
| GET | `/api/movies/:id` | Get one movie, including its description | 200 |
| POST | `/api/movies` | Add a movie | 201 |

A movie has an `id`, `title`, `director`, `genre`, `format` and `description`. Two movies are loaded at start-up, with the ids `m1` and `m2`.

### Example

```bash
curl -X POST http://localhost:4000/api/movies \
  -H "Content-Type: application/json" \
  -d '{"title":"Inception","director":"Christopher Nolan","genre":"Science Fiction","format":"Digital","description":"A thief who steals secrets through dream-sharing takes on one last job."}'
```

```json
{
  "message": "Movie created",
  "data": {
    "id": "m3",
    "title": "Inception",
    "director": "Christopher Nolan",
    "genre": "Science Fiction",
    "format": "Digital",
    "description": "A thief who steals secrets through dream-sharing takes on one last job."
  }
}
```

## Validation Rules

Every field is required and must be a string. Spaces at either end are trimmed before these checks.

| Field | Rule |
| --- | --- |
| `title` | 2 to 60 characters |
| `director` | 2 to 60 characters |
| `genre` | 2 to 40 characters |
| `format` | `DVD`, `Blu-ray` or `Digital` |
| `description` | 5 to 250 characters |

## Errors

Every error response is JSON in the form `{ "error": "message" }`.

| Status | When |
| --- | --- |
| 400 | Invalid input or a malformed movie id |
| 404 | No movie with that id, or no such route |
| 500 | Anything else: the client gets a generic message, and the details stay in the server log |

## Project Structure

```text
├── index.js                          Entry point: security middleware, routes, error handling, HTTP or HTTPS start-up
├── routes/movieRoutes.js             Route definitions
├── controllers/movieController.js    Request handlers and the in-memory data
├── middleware/
│   ├── validateMovieInput.js         Validation for new movies
│   └── errorHandler.js               Catch-all error handler
└── .env.example                      Configuration template
```

## Known Limitations

- Movies live in memory and reset when the server restarts.
- Ids come from the length of the list, so they would collide if deleting were added.
- Adding a movie does not check for duplicates.

## Author

Designed and built by Leago Tema.
