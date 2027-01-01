# Node.js Lab Experiments 1–10

A beginner-friendly collection of all ten experiments. The examples use Node.js, Express, GraphQL, and MongoDB.

## Requirements
- Node.js 18 or later
- npm
- MongoDB Community Server running locally, or a MongoDB Atlas connection string (Experiments 7–9)

## Setup
```bash
cd NodeJS_Experiments_1_to_10
npm install
```

## Run experiments
Each experiment is in its own folder. Run a file with:
```bash
node exp1-events/custom-event-emitter.js
```
Use the matching file name shown in each folder.

### Experiment 1 — Events and event loop
```bash
node exp1-events/custom-event-emitter.js
node exp1-events/dom-like-events.js
node exp1-events/event-loop.js
```

### Experiment 2 — File CRUD
```bash
node exp2-files/file-crud.js
```

### Experiment 3 — HTTP server
```bash
node exp3-http/server.js
```
Open http://localhost:3000

### Experiment 4 — GraphQL API
```bash
node exp4-graphql/server.js
```
Open http://localhost:4000/graphql. Example query:
```graphql
{
  hello
  students {
    id
    name
    age
  }
}
```

### Experiment 5 — GET, POST, PUT, DELETE routes
```bash
node exp5-routes/server.js
```
Server runs at http://localhost:5000. Test using Postman or curl.

### Experiment 6 — Express pages
```bash
node exp6-express-pages/server.js
```
Open http://localhost:6000, /about, and /contact.

### Experiment 7 — Create database and collection
Start MongoDB locally, then:
```bash
mongosh
```
Paste the commands in `exp7-mongodb-setup/setup.mongodb.js`.

### Experiment 8 — MongoDB CRUD
Set `MONGODB_URI` if needed, then:
```bash
npm run exp8
```

### Experiment 9 — Express + MongoDB REST API
Set the connection string if using Atlas:
```bash
# Windows PowerShell
$env:MONGODB_URI="mongodb://127.0.0.1:27017/studentDB"
# macOS/Linux
export MONGODB_URI="mongodb://127.0.0.1:27017/studentDB"
npm run exp9
```
API runs at http://localhost:7000

Endpoints:
- `POST /students` — add a student (JSON body: `{"name":"Asha","age":21,"course":"BCA"}`)
- `GET /students` — list students
- `PUT /students/:id` — update student fields
- `DELETE /students/:id` — delete a student

### Experiment 10 — GitHub
See `exp10-github/README.md` for Git commands and repository checklist.

## Notes
- The examples are separated so ports and server processes do not conflict.
- Stop a running server with Ctrl+C.
- Do not commit `.env` files or credentials.
