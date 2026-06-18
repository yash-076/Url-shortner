# URL Shortener

A simple Go-based URL shortener service built with the standard library. It exposes endpoints to shorten URLs and redirect short links to their original destinations. The application stores data in-memory using a Go map, which makes it ideal for learning, prototyping, or a small local service.

## Project Structure

- `main.go` - main application file containing request handlers, in-memory data storage, and the HTTP server.
- `go.mod` - Go module file for dependency and version management.

## How It Works

The service provides two main responsibilities:

1. Accept a long URL and create a shortened identifier.
2. Redirect requests for that shortened identifier back to the original URL.

### Key components

- `type URL` - struct used to store each shortened URL entry with fields:
  - `ID` - unique identifier for the shortened URL
  - `OriginalURL` - the destination URL
  - `ShortURL` - the generated short ID
  - `CreationDate` - timestamp when the entry was created

- `urlDB` - in-memory map that stores shortened URLs, keyed by the generated ID.

- `generateShortURL(originalURL string) string` - creates a stable 8-character short code from the original URL using MD5 hashing. It produces the same short code for identical URLs.

- `createURL(originalURL string) string` - stores a new entry in `urlDB` and returns the short code.

- `getURL(id string) (URL, error)` - retrieves a stored URL entry by its ID.

## HTTP Endpoints

### `GET /`

- Response: `Server is Live.....`
- Purpose: basic health check and confirmation that the server is running.

### `POST /shorten`

- Accepts a JSON request body with the field:
  - `url` - the original URL to shorten

- Example request:
  ```json
  {
    "url": "https://example.com/some/long/path"
  }
  ```

- Example response:
  ```json
  {
    "short_url": "a1b2c3d4"
  }
  ```

- Internals:
  - Decodes JSON from the request body.
  - Generates a stable short code using MD5.
  - Saves the mapping in the in-memory `urlDB`.

### `GET /redirect/{id}`

- Redirects the client to the original URL stored for the given `{id}`.
- Example request: `GET /redirect/a1b2c3d4`
- Behavior:
  - Looks up the ID in `urlDB`.
  - If found, responds with an HTTP 302 redirect to the original URL.
  - If not found, responds with HTTP 404.

## Example Flow

1. Client sends `POST /shorten` with `{"url":"https://example.com/long-url"}`.
2. Server generates a short code, e.g. `abc12345`.
3. Server stores the mapping in memory.
4. Client receives `{ "short_url": "abc12345" }`.
5. Client opens `GET /redirect/abc12345`.
6. Server redirects to `https://example.com/long-url`.

## Running Locally

1. Open a terminal in the project folder.
2. Run:
   ```bash
   go run main.go
   ```
3. The server starts on port `3000`.
4. Open `http://localhost:3000/` to verify the server is live.

## Notes and Limitations

- Data is stored in memory only. Restarting the server clears all stored URLs.
- The short code is derived from MD5 of the original URL and truncated to 8 characters. Identical URLs will produce the same shortened code.
- No persistence layer is included. For production usage, add a database or external storage.
- There is no custom alias support, expiration, rate limiting, or analytics.
- The service does not validate the input URL beyond JSON decoding. Ensure clients send valid, complete URLs.

## Possible Improvements

- Add persistent storage using a database (SQLite, PostgreSQL, Redis, etc.).
- Add URL validation and normalization.
- Add a management dashboard or admin endpoint.
- Allow custom aliases or vanity URLs.
- Add expiry and deletion support for short links.
- Add metrics, usage analytics, and logging.

## Author
- Built as a learning URL shortener using Go standard library.
