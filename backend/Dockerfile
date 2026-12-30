FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1 \
    HOME=/tmp \
    TMPDIR=/tmp

# Build deps for psycopg/pyproj wheels are not needed (binary wheels), but curl
# is useful for container-level health probing.
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd --system --gid 1001 appuser \
    && useradd --system --uid 1001 --gid appuser --home-dir /tmp --shell /usr/sbin/nologin appuser

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY --chown=appuser:appuser . .

# Named volume /data/cache inherits this ownership on first create.
RUN mkdir -p /data/cache \
    && chown -R appuser:appuser /data/cache

USER appuser

EXPOSE 8000

CMD ["uvicorn", "firewatch.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
