# Moonstone — Umbrel package

This folder is the installable Umbrel app. It ships through the bitsperity Community App Store, [`Bitsperitybtc/umbrel-community-app-store`](https://github.com/Bitsperitybtc/umbrel-community-app-store) (no PR on `getumbrel/umbrel-apps`). The code lives in the monorepo [`Bitsperitybtc/bitsperity`](https://github.com/Bitsperitybtc/bitsperity) under `apps/moonstone`.

## Add the store on an Umbrel

1. Umbrel → App Store → Community App Stores → add
   `https://github.com/Bitsperitybtc/umbrel-community-app-store`
2. Install **Moonstone** (app id `bitsperity-moonstone`, directory `bitsperity-moonstone/`).

The compose file pulls `ghcr.io/bitsperitybtc/moonstone:<version>`. Here it is pinned by tag only; the copy in the store adds the digest.

This folder (`apps/moonstone/umbrel/bitsperity-moonstone/`) is the canonical package. `Bitsperitybtc/umbrel-community-app-store` holds a copy of `umbrel-app.yml`, `docker-compose.yml`, `icon.png` and `gallery/`; change it here first, then copy it there.

## Requirements

umbrelOS 2.0.0 or newer. The manifest uses `environment:` (app settings), which umbrelOS 1.x does not have, and compose relies on the 2.0 app gateway at `10.21.0.1`.

## Paths that skip the Umbrel login

Clients on other devices and agents cannot present the Umbrel session cookie, so the paths in `PROXY_AUTH_WHITELIST` in `docker-compose.yml` skip the Umbrel login. Each has its own guard (a bearer token, or NIP-46 on the mailbox); `/api` and the UI pages are never whitelisted. The GHCR package must stay public: Umbrel cannot pull a private image.

## Same-node clients (optional)

Same-node “Open in signer” is a client convenience, not required to use Moonstone. A client may ship its own `signer-config.json` (`signerUiPort` 8740; the mailbox is `ws://` or `wss://` `/mailbox` on that port, matching the page). Moonstone never reads that file.

## History

Before 0.2.0 this app was `nostr-signer` (directory `nostr-signer/`, image `ghcr.io/bitsperitybtc/nostr-signer`). Umbrel treats `bitsperity-moonstone` as a new app: existing `nostr-signer` installs do not upgrade in place, and their data dir stays under the old id.
