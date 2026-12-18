# WSGI service environment

FROM ubuntu:24.04

RUN \
    export DEBIAN_FRONTEND=noninteractive && \
    apt-get update && \
    apt-get upgrade -qy && \
    apt-get install -qy locales python3 uwsgi uwsgi-plugin-python3 ca-certificates && \
    apt-get clean

# Ubuntu 24.04 is based on Debian trixie -> update uv image when available
COPY --from=ghcr.io/astral-sh/uv:bookworm /usr/local/bin/uv /usr/local/bin/uvx /bin/

# Set locale (i.e. for psql client_encoding)
RUN locale-gen en_US.UTF-8
ENV LOCALE en_US

ENV UV_COMPILE_BYTECODE=1

ENV SERVICE_UID=33
ENV SERVICE_GID=33
ENV SERVICE_MOUNTPOINT='/'
# http://uwsgi-docs.readthedocs.io/en/latest/Options.html#buffer-size
ENV REQ_HEADER_BUFFER_SIZE=12288
ENV UWSGI_PROCESSES=1
ENV UWSGI_THREADS=4
ENV UWSGI_EXTRA=""
ENV PGSERVICEFILE="/srv/pg_service.conf"

STOPSIGNAL SIGINT

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
