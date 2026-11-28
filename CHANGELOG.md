# Changelog

## v2.0.0 (2026-11-28)

Complete rewrite of the role. The 2016 implementation no longer ran at
all: it used the `include` directive removed in ansible-core 2.16, rendered
`ssl on;` removed in nginx 1.25, installed nginx from a PPA and required
certificate paths to be threaded through global variables.

### Added

- Per-vhost certificate modes: `letsencrypt` (default), `manual` and
  `none`, set per vhost instead of globally.
- Let's Encrypt issuance with the webroot authenticator: certbot never
  edits the role-managed nginx configuration. ACME challenges are served
  from `/var/lib/acme` ahead of the HTTPS redirect.
- First-run bootstrap: missing certificates render no TLS server block,
  nginx starts on the port-80 configuration, certbot issues what is
  missing and the configuration is re-rendered with TLS — in one run.
- Automatic renewal: the distro certbot timer (`certbot.timer` or
  `certbot-renew.timer`) is enabled, and a deploy hook reloads nginx
  after every successful renewal.
- `balancer_letsencrypt_staging` for testing against the staging CA.
- Balancing method selection per vhost (`least_conn`, `round_robin`,
  `ip_hash`), WebSocket support and an `extra_directives` escape hatch.
- TLS hardening: TLSv1.2/TLSv1.3 only, shared session cache, optional
  HSTS via `balancer_hsts`.
- Validation of vhost entries up front, and `nginx -t` validation of the
  rendered configuration before nginx is ever reloaded.
- Molecule tests on Debian 12/13, Ubuntu 24.04, Rocky Linux 9/10 and
  Fedora 42 — real end-to-end proxying assertions over HTTPS, against
  ansible-core 2.16 and 2.22.

### Changed

- nginx is installed from distro packages everywhere; the Ubuntu nginx
  PPA is gone. EPEL is enabled on the Enterprise Linux family for
  certbot.
- Vhosts render into `/etc/nginx/conf.d/` on every distro; the stock
  `nginx.conf` is left untouched. Only the Debian-family default site is
  removed.
- nginx is reloaded, never restarted, on configuration changes.
- HTTPS redirects now use 301 instead of 302.
- `host` upstreams without a port default to port 80.
- Minimum ansible-core version is now 2.16.

### Removed

- `balancer_ssl_key`, `balancer_ssl_crt`, `balancer_ssl_pem`,
  `balancer_ssl_trusted_crt` and `balancer_ssl_trusted_key` global
  variables — replaced by per-vhost certificate modes.
- `.travis.yml` and the vestigial `tests/` and `tasks/nginx.yml` files.
