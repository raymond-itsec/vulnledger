FROM caddy:2.11.4-builder-alpine@sha256:ab1676a9f2ccdb1ca0a1cd565ba2ff9590967c587506aa33bb66e2c9befa22f5 AS builder

# Pin caddy-ratelimit to a specific commit. Without an explicit tag/commit,
# xcaddy resolves to the latest at build time - a backdoored release would
# silently land on next image rebuild. Update this commit hash deliberately
# after reviewing the diff at https://github.com/mholt/caddy-ratelimit/commits
RUN xcaddy build v2.11.3 \
  --with github.com/mholt/caddy-ratelimit@v0.1.0

FROM caddy:2.11.4-alpine@sha256:251145d731269e9051fd2012e2243eb24b12ef98de4d5a84c27709cb2a17ce3c

USER root
RUN apk add --no-cache libcap
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
COPY volume-migrate.sh /usr/local/bin/volume-migrate.sh
RUN chmod 0755 /usr/bin/caddy \
  && chmod 0755 /usr/local/bin/volume-migrate.sh \
  && setcap 'cap_net_bind_service=+ep' /usr/bin/caddy \
  && apk del libcap

USER 10001:10001

CMD ["caddy", "run", "--config", "/etc/caddy/Caddyfile", "--adapter", "caddyfile"]
