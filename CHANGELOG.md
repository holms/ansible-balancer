# Changelog

## v2.1.0 (unreleased)

### Added

- SELinux support on the Enterprise Linux family: when SELinux is enabled
  the role turns on the `httpd_can_network_connect` boolean (without it
  every proxied request is a 502 on enforcing systems) and labels the
  ACME webroot `httpd_sys_content_t` persistently with
  `semanage fcontext`/`restorecon` so nginx can read it. Validated on a
  real enforcing Rocky Linux 9 VM; containers have SELinux disabled, so
  nothing changes there.
- Per-vhost `aliases`: additional server names join the `server_name`
  and, for `letsencrypt` vhosts, the certificate SANs. The role compares
  the existing certificate's SANs against `name + aliases` on every run
  and reissues with `--expand` when coverage is incomplete; fully covered
  certificates are left untouched. Redirects now use `$host`, so aliased
  names keep their name instead of canonicalizing to the primary.
- Failure resilience: issuance failures no longer abort the run mid-way.
  The configuration is completed for every vhost, nginx is reloaded and
  only then does the run fail, naming the vhosts whose issuance failed.
- While a Let's Encrypt certificate is still missing, the port-80 server
  answers 503 instead of redirecting clients to a TLS port nothing
  listens on yet.
- Stale vhost cleanup: files in `/etc/nginx/conf.d` carrying the role's
  marker line (`# holms.balancer managed`) that match no active vhost are
  deleted. Files without the marker are never touched.
- Catch-all default server (`balancer_catchall`, default on): port 80
  answers 444 for unmatched Host headers and port 443 rejects the TLS
  handshake for unmatched SNI via `ssl_reject_handshake`.
- IPv6 listeners (`balancer_ipv6`, default on): every server also listens
  on `[::]`. Disable on hosts whose kernel has IPv6 disabled.
- Upstream keepalive (`balancer_upstream_keepalive`, default 32):
  `keepalive` in the upstream block plus HTTP/1.1 proxying with the
  `Connection` header cleared, which is what makes it effective.
- WebSocket vhosts now set `proxy_read_timeout 3600s` — nginx's 60s
  default kills idle WebSockets.
- `balancer_certbot_command` (internal/testing): the certbot executable
  used for issuance.
- TLS hardening, all rendered at server level: `server_tokens off`
  (`balancer_server_tokens`, default off — hides the nginx version),
  a Mozilla-intermediate TLS 1.2 cipher list with
  `ssl_prefer_server_ciphers off` (`balancer_ssl_ciphers`, empty string
  keeps the distro default), `ssl_session_tickets off`
  (`balancer_ssl_session_tickets`, default off — nginx never rotates
  ticket keys, undermining forward secrecy), and HSTS suffixes
  `includeSubDomains`/`preload` (`balancer_hsts_include_subdomains`,
  `balancer_hsts_preload`; the role asserts that preload implies HSTS
  and includeSubDomains). With `balancer_hsts` enabled the
  configuration scores A+ on SSL Labs; OCSP stapling is deliberately
  absent because Let's Encrypt retired its OCSP service.
- Input hardening: upstream entries are validated against
  `host[:port]`/`[v6]:port` shapes, aliases against the server-name
  alphabet, and vhost names must be unique. Server names must be unique
  across all vhosts' names and aliases — nginx resolves such collisions
  silently, shadowing all but one of the blocks. certbot is invoked in
  argv form.
- Molecule now exercises real issuance end to end through a fake certbot
  shim that validates the ACME plumbing over HTTP before materializing
  self-signed certificates: the bootstrap path (certificate issued
  mid-run), SAN-incomplete reissuance, failure resilience, stale cleanup
  and the catch-all are all tested.

### Fixed

- certbot installation on the Enterprise Linux family now uses
  `enablerepo: epel` for the transaction: the Rocky/Alma cloud images
  ship `epel-release` preinstalled but *disabled*, so `epel-release` was
  already "present" while certbot remained uninstallable. Found on a real
  Rocky 9 cloud VM.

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
