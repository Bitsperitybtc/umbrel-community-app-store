# Horizon — Umbrel package

This folder is the canonical Umbrel package for Horizon (app id `bitsperity-horizon`). Change it here; `.github/workflows/release.yml` copies it to the community app store ([`.github/RELEASES.md`](../../../../.github/RELEASES.md)). `icon.svg` and this README stay in this repo only.

`relay-config.json` and `signer-config.json` are bind-mounted from `${APP_DATA_DIR}`: umbreld puts its common compose fragment first, so a relative `./` path would resolve outside this app.

An update copies only `docker-compose.yml`, `umbrel-app.yml` and `hooks/` into `${APP_DATA_DIR}`, so both files keep the content of the first install. When a default changes, add the old one to `hooks/pre-start`, or installed apps never get the new one.

Port `3847` is the Umbrel app port (kept from the first store listing).

## MCP

The MCP runs in the `web` process and starts with the app; it has no port of its own. So the endpoint is `http://<umbrel>:3847/mcp`, on the LAN or over Tailscale (`http://<tailscale-ip>:3847/mcp`).

- Auth: `Authorization: Bearer <token>` on every call except `GET /mcp/health`. The token is read from `${APP_DATA_DIR}/mcp/mcp-token` on every request (see Token storage). It starts as `deriveMcpToken(APP_SEED, "bitsperity-horizon")` (Kit, same scheme as Moonstone) and stays the same across restarts and updates until you regenerate it.
- Why `PROXY_AUTH_WHITELIST: "*"`: Umbrel's guide treats a whitelist of `*` as the exception, and here it is on purpose. Horizon is a client-side SPA: the page, `/relay` and the health check hold no private data, sign-in is Nostr (NIP-46 signer, NWC wallet) and happens in the browser, so an Umbrel login in front of them protects nothing and would block agents and the relay socket, which cannot answer a login page. The one thing worth protecting is the MCP bearer token, so `PROXY_AUTH_BLACKLIST: "/mcp-token"` puts exactly that path behind the Umbrel login; `/mcp` itself is open to the network but needs the bearer token on every call (see Auth).
- Getting the token: Settings → Agents → Show token (the Umbrel login comes first; opening `http://<umbrel>:3847/mcp-token` in a browser lands there too). The panel shows the token, the server URL and the `Authorization: Bearer` header, each with Copy, and has Regenerate token. The data path `/mcp-token` is the only path behind the Umbrel login (`PROXY_AUTH_WHITELIST: "*"`, `PROXY_AUTH_BLACKLIST: "/mcp-token"`): `GET` with `Accept: application/json` returns the token, a same-origin `POST` with header `X-Bitsperity-MCP: regenerate` replaces it. The server answers it only for the exact target from the app gateway (`HORIZON_PROXY_PEER`, `10.21.0.1`, the socket address, not `X-Forwarded-For`), so a request from another container or a `//mcp-token` spelling gets 404.
- Token storage: `${APP_DATA_DIR}/mcp/mcp-token` (mode 0600). On first start it holds the old seed-derived token, so agents keep working after the update. Regenerate writes a fresh random token there; the old one is refused at once, also inside open MCP sessions. A reinstall wipes app data, and the token falls back to the seed-derived one.
- Signing: `use_identity` returns a Moonstone approval link (`MOONSTONE_PUBLIC_URL`, set in App Settings → Environment to a browser-reachable LAN/Tailscale origin; optional `MOONSTONE_URL` and `MOONSTONE_PAIRING_TOKEN` route pending-pairing notifications inside Docker). The link's `relay=ws://bitsperity-moonstone_relay_1:8080` (`MOONSTONE_RELAYS`) is an internal Umbrel host on purpose: only Horizon's `web` container and Moonstone's signer dial it, both on the Umbrel app network; the browser opens only the `MOONSTONE_PUBLIC_URL` page. A signer outside this Umbrel needs `MOONSTONE_RELAYS` set to a relay it can reach. Only with `NOSTR_LOCAL_KEYS=1` (off by default) Kit also offers local test identities, stored in `${APP_DATA_DIR}/mcp`.
- `NOSTR_LOCAL_KEYS` and `HORIZON_TEST_RESET` are test-only switches, `0` by default and set by neither compose nor the hook: by default the MCP creates no local test identity and serves no `reset_test_data` tool, and signing goes through Moonstone.
- Add a wallet for each identity under Settings → Agents → Wallets for agents. The MCP server can issue invoices and check receipts. People authorize payments in Horizon.
- Host secrets (NIP-46 client key, NWC wallets added in Settings, Cashu swap records) and local test keys live in `${APP_DATA_DIR}/mcp`, which only `web` mounts.

## Upgrade test

Set `PREVIOUS` to the store image including its digest. Build Kit and the candidate locally, then run `npm run verify-upgrade -w bitsperity-horizon -- "$PREVIOUS" local/horizon:check` from the root. The test uses disposable storage. Check gateway login separately through the store.
