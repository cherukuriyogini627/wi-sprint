# Campus Notice Board

A small Node.js HTTP API that gives students one place to read current campus club notices.

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or later (uses only built-in Node.js modules — no external packages to install)

## Setup

1. Clone this repository and move into the project directory:

   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```

2. Create your local environment file from the template:

   ```bash
   cp .env.example .env
   ```

   On Windows PowerShell:

   ```powershell
   Copy-Item .env.example .env
   ```

3. Update the values in `.env` with your local configuration. Do not commit `.env` to Git.

## Run

Start the server using the script in `package.json`:

```bash
npm start
```

This runs `node src/server.js` and listens on `http://localhost:3000` (or the value of the `PORT` environment variable).

To pass values from `.env` when starting the server on Node.js 20.6 or later:

```bash
node --env-file=.env src/server.js
```

## Endpoints

- `GET /health` — returns `200` with `{"status":"ok"}`
- `GET /notices` — returns `200` with a JSON array of current club notices

## Test

Run the automated tests using the script in `package.json`:

```bash
npm test
```

This runs `node --test tests/*.test.js`.

## Project Structure

- `src/server.js` — HTTP server and notice data
- `tests/notices.test.js` — automated tests using `node:test`
- `docs/PRD.md` — sample product requirements document
- `docs/PROBLEM_STATEMENT.md` — sample problem statement
- `.env.example` — template of environment variables (safe to commit)
- `.gitignore` — keeps secrets, logs, dependencies, and editor files out of Git

## License

MIT
