FROM caddy:2.11-builder-alpine@sha256:95a5e7e2692b5eb9545aadc5b90a39f6f509bee59c9508a493f83ee902eaef63 AS builder

RUN xcaddy build \
	--with github.com/caddy-dns/hetzner/v2

FROM caddy:2.11-alpine@sha256:f6228111e5fafa1a5238258d0858e103f10599b8d1659a146e7726681a002bb9

COPY --from=builder /usr/bin/caddy /usr/bin/caddy
