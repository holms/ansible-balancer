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
  (EPEL is enabled for certbot on the Enterprise Linux family).
- For real Let's Encrypt issuance: the vhost's DNS must resolve to the
  target host and port 80 must be reachable from the internet, because
  Let's Encrypt validates over HTTP.

## Vhost format

Each entry in `balancer_vhosts`:

| Field | Required | Default | Description |
|---|---|---|---|
| `name` | yes | — | Server name; also names the upstream block and the config file. Letters, digits, dot, dash, underscore. |
| `upstreams` | yes | — | List of backends as `host` or `host:port`. Port defaults to 80. |
| `cert` | no | `letsencrypt` | `letsencrypt`, `manual` or `none` — see below. |
| `ssl_crt` | yes* | — | Certificate path *on the target host*. *Required when `cert` is `manual`. |
| `ssl_key` | yes* | — | Key path *on the target host*. *Required when `cert` is `manual`. |
| `method` | no | `least_conn` | Balancing method: `least_conn`, `round_robin` (nginx's default — emits no directive) or `ip_hash`. |
| `websocket` | no | `false` | Adds the `Upgrade`/`Connection` headers and HTTP/1.1 proxying needed by WebSocket backends. |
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
skip issuance because the certificates now exist.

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
| `balancer_hsts` | `false` | Add `Strict-Transport-Security` to TLS server blocks. |
| `balancer_acme_webroot` | `/var/lib/acme` | Directory certbot writes ACME challenges to. |

## What the generated configuration looks like

For the first example above (abridged to one vhost):

```
upstream app.example.com {
    least_conn;
    server 10.0.0.1:8000;
    server 10.0.0.2:8000;
}

server {
    listen 80;
    server_name app.example.com;

    # ACME challenges must be served, not redirected, or issuance breaks.
    location /.well-known/acme-challenge/ {
        root /var/lib/acme;
    }

    location / {
        return 301 https://$server_name$request_uri;
    }
}

server {
    listen 443 ssl http2;
    server_name app.example.com;

    ssl_certificate /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;

    location / {
        proxy_pass http://app.example.com;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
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
serve distinguishable content, certificates are pre-seeded self-signed
mocks at the Let's Encrypt live paths (so certbot is never invoked), and
verify performs real end-to-end HTTPS requests through the proxy —
including the critical assertion that ACME challenges are served, not
redirected.

## License

MIT
