FROM adonato/query-exporter:5.3.0@sha256:ac464ebff318e1db0b53512fc371bfce2293f0d40779063f3f72bfb361515922

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
