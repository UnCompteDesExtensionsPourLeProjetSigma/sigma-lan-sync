# NOTICE

This is a fork of DJLegends1011's Sigma Lan Sync extension. Its aim is faster and more efficient syncing. While I am familiar with programming, I DO NOT have any experience with this language, environment, or type of code. This is entirely vibecoded and frankly I do not understand the code contained here. I recommend you avoid installing it if you care about reliability and predictable behavior, because I can only assure you that it has worked so far, not that it is certain to work.


# LAN Sync for Project Σ

**Keeps two Project Σ installs (a phone and a desktop, say) in step over your home network.** Pair them once, then copy characters, chats, lorebooks and the rest from one to the other, by hand or on a schedule. Modelled on TauriTavern's LAN Sync.

> Made by a community member, not the Σ team. Read "What it reads, writes and sends" below before you install.

## Install

1. On **both** devices, open **Settings > Extensions**, paste `https://github.com/DJLegends1011/sigma-lan-sync` and press **Install** (or copy this folder into `extensions/installed/lan-sync/`).
2. Restart Σ (LAN Sync has a server half), then switch it on.
3. Each device has to listen on the network: `host: 0.0.0.0` in `data/server.yaml`, which is the default.

## Pair two devices

Open **LAN Sync** from the app menu on both devices. There are three ways to find the other one:

- **Nearby:** devices on the same Wi-Fi find each other on their own. Press **Refresh** if the other one isn't listed yet, then **Pair** next to it.
- **Connect manually:** type the other device's address, such as `192.168.1.20:7788`.
- **QR code:** press **Show QR Code** on one device. On the other, use **Live Camera**, **Take a Photo of Code** or **Scan Image**, or paste the pairing link. A phone's own camera app works too: the code opens `localhost:7788`, which is the phone's own Σ.

Both screens then show the same six digits. If they match, press **Allow** on the device that was asked.

## Sync

Each paired device has three buttons:

- **Download** copies the other device's library into this one.
- **Upload** asks the other device to download from this one. Its card then follows that download, so you see the same phases and counts here.
- **Check** shows what a download would change, without changing anything.

Under **Sync Preferences & Auto Sync** you choose what goes across:

- **Characters** (card, picture, tags, favourite, linked lorebooks, provider links, gallery)
- **Chats** (messages, attachments, characterless chats, Author's Note and other chat settings, the unsent draft)
- **Lorebooks** (and which ones are global)
- **Personas** (name, description, pronouns, picture, lorebooks, the active persona)
- **Prompt presets**, **Playlists** and **Backgrounds**
- **Settings & Saved Prompts** (Assistant and Studio prompts, NSFW toggles, extension settings)
- **Connections** (AI connections and their API keys), off unless you turn it on
- **Provider secrets** (site logins, tokens and emails), off unless you turn it on

And how:

- **Incremental** brings in what is new or changed. **Mirror** also deletes what the other device no longer has. It also gives presets and personas you made on both devices the other device's ids, so the two libraries match id for id. Chat messages keep their ids in both modes, so Chat Assistant proposals still find their message after a sync.
- **Initiator wins (Exact)** lets the device you copy from win. **Newer copy wins (Prefer newer)** keeps this device's edit when it is the newer one.
- **Auto sync** uploads to a device you pick on a timer (every 30 minutes by default) while Σ is running.

If a sync leaves you with the same character twice, open that character's menu and pick **Merge Duplicate Into...**. It moves the duplicate's chats, gallery, tags and lorebook links onto the original, then deletes the duplicate.

## What it reads, writes and sends

**It has a server half** (code that runs on the computer hosting Σ). That half finds other devices, does the pairing, and copies the data.

**Sends, and where:** everything stays on your own network.
- **A "here I am" message** every 10 seconds on your local network (UDP port 47788, to `239.255.77.88` and your network's broadcast address) so other installs can find this one. It starts when the app loads, not when the LAN Sync window is opened. It holds the device's name, platform, Σ port, addresses and public key, and nothing from your library.
- **Your library, to a paired device that asks for it.** Only paired devices get an answer, and only for the kinds of data you ticked.
- **Pairing requests,** to a device you chose to pair with.
- Nothing goes to the internet, and nothing is sent to the extension's author.

**Writes:**
- Whatever a sync brings in, straight into Σ's database and media folders. **Mirror** also deletes things on this device. A sync can't be undone, so try **Check** first.
- A few files in its own data folder: this device's id, the paired devices and their keys, and the Auto Sync settings. **Unpair** removes a device.
- A temporary copy of the database while a sync runs, deleted when it finishes. It is trimmed of device-only data and of rows the sync won't read (a filtered build; the fallback path re-compacts), and (for outgoing transfers) gzip-compressed on the wire; a partial download is never left behind.

**Reads:** your library, to send it to a paired device, and its own settings.

Turning it off stops discovery and syncing. It does not undo syncs that already happened.

## How it works

- **Pairing:** the QR code (or the nearby message) carries the device's addresses and its X25519 public key. The two devices work out a shared secret from each other's keys, so the secret itself never crosses the network. The six digits come from both keys: a device sitting in between would show different digits.
- **Every request after that is signed** with the secret (HMAC-SHA256 over method, path, time and body). A paired device can only read. "Upload" asks the other side to download.
- **Copying:** the sending device takes a snapshot of its database, leaving out device-only state (the change log, LAN Sync's own data, and connections or secrets unless you ticked them). When a selection names the rows, it builds a filtered snapshot in one pass (schema only + selected rows + rebuilt trigger FTS; **no full `VACUUM INTO` + re-`VACUUM`**; falls back to atomic `VACUUM INTO` + `VACUUM` for older schemas/in-memory sources), streams it (optionally gzip-compressed; straight to disk, not held in memory, no ~2 GB limit), and the receiving device merges the ticked tables in one SQLite transaction, then fetches any new or changed pictures and attachments by streaming them to disk atomically. If nothing changed, no snapshot is sent or merged.
- **Progress:** the peer card names the current phase. Scanning and comparing show an indeterminate bar (there is no cheap row/byte total), the snapshot shows real bytes (gzip uses the sender's plain size), media counts each file after it finishes, and a no-op says "Nothing changed" instead of sitting at 0%. Applying the database is one transaction, so it completes in one step rather than ticking. The **Upload** button is the other device doing a pull, so your device follows its job and shows the same phases prefixed **Other device:**, including the real byte and file counts. A device running an older version still syncs, but cannot be followed that way, and the card simply shows no upload progress.
- **Reachable:** a paired device is marked **Reachable** when it has been seen by LAN discovery or it answers a signed `hello` at its last known address. It no longer needs the LAN Sync window to be open on both devices.

## Limits

- Needs a Σ server without accounts (single user).
- Traffic between the two devices is plain HTTP, like Σ itself on your network. Requests are signed, but not encrypted: sync on networks you trust, or over a VPN such as Tailscale.

## Licence

GPL-3.0, see [LICENSE](LICENSE). Bundled: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT) and [jsQR](https://github.com/cozmo/jsQR) (Apache-2.0, see `client/vendor/jsQR.LICENSE`).

## Tests

```bash
node --test test/plan.test.mjs test/http.test.mjs test/merge-opt-in.test.mjs
node --test test/two-devices.test.mjs   # boots two real Σ servers; Node >= 22.15, set SIGMA_DIR to your Σ checkout (with an `evolutia` sibling for the full suite)
```

**Details:** see [DETAILS.md](DETAILS.md) for a high-level and function-level description, what a pull processes/compares/sends, measured-vs-estimated notes, and IO/time estimates for different library sizes.
