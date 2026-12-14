
# Book Management REST API

A beginner-friendly REST API built with Node.js and Express. It stores books in memory (no database required).

## Requirements
- Node.js and npm
- Postman (for testing)

## Setup

Open a terminal in this project folder and run:

```bash
npm install
npm start
```

The server runs at `http://localhost:3000`.

## API endpoints

| Method | URL | Purpose |
|---|---|---|
| GET | `/books` | Get all books |
| POST | `/books` | Add a book |
| PUT | `/books/:id` | Update a book |
| DELETE | `/books/:id` | Delete a book |

### POST body (JSON)

```json
{
  "title": "Rich Dad Poor Dad",
  "author": "Robert Kiyosaki"
}
```

### DELETE (JSON)

```json
{
  "message": "Book deleted successfully"
}
```

### PUT body (JSON)

```json
{
  "title": "Updated Book",
  "author": "Updated Author"
}
```

## Notes
- Data is stored in an in-memory array.
- Books reset to the original sample list whenever the server restarts.
- Send `Content-Type: application/json` when sending POST or PUT requests.

<img width="1535" height="862" alt="Screenshot 2026-12-14 215951" src="https://github.com/user-attachments/assets/2a97e83d-fd48-4574-b65c-47de5741b318" />
<img width="1535" height="637" alt="Screenshot 2026-12-14 215849" src="https://github.com/user-attachments/assets/3dd05b73-ab40-4f12-8f65-d3e0d08f7fb8" />
