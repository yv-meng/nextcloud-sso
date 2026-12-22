# Nextcloud SSO Gateway

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Nextcloud.

## Integration points

- **TOS authentication**: requests must carry the platform `Cookie` + `X-Csrf-Token` headers
  (missing headers return HTTP 401); all access is written to the JSONL audit log.
- **Upstream health probe**: `GET /api/status` probes the configured upstream Nextcloud
  `/status.php` endpoint (default `http://127.0.0.1:8080`).
- **Nextcloud webhook bridge**: `POST /v2/proxy/nextcloud-sso/api/webhook` (configure in Nextcloud
  Webhooks app). Normalized events for Notify Hub:
  - files: `file-created`, `file-updated`, `file-renamed`, `file-copied`, `file-moved`, `file-deleted` (high)
  - sharing: `share-created` (medium), `share-updated` (medium), `share-deleted` (high)
  - users / auth: `user-created` (medium), `user-deleted` (high), `login-failed` (high),
    `login-success` (low), `password-changed` (high)
- **Audit**: `GET /api/audit` (JSONL, 2 MB rotation) records access and normalized events.
- **Optional channel forwarding**: configure Notify Hub or other channels in the gateway config;
  events are forwarded through the `notify` adapter conventions.

## Architecture

```
Nextcloud  --(/status.php probe)-->  gateway (/api/status)
Nextcloud Webhooks --POST--> /v2/proxy/nextcloud-sso/api/webhook
                                  |  adapters/nextcloud.py: parse_event()
                                  v
                          audit log + event stream (+ channel forwarding)
TOS desktop iframe  <--Cookie/X-Csrf-Token auth--  gateway (.sock)
```

## Build / test

```bash
# regenerate the deb app directory
python3 gateway-kit/generate.py --app=nextcloud-sso --name="Nextcloud SSO Gateway" \
  --adapter=nextcloud --upstream=http://127.0.0.1:8080 \
  --repo=https://github.com/yv-meng/nextcloud-sso --version=1.0.0
# real deb smoke test (clean env): build -> dpkg -i -> systemd -> socket -> webhook -> purge
python3 test_deb_local.py nextcloud-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/nextcloud-sso.sock` | TOS platform proxy |
| `/usr/local/nextcloud-sso/data`, `logs` | config + audit logs |
| system user/group `nextcloud-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
