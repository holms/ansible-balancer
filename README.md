# ansible-balancer

[![Galaxy](https://img.shields.io/badge/dynamic/json?label=galaxy&url=https%3A%2F%2Fgalaxy.ansible.com%2Fapi%2Fv1%2Froles%2F12354%2F&query=summary_fields.versions%5B0%5D.name&logo=ansible)](https://galaxy.ansible.com/holms/balancer)
[![Galaxy downloads](https://img.shields.io/badge/dynamic/json?label=downloads&url=https%3A%2F%2Fgalaxy.ansible.com%2Fapi%2Fv1%2Froles%2F12354%2F&query=download_count&logo=ansible)](https://galaxy.ansible.com/holms/balancer)
[![Molecule](https://github.com/holms/ansible-balancer/actions/workflows/molecule.yml/badge.svg)](https://github.com/holms/ansible-balancer/actions/workflows/molecule.yml)

SSL-terminating [nginx](https://nginx.org) reverse proxy for a list of
virtual hosts, each load-balancing across one or more upstream backends —
with Let's Encrypt certificates issued, renewed and wired in automatically.
Write this:

```yaml
balancer_letsencrypt_email: admin@example.com
balancer_vhosts:
  - { name: app.example.com, upstreams: ["10.0.0.1:8000", "10.0.0.2:8000"] }
  - { name: ws.example.com, upstreams: ["10.0.0.3"], websocket: true }
```

Get, per vhost: an upstream block, a port-80 redirect to HTTPS with the
ACME challenge path carved out ahead of it, a hardened TLS server block
proxying to the backends, certificates issued and renewed by certbot, and
nginx reloaded — never restarted — on every change.

## Requirements

- ansible-core >= 2.16
- Tested on Debian 12/13, Ubuntu 24.04, Rocky Linux 9/10, Fedora 42.
  nginx and certbot are installed from distro packages everywhere
  (EPEL is enabled for certbot on the Enterprise Linux family, including
  on cloud images that ship `epel-release` preinstalled but disabled).
- For real Let's Encrypt issuance: the vhost's DNS must resolve to the
  target host and ports 80/443 must be reachable from the internet,
  because Let's Encrypt validates over HTTP and clients need TLS.
  Something has to open the host firewall — the sibling role
  [holms.nftables](https://galaxy.ansible.com/holms/nftables) is one
  option.
- SELinux is handled on the Enterprise Linux family: when it is enabled,
  the role turns on the `httpd_can_network_connect` boolean (without it
  every proxied request is a 502 on enforcing systems) and labels the
  ACME webroot `httpd_sys_content_t` so nginx can read it.

## Vhost format

Each entry in `balancer_vhosts`:

| Field | Required | Default | Description |
|---|---|---|---|
| `name` | yes | — | Server name; also names the upstream block and the config file. Letters, digits, dot, dash, underscore. Must be unique across the list. |
| `upstreams` | yes | — | List of backends as `host` or `host:port` (IPv6 as `[::1]:port`). Port defaults to 80. |
| `aliases` | no | `[]` | Additional server names. They join the `server_name` and, for `letsencrypt`, the certificate's SANs — see below. Every server name must be unique across all vhosts, because nginx resolves collisions by shadowing all but one of them silently. |
| `cert` | no | `letsencrypt` | `letsencrypt`, `manual` or `none` — see below. |
| `ssl_crt` | yes* | — | Certificate path *on the target host*. *Required when `cert` is `manual`. |
| `ssl_key` | yes* | — | Key path *on the target host*. *Required when `cert` is `manual`. |
| `method` | no | `least_conn` | Balancing method: `least_conn`, `round_robin` (nginx's default — emits no directive) or `ip_hash`. |
| `websocket` | no | `false` | Adds the `Upgrade`/`Connection` headers, HTTP/1.1 proxying and a one-hour `proxy_read_timeout` (nginx's 60s default kills idle WebSockets). |
| `extra_directives` | no | `[]` | Escape hatch: raw lines added inside the proxying server block (the TLS one, or the port-80 one when `cert` is `none`). |

## Certificate modes

### `letsencrypt` (default)

Port 80 serves `/.well-known/acme-challenge/` from the webroot
(`/var/lib/acme`) *before* the HTTPS redirect, so issuance keeps working on
every renewal; everything else redirects with a 301. certbot issues missing
certificates with the **webroot authenticator** — never `--nginx`, so
certbot never touches the configuration this role manages. The TLS block
uses `/etc/letsencrypt/live/<name>/{fullchain,privkey}.pem`.

```yaml
balancer_letsencrypt_email: admin@example.com   # required
balancer_vhosts:
  - { name: app.example.com, upstreams: ["10.0.0.1:8000"] }
```

Renewal is scheduled by the distro certbot package (`certbot.timer` on
Debian/Ubuntu, `certbot-renew.timer` on the RHEL family, with a cron
fallback on Debian/Ubuntu); the role enables whichever timer exists. A
deploy hook at `/etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh`
reloads nginx after every successful renewal so new certificates are
picked up without manual intervention.

First-run bootstrap is handled: certificates that don't exist yet render
no TLS server block (which nginx couldn't load), nginx starts on the
port-80 configuration, certbot issues what is missing, and the
configuration is re-rendered with TLS — all in one run. Later runs only
skip issuance because the certificates now exist. While a certificate is
still missing, the port-80 server answers **503** instead of redirecting
clients to a TLS port nothing listens on.

Aliases become SANs on the certificate, with the primary `name` first:

```yaml
- { name: app.example.com, aliases: ["www.app.example.com"], upstreams: ["10.0.0.1:8000"] }
```

The role compares the SANs of the existing certificate against `name +
aliases` on every run: if the certificate no longer covers every name
(e.g. an alias was added), it is reissued with `--expand`; if it covers
them, issuance is skipped entirely. Redirects use the requested Host
(`$host`), so `www` stays `www` instead of canonicalizing to the primary
name.

Issuance failures are resilient: a vhost that fails issuance (DNS not
pointing at the host yet, rate limits, ...) cannot strand its siblings.
The run completes the full configuration for every vhost, reloads nginx
and only then fails, naming the vhosts whose issuance failed — their
port-80 servers keep answering 503, everything else is already live, and
re-running the role retries.

Set `balancer_letsencrypt_staging: true` to issue against the Let's
Encrypt *staging* CA instead of production. Use it when testing end-to-end
issuance yourself to avoid the production rate limits; the resulting
certificates are untrusted, so don't forget to turn it back off.

### `manual`

You manage the certificate yourself (or it already lives on the host).
Port 80 redirects to HTTPS; the TLS block references your paths:

```yaml
balancer_vhosts:
  - name: app.example.com
    upstreams: ["10.0.0.1:8000"]
    cert: manual
    ssl_crt: /etc/ssl/private/app.crt
    ssl_key: /etc/ssl/private/app.key
```

### `none`

Plain HTTP: the port-80 server proxies directly, no TLS, no redirect:

```yaml
balancer_vhosts:
  - { name: internal.example.com, upstreams: ["10.0.0.1:8000"], cert: none }
```

## Role variables

| Variable | Default | Description |
|---|---|---|
| `balancer_vhosts` | `[]` | Virtual hosts, see above. |
| `balancer_letsencrypt_email` | `""` | Contact address for Let's Encrypt. Required when any vhost uses `cert: letsencrypt` — the role asserts this. |
| `balancer_letsencrypt_staging` | `false` | Issue against the Let's Encrypt staging CA (untrusted certificates, no rate limits) — for testing. |
| `balancer_hsts` | `false` | Add `Strict-Transport-Security` (`max-age=63072000`, two years) to TLS server blocks. |
| `balancer_hsts_include_subdomains` | `false` | Append `includeSubDomains` to the HSTS header. |
| `balancer_hsts_preload` | `false` | Append `preload` — the mark browser preload lists require. Hard to undo (removal takes months); requires `balancer_hsts` and `balancer_hsts_include_subdomains`, which the role asserts. |
| `balancer_server_tokens` | `false` | `false` renders `server_tokens off` in every server block, hiding the nginx version in the `Server` header and error pages. `true` renders nothing. |
| `balancer_ssl_ciphers` | Mozilla intermediate list | TLS 1.2 cipher list — ECDHE key exchange and AEAD ciphers only; also renders `ssl_prefer_server_ciphers off`. TLS 1.3 suites are not configurable through `ssl_ciphers`. `""` renders neither directive, keeping the distro default. |
| `balancer_ssl_session_tickets` | `false` | `false` renders `ssl_session_tickets off` — a long-running nginx never rotates the ticket key, undermining forward secrecy. `true` renders nothing. |
| `balancer_acme_webroot` | `/var/lib/acme` | Directory certbot writes ACME challenges to. |
| `balancer_ipv6` | `true` | Listen on `[::]:80`/`[::]:443` in addition to IPv4. Disable on hosts whose kernel has IPv6 disabled, where binding `[::]` fails. |
| `balancer_upstream_keepalive` | `32` | Keepalive connections to upstreams. Enables HTTP/1.1 proxying with the `Connection` header cleared, which is what makes it effective. `0` disables. |
| `balancer_catchall` | `true` | Render a default server: port 80 answers 444 (connection closed, no response) for unmatched Host headers, port 443 rejects the TLS handshake for unmatched SNI (`ssl_reject_handshake`). Exactly one `default_server` may exist per socket — disable this if another tool defines one. |
| `balancer_certbot_command` | `certbot` | certbot executable used for issuance. Internal/testing escape hatch. |

All of these directives render at *server* level, never at http level —
the stock `nginx.conf` belongs to the distro, and a duplicate http-level
directive would fail `nginx -t`. With `balancer_hsts: true` the
configuration scores **A+** on SSL Labs. OCSP stapling is deliberately
absent: Let's Encrypt has retired its OCSP service, so
`ssl_stapling`/`ssl_stapling_verify` would gain nothing.

## What the generated configuration looks like

For the first example above (abridged to one vhost):

```
# holms.balancer managed

upstream app.example.com {
    least_conn;
    server 10.0.0.1:8000;
    server 10.0.0.2:8000;
    keepalive 32;
}

server {
    listen 80;
    listen [::]:80;
    server_name app.example.com;
    server_tokens off;

    # ACME challenges must be served, not redirected, or issuance breaks.
    location /.well-known/acme-challenge/ {
        root /var/lib/acme;
    }

    location / {
        # $host rather than $server_name, so aliased names keep their name.
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name app.example.com;

    ssl_certificate /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
    ssl_prefer_server_ciphers off;
    ssl_session_tickets off;
    server_tokens off;

    location / {
        proxy_pass http://app.example.com;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Connection '';
        client_max_body_size 200M;
        proxy_buffering off;
    }
}
```

Vhosts render into `/etc/nginx/conf.d/<name>.conf` on every distro, which
the stock `nginx.conf` includes everywhere; the file itself is left
untouched. Only the Debian-family default site (`sites-enabled/default`)
is removed. Every change is validated with `nginx -t` before the running
nginx is asked to reload, so a broken configuration fails the run instead
of the service.

Each rendered file starts with the marker line `# holms.balancer managed`.
On every run the role scans `conf.d` for files carrying that marker and
deletes the ones matching no active vhost — renaming or removing a vhost
does not leave its server block behind. Files without the marker are
never touched. The catch-all default server lives at
`/etc/nginx/conf.d/00-balancer-catchall.conf` (so it sorts first) and is
exempt while `balancer_catchall` is on; turn the flag off and it is
deleted.

## Example playbook

```yaml
- hosts: balancers
  become: true
  vars:
    balancer_letsencrypt_email: admin@example.com
    balancer_vhosts:
      - { name: app.example.com, upstreams: ["10.0.0.1:8000", "10.0.0.2:8000"] }
      - { name: ws.example.com, upstreams: ["10.0.0.3:3000"], websocket: true }
      - { name: legacy.example.com, upstreams: ["10.0.0.4"], cert: manual, ssl_crt: /etc/ssl/legacy.crt, ssl_key: /etc/ssl/legacy.key }
      - { name: internal.example.com, upstreams: ["10.0.0.5"], cert: none }
  roles:
    - holms.balancer
```

## Testing

```
pip install -r requirements.txt
ansible-galaxy collection install -r molecule/default/requirements.yml
molecule test                                   # all distros
MOLECULE_PLATFORM=molecule-debian13 molecule test   # one distro
```

Tests run against real systemd containers on Podman: two Python backends
serve distinguishable content, and a fake `certbot` shim stands in for
the real one (via `balancer_certbot_command`). The shim emulates the webroot
issuance contract exactly: it writes an ACME token into the webroot,
verifies nginx serves it over HTTP for the vhost — proving the challenge
plumbing end to end — and only then materializes a self-signed
certificate with matching SANs at the real Let's Encrypt live paths.
Tests cover the three certificate states (already valid, missing,
SAN-incomplete with `--expand` reissuance), the bootstrap path where a
vhost gets its certificate mid-run, failure resilience for a vhost whose
issuance always fails, stale-configuration cleanup, the catch-all default
server, and real end-to-end HTTPS requests through the proxy — including
the critical assertion that ACME challenges are served, not redirected.

## License

MIT
