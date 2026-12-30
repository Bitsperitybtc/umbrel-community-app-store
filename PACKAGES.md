# Package reference

[Back to the store](README.md)

Each directory name matches the app ID in its `umbrel-app.yml`. The catalog uses the `bitsperity-` prefix from [umbrel-app-store.yml](umbrel-app-store.yml). Follow the package link to see the Compose file, manifest, icon, hooks and gallery.

| App | Package | Port | Other app requirements |
| --- | --- | --- | --- |
| Moonstone | [bitsperity-moonstone](bitsperity-moonstone/) | 8740 | None |
| Beacon | [bitsperity-beacon](bitsperity-beacon/) | 8749 | None |
| Ascent | [bitsperity-ascent](bitsperity-ascent/) | 8752 | None |
| Cairn | [bitsperity-cairn](bitsperity-cairn/) | 8753 | Beacon |
| Horizon | [bitsperity-horizon](bitsperity-horizon/) | 3847 | Beacon |
| Wave | [bitsperity-wave](bitsperity-wave/) | 8754 | None |
| Forester | [bitsperity-studio](bitsperity-studio/) | 8750 | None |
| Lunation | [bitsperity-lunation](bitsperity-lunation/) | 8748 | None |
| Notus | [bitsperity-notus](bitsperity-notus/) | 8796 | Moonstone |
| Spero | [bitsperity-spero](bitsperity-spero/) | 8787 | Notus, Moonstone |
| Weaver | [bitsperity-weaver](bitsperity-weaver/) | 8786 | Lunation, Moonstone |

Moonstone serves its own signing mailbox at `/mailbox` on port 8740 and publishes a relay on port 8741. Its default identity relay is Beacon. For a standalone installation, configure identity relays under **Relays**. The former `bitsperity-nostr-signer` app has a separate data directory. Keep that installation until you have verified access to your identities.

Beacon serves its web UI and Nostr relay on the same port. Umbrel apps can reach the relay at `ws://bitsperity-beacon_relay_1:7777`. Horizon uses Beacon for its local relay. Cairn uses it for orders and miner reports.

## Releases and upgrades

The public store contains packaging files. Each app’s Compose file gives the exact image tag and SHA-256 digest. The public images have builds for Linux on amd64 and arm64. You can check an image with Docker using the full reference from its Compose file.

```sh
image=$(awk '/^    image: ghcr.io\/bitsperitybtc\/beacon:/ {print $2; exit}' bitsperity-beacon/docker-compose.yml)
docker buildx imagetools inspect "$image"
```

- Keep the installed app ID and data mounts stable. Forester retains the original Studio ID.
- For a release, update the source package, verify the image and publish the pinned package. Keep copies of a shared image identical across services.
- For a catalog refresh, keep the installed version, Compose file and data hooks unchanged. Check every linked icon and gallery image against the public store branch. Keep the source package in sync so the next release carries the same metadata.
- Back up data before upgrading and test the **Update** path on an existing installation. Verify sign-in, a core operation and existing data. The [Umbrel update script](https://github.com/getumbrel/umbrel/blob/821cca5/packages/umbreld/source/modules/apps/legacy-compat/app-script) has a specific list of files it copies. Changes to other configuration files may need a migration in a hook.
- On authorized installations, a `+registry.1` suffix records an image registry migration with the same digest. Keep the existing data and use **Update**. The private images require separate access.
- Before a major upgrade, read each app’s release notes. For the Notus 4 and Spero 3 migration, back up both apps, allow room for the database migrations and update Notus first.
