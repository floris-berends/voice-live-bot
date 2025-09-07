###############################################
# Base stage (shared between build and final) #
###############################################
FROM python:3.12-slim-bookworm AS base

# Environment variables for UV and Python
ENV UV_LINK_MODE=copy \
    UV_COMPILE_BYTECODE=1 \
    UV_PROJECT_ENVIRONMENT=/app/.venv \
    LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH \
    PYTHONUNBUFFERED=1

################################
# Builder stage (compiles deps)#
################################
FROM base AS builder

# Copy UV package manager
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

# Install system dependencies for PortAudio and build tools
RUN apt-get update && apt-get install -y \
    build-essential \
    libportaudio2 \
    portaudio19-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy lockfile and pyproject
COPY uv.lock pyproject.toml /app/

# Sync Python dependencies
RUN uv sync --frozen --no-dev --no-install-project --no-editable --all-packages

# Force rebuild pyaudio against system PortAudio
RUN uv pip install --system --force-reinstall --no-binary :all: pyaudio

# Copy application code
COPY *.py *.md /app/
COPY app /app/app/
COPY static /app/static/
COPY .env /app/

################################
# Final runtime image
################################
FROM base

# Create non-root user
RUN groupadd -r app && useradd -r -d /app -g app -N app

WORKDIR /app

# Copy built app and virtual environment from builder
COPY --from=builder --chown=app:app /app /app

# Expose port
EXPOSE 8000

# Run server
ENTRYPOINT ["/app/.venv/bin/python", "server.py"]
