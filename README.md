# nexthub-xray

Xray VLESS + WebSocket node for NextHub (Hungarian PaaS, free tier, no card).

## Files

- `Dockerfile` — builds Xray from the official release
- `entrypoint.sh` — generates the Xray config at runtime from env vars

## Deploy on NextHub

1. Connect this GitHub repo in NextHub, create a service from it (Docker).
2. Set env var `UUID` to a fresh UUID (generate one yourself, never commit it).
3. The app must listen on `$PORT` (default 8080) and bind `0.0.0.0`; NextHub terminates TLS at 443.
4. Deploy and wait for Running.

## Node link (fill in after deploy)

```
vless://<UUID>@<domain>:443?encryption=none&security=tls&sni=<domain>&fp=chrome&type=ws&host=<domain>&path=%2Fws#nexthub
```

## Limits to know

- Free tier: Nano 256 MB RAM, 10 GB disk, 10 GB outbound/month, 300 build-min/month.
- Free apps sleep after 30 minutes idle; first visit wakes them in a few seconds.
- Servers are in Hungary (EU exit IP), not the US.
- No UUID or secret is committed in this repo.
