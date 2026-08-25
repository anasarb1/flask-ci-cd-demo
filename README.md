# Flask CI/CD Demo

A minimal Flask app used to demonstrate a real two-stage GitHub Actions pipeline: tests gate the build, and only a passing build gets pushed as a Docker image.

## The pipeline (the actual point of this repo)

`.github/workflows/deploy.yml` runs on every push:

1. **`build-and-test`** — installs dependencies and runs the `pytest` suite (`tests/test_app.py`) against the app
2. **`docker-build`** — only runs if the tests pass; logs into Docker Hub and builds/pushes the image (`anasarb1/flask-ci-cd-demo`)

That dependency (`needs: build-and-test`) is the part worth noting — a broken test suite blocks the image from ever being published.

## App

Two endpoints, enough to have something real to test and containerize:

| Method | Path | Description |
|---|---|---|
| GET | `/` | Returns a simple confirmation string |
| GET | `/health` | Health check, returns `{"status": "healthy"}` |

## Running it locally

```bash
git clone https://github.com/anasarb1/flask-ci-cd-demo.git
cd flask-ci-cd-demo
pip install -r requirements.txt
python app.py
```

Or via Docker:

```bash
docker build -t flask-ci-cd-demo .
docker run -p 5000:5000 flask-ci-cd-demo
```

## Running the tests

```bash
pip install pytest
python -m pytest tests/ -v
```

## Tech stack

Flask, Gunicorn, pytest, Docker, GitHub Actions, Docker Hub
