# syntax=docker/dockerfile:1
FROM cgr.dev/chainguard/python:latest-dev AS build

USER root
WORKDIR /app
COPY requirements.txt .
RUN --mount=type=secret,id=chainguard_netrc,target=/root/.netrc,required=true \
    python -m venv --without-pip /app/.venv && \
    HOME=/root PIP_CONFIG_FILE=/dev/null \
    python -m pip --isolated --python /app/.venv install --no-cache-dir \
        --disable-pip-version-check \
        --index-url https://libraries.cgr.dev/python/simple/ \
        -r requirements.txt

FROM cgr.dev/chainguard/python:latest

WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
COPY --from=build /app/.venv /app/.venv
COPY app.py .
COPY static/ static/
COPY templates/ templates/
USER 65532:65532
EXPOSE 8000
ENTRYPOINT ["/app/.venv/bin/python", "-m", "gunicorn"]
CMD ["--bind", "0.0.0.0:8000", "app:app"]
