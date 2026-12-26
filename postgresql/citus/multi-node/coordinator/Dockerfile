ARG BASE_IMAGE=citusdata/citus:14.2.0-pg17
FROM ${BASE_IMAGE}

RUN apt-get update \
    && apt-get install -y --no-install-recommends postgresql-17-cron=1.6.8-1.pgdg13+1 \
    && rm -rf /var/lib/apt/lists/*
