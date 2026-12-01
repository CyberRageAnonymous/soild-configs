# Soild Configs

Curated config list used by the **Soild Configs** option in SoildTunnel's
Config mode.

## Editing the list

Open [`configs.txt`](./configs.txt), press the pencil icon, and paste one
share link per line. Save — that is all. Every SoildTunnel user who picked
**Soild Configs** gets the new list on their next refresh (within 30 minutes).

Rules the parser enforces:

- `vless` and `trojan` need TLS or REALITY — the core refuses them otherwise.
- `vmess` and `ss` are accepted as-is; SIP002 `plugin=` links are dropped.
- Lines starting with `#` and empty lines are skipped.

Do not commit anything else to this file — no base64 blobs, no HTML.
