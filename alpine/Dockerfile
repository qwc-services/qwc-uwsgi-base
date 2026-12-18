# WSGI service environment

FROM alpine:3.23

RUN \
  apk --no-cache --update upgrade && \
  apk add --no-cache --update shadow python3 uwsgi uwsgi-python3
COPY --from=ghcr.io/astral-sh/uv:alpine3.23 /usr/local/bin/uv /usr/local/bin/uvx /bin/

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

ENTRYPOINT ["/bin/sh", "-c", "\
    UID_GID_ARGS=''; \
    if [ -n \"$SERVICE_UID\" ]; then \
      UID_GID_ARGS=\"$UID_GID_ARGS --uid $SERVICE_UID\"; \
    fi; \
    if [ -n \"$SERVICE_GID\" ]; then \
      UID_GID_ARGS=\"$UID_GID_ARGS --gid $SERVICE_GID\"; \
    fi; \
    HOME=/tmp uwsgi --http-socket :9090 --buffer-size $REQ_HEADER_BUFFER_SIZE --processes $UWSGI_PROCESSES \
    --threads $UWSGI_THREADS --plugins python3 $UWSGI_EXTRA --protocol uwsgi --wsgi-disable-file-wrapper \
    $UID_GID_ARGS --master --chdir /srv/qwc_service --virtualenv /srv/qwc_service/.venv \
    --mount $SERVICE_MOUNTPOINT=server:app --manage-script-name"]
