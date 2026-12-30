![Bitsperity for umbrelOS · Community App Store](store.png)

Six apps you can run on your own Umbrel. Plan a neighborhood project in **[Wave](#wave)**, explore interactive works in **[Ascent](#ascent)** or start with **[Moonstone](#moonstone)** to use one Nostr identity across apps.

## Add the store

1. On your Umbrel, open **App Store** and choose **Community App Stores** from the menu.
2. Paste the address below and add the store.
3. Open **Bitsperity** and choose an app. If you see **Private** on a listing, it needs separate registry access.

```text
https://github.com/Bitsperitybtc/umbrel-community-app-store
```

Use umbrelOS 2.0 or later. All six public images support **amd64** and **arm64**. Install only the apps you want and their listed dependencies.

## What to install

| App | What you can do | Install first |
| --- | --- | --- |
| [Moonstone](#moonstone) | Manage identities, approve sign-ins and send private messages | None |
| [Beacon](#beacon) | Run a Nostr relay and follow conversations across relays | None |
| [Ascent](#ascent) | Explore games, simulations and interactive stories | None |
| [Cairn](#cairn) | Contribute computing power to Nostr posts and profiles | [Beacon](#beacon) |
| [Horizon](#horizon) | Find jobs, fund ideas and reward contributions | [Beacon](#beacon) |
| [Wave](#wave) | Discuss local issues and compare proposals on a map | None |

**Signing in.** We recommend Moonstone for approving actions with your Nostr identity. If you already use a NIP-07 browser extension, you can use it in Beacon, Ascent, Cairn, Horizon and Wave instead. You do not need a signer to explore Wave’s offline example.

## Explore the apps

The galleries use example data. Select an image to open it at full size.

### Moonstone

Create or import an identity, then approve requests from your other apps. Pairing works on its own. For contacts and profiles, install Beacon or add your own relays under **Relays** and turn off the node defaults. Choose an inbox relay for private messages.

[![Moonstone keyring with four example identities](bitsperity-moonstone/gallery/1.png)](bitsperity-moonstone/gallery/1.png)

[Contacts](bitsperity-moonstone/gallery/2.png) · [Messages](bitsperity-moonstone/gallery/3.png) · [Source code](https://github.com/bitsperity-oss/moonstone)

### Beacon

Look up a profile, trace replies and save a conversation as a canvas. To connect a Nostr client on your network, use `ws://umbrel.local:8749` with your own Umbrel hostname.

**Anyone who can reach Beacon can read and publish by default.** To limit publishing, set `RELAY_WRITE_PUBKEYS` in App Settings. Reading stays open.

[![Beacon canvas showing the posts behind a radio story](bitsperity-beacon/gallery/1.png)](bitsperity-beacon/gallery/1.png)

[Relay activity](bitsperity-beacon/gallery/2.png) · [Event selection](bitsperity-beacon/gallery/3.png)

### Ascent

Browse interactive works, collect favorites in playlists and talk to their makers. Choose which relays to read. To publish your own work, start with a public GitHub repository. To contribute proof of work, add Beacon and Cairn.

[![Ascent universe with interactive works arranged across a night sky](bitsperity-ascent/gallery/1.png)](bitsperity-ascent/gallery/1.png)

[Playlist](bitsperity-ascent/gallery/2.png) · [Topic discussion](bitsperity-ascent/gallery/3.png)

### Cairn

Install Beacon first. Set `CAIRN_OWNER` to your public Nostr key (`npub`) in App Settings. Paste a Nostr link and choose a level. Each stone represents a completed level of proof of work. Mining needs a compatible GPU on your Umbrel or a separate computer running the Cairn miner. If Beacon limits publishing, allow the miner’s public key from the Cairn log.

[![Cairn showing four completed levels and the next target](bitsperity-cairn/gallery/1.png)](bitsperity-cairn/gallery/1.png)

[Orders and miners](bitsperity-cairn/gallery/2.png) · [Change a target](bitsperity-cairn/gallery/3.png)

### Horizon

Install Beacon first. Read the feed, open a job or review a delivery. Horizon also supports remote signers through Nostr Connect and `bunker://` links. Connect a Nostr Wallet Connect wallet only if you want to pay over Lightning. Check the recipients before sending. Funding goes to them even if a goal is missed.

[![Horizon feed with jobs and contributions](bitsperity-horizon/gallery/2.png)](bitsperity-horizon/gallery/2.png)

[Ideas](bitsperity-horizon/gallery/1.png) · [Jobs](bitsperity-horizon/gallery/3.png) · [Communities](bitsperity-horizon/gallery/4.png)

### Wave

Both benches in the library garden are in full sun at noon. A reader suggests buying two more. Could the parks team move the existing benches under the maples instead? Follow the proposal from the first objection to the results of a month in the shade.

Choose a place on the globe and connect to Nostr relays to see public issues. Compare proposals, volunteer for a task and report the outcome. For proof of work, add Beacon and Cairn. Wave is an early preview. Public posts carry your key, and each key can cast a vote.

[![Library readers and the city parks team discuss shade for two benches](bitsperity-wave/gallery/2.png)](bitsperity-wave/gallery/2.png)

[Explore the globe](bitsperity-wave/gallery/1.png) · [The one-month trial and its outcome](bitsperity-wave/gallery/3.png)

## Private apps

The following five entries are visible in the catalog for authorized installations. **Adding this store does not grant access to their images.** None of the six public apps needs a private app.

### Forester

[Monitor agents](bitsperity-studio/gallery/1.png), compare failed jobs and inspect handoffs. Opens with a sample bookshop. No additional app is required. Existing installations keep the `bitsperity-studio` ID.

### Lunation

[Plan a project](bitsperity-lunation/gallery/1.png) and review questions from agents. No additional app is required. Owners can use Moonstone or a NIP-07 browser signer.

### Notus

[Review a simulated portfolio](bitsperity-notus/gallery/2.png). Requires Moonstone for the supplied sign-in setup, an amd64 host, a prepared database and a dedicated Alpaca paper account. The paper order writer is enabled.

### Spero

[Follow a weekly research decision](bitsperity-spero/gallery/1.png). Install Notus and Moonstone first. Agents sign their work through Moonstone. The dashboard is in German.

### Weaver

[Follow a change from planning to release](bitsperity-weaver/gallery/1.png). Install Lunation and Moonstone first. Agents need paired identities and access to the project. The console is in German.

## Updates and support

Refresh the store to see the latest listings. When a new app version is available, choose **Update** on the existing installation. Back up your data and read the release notes before a major upgrade.

For help, [open a store issue](https://github.com/Bitsperitybtc/umbrel-community-app-store/issues). Include the app name, version and umbrelOS version. Keep keys, pairing links, credentials and personal information out of public reports.

[Package details](PACKAGES.md) · [Packaging license](LICENSE) · [Artwork and credits](NOTICE)
