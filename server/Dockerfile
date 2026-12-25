
# Stage 1: Build React frontend
FROM node:22-bookworm-slim AS frontend

WORKDIR /frontend

COPY frontend/package*.json ./

RUN npm ci --include=dev --no-audit --no-fund

COPY frontend/ ./

RUN npm run build

# Stage 2: Django backend
FROM python:3.12-slim-bookworm

ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

WORKDIR /app

COPY requirements.txt ./

RUN pip install --no-cache-dir -r requirements.txt

COPY . ./

COPY --from=frontend /frontend/build /app/frontend/build

RUN sed -i 's/\r$//' /app/entrypoint.sh \
    && chmod +x /app/entrypoint.sh

EXPOSE 8000

ENTRYPOINT ["/bin/sh", "/app/entrypoint.sh"]

CMD ["sh", "-c", "gunicorn --bind 0.0.0.0:${PORT:-8000} --workers 2 djangoproj.wsgi"]
