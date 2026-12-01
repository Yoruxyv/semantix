FROM ghcr.io/astral-sh/uv:0.12.22@sha256:f513a91fc62fe7c17567eee97230dd198e43edb8a9fbecca843714a4358fe1bc AS uv

FROM python:3.14.10-slim@sha256:970b9cf6bb33bc54e34bff9263de57460841813dd5a3d83d3a4e183b21c54f8a AS builder

COPY --from=uv /uv /uvx /bin/

ENV UV_NO_CACHE=1 \
    UV_PYTHON_DOWNLOADS=never \
    UV_PROJECT_ENVIRONMENT=/app/.venv

WORKDIR /apps/server

COPY apps/server/pyproject.toml apps/server/uv.lock ./
COPY packages/cache /packages/cache
RUN uv sync --locked --extra redis --extra mysql --no-dev --no-install-project

COPY apps/server/app ./app
RUN uv sync --locked --extra redis --extra mysql --no-dev --no-editable

FROM python:3.14.10-slim@sha256:970b9cf6bb33bc54e34bff9263de57460841813dd5a3d83d3a4e183b21c54f8a AS runtime

ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

RUN apt-get update \
    && apt-get upgrade --yes --no-install-recommends \
    && apt-get install --only-upgrade --yes --no-install-recommends \
        libc-bin \
        libc6 \
        perl-base \
        gzip \
        libpcre2-8-0 \
        libsqlite3-0 \
        libssl3t64 \
        openssl \
        openssl-provider-legacy \
    && rm -rf /var/lib/apt/lists/* \
    && addgroup --system app \
    && adduser --system --ingroup app app \
    && SYSTEM_SITE_PACKAGES="$(python -c 'import site; print(site.getsitepackages()[0])')" \
    && rm -rf "$SYSTEM_SITE_PACKAGES"/pip* \
        "$SYSTEM_SITE_PACKAGES"/setuptools* \
        "$SYSTEM_SITE_PACKAGES"/wheel* \
    && rm -f /usr/local/bin/pip* /usr/bin/openssl

COPY --from=builder --chown=app:app /app/.venv /app/.venv

USER app

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
