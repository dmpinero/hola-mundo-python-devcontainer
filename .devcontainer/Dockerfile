FROM python:3.11-slim

# Herramientas de dev mínimas
RUN apt-get update && apt-get install -y git curl --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace
