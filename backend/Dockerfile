FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PORT=8000

WORKDIR /app

COPY backend/requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt

COPY backend/app ./app
COPY backend/alembic.ini ./alembic.ini
COPY backend/migrations ./migrations

EXPOSE 8000

# Migrations run as a separate, controlled release step; this process never reloads.
# Keep idle connections open longer than the reverse proxy reuses them: with
# uvicorn's 5 s default, a proxy can pick a connection uvicorn just closed and
# stall until it gives up and reconnects.
CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8000} --timeout-keep-alive ${UVICORN_TIMEOUT_KEEP_ALIVE:-75}"]
