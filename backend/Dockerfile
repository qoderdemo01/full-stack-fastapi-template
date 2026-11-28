FROM dockerproxy.net/oven/bun:1 AS frontend-build

WORKDIR /app

COPY package.json bun.lock /app/
COPY frontend/package.json /app/frontend/

WORKDIR /app/frontend

RUN bun install

COPY ./frontend /app/frontend

ARG VITE_API_URL=

RUN bun run build


FROM dockerproxy.net/library/python:3.14

ENV PYTHONUNBUFFERED=1

WORKDIR /app/backend

COPY ./backend/scripts /app/backend/scripts

COPY ./backend/pyproject.toml ./backend/alembic.ini /app/backend/

COPY ./backend/app /app/backend/app

COPY --from=frontend-build /app/backend/app/frontend /app/backend/app/frontend

# Install runtime dependencies from PyPI mirror (uv/sjtu proved unstable here)
RUN pip install --no-cache-dir --index-url https://mirror.sjtu.edu.cn/pypi/web/simple .

WORKDIR /app/backend/

CMD ["fastapi", "run", "--workers", "2"]