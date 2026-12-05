# RoomMatch

RoomMatch includes a static website that can be hosted on GitHub Pages, plus a Flask/SQLite version for local or server hosting.

## GitHub Pages

GitHub Pages only serves static files; it cannot run Flask or SQLite. The root `index.html` is a self-contained browser app that provides student registration, roommate matching, and room assignments. It saves data in the current browser's local storage, so data is not shared with other visitors, browsers, or devices.

To publish it:

1. Push this repository to GitHub.
2. In **Settings → Pages**, choose **GitHub Actions** as the build and deployment source.
3. Push to the `main` branch (or run the **Deploy GitHub Pages** workflow manually). The workflow publishes only `index.html`.

The static website runs entirely in each visitor's browser; it does not use or expose the Flask database.

## Run the Flask/SQLite version

```bash
pip install -r requirements.txt
python main.py
```

Open `http://127.0.0.1:8000`. This version stores student profiles and room assignments in SQLite.

### Environment variables

- `HOST` (default: `0.0.0.0` in `main.py`)
- `PORT` (default: `8000`)
- `ROOMMATCH_SECRET_KEY` (recommended in production)
- `DEBUG` (only for local dev when running `app.py` directly)

Example:

```bash
HOST=0.0.0.0 PORT=8080 ROOMMATCH_SECRET_KEY="your-secret" python main.py
```

The WSGI entrypoint is `wsgi.py` (`application`).

## Tests

```bash
python -m unittest test_system.py test_dbms.py
```

The SQLite database has indexed student and room-assignment tables and supports search, pagination, matching, and automatic/manual room assignment.
