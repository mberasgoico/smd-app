# smd-app

Personal finance ledger for the command line.

## Run it

    uv run ledger balance
    uv run ledger spending

## Run it with Docker

The API, a PostgreSQL database and the web page, each in its own container.

1. Copy `.env.example` to `.env`, and in `.env` choose a password of your own
   for the database. `.env` is never committed.

        cp .env.example .env

2. Build and start everything:

        docker compose up --build

3. Open the page at http://localhost:8080. The API is at
   http://localhost:8000/api (its documentation at http://localhost:8000/docs).

4. Load the CSV file into the database, from your laptop, with the password of
   your `.env` in place of `<password>`:

        DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

`docker compose down` stops the application; the data stays in the volume
`pgdata` for the next `docker compose up`. `docker compose down -v` deletes it.

## Author

mberasgoico
