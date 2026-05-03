# QuickLink

A lightweight URL shortener built with Flask and SQLite. Paste a long URL, get
a short link back. No sign-up required.

## Features

- Instant link creation without accounts
- Cookie-based ownership so creators can track visits
- Configurable link expiration (default 30 days)
- Background expiration workers that clean up stale links
- Responsive HTML templates

## Quickstart

```bash
pip install -r requirements.txt
cp .env.example .env
python run.py
```

Then open `http://localhost:5000`.

## Docker

```bash
docker build -t quicklink .
docker run -p 5000:5000 quicklink
```

## Configuration

All settings live in `.env`. Key variables:

| Variable | Default |
|----------|---------|
| `APP_SECRET_KEY` | `default-secret-key` |
| `DATABASE_URI` | `sqlite:///quicklink.db` |
| `MAX_URL_LENGTH` | `2000` |
| `DEFAULT_EXPIRATION_DAYS` | `30` |
| `EXPIRE_LINKS_CHECK_TIME_SEC` | `60` |

## License

MIT
