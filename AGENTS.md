# AGENTS.md

## Cursor Cloud specific instructions

### Overview

py-blog is a single-file Python blog (FastAPI + SQLite + Jinja2). The entire application lives in `blog.py`. No Node.js, no Docker, no build step required.

### Running the application

```bash
BLOG_ADMIN_PASSWORD=test123 BLOG_HOST=0.0.0.0 python3 blog.py
```

- Default port: `8765`. Public UI at `/`, admin login at `/admin/login`.
- Set `BLOG_HOST=0.0.0.0` to allow access from the browser pane (default `127.0.0.1` only accepts local connections).
- If `BLOG_ADMIN_PASSWORD` is not set and no password hash exists in the DB, a random password is printed once at startup—easy to miss in logs.
- SQLite database is auto-created at `data/blog.sqlite3` on first run.

### Lint / Test / Build

- No automated test suite or lint configuration exists in the repo. Code correctness is verified by running the app and interacting with it.
- No build step—run `python3 blog.py` directly.

### Environment variables

See the table in `README.md` for the full list. Key ones for dev: `BLOG_ADMIN_PASSWORD`, `BLOG_HOST`, `BLOG_PORT`, `BLOG_DATA_DIR`.
