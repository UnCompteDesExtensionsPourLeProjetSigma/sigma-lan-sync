# LAN Sync — Details

This file records what `sigma-lan-sync` does, what changed in the current implementation, and **how much information is processed, compared, and sent**. The numbers below are **rough, order-of-magnitude estimates, not benchmarks**. No speed was measured; **55/55 tests pass** (Node 22 + current Project Σ + `evolutia` sibling). See `README.md` for install/use.

---

## 1. Findings summary (current implementation)

**Problem originally:** transfers over ~2 GB failed outright; every pull shipped the entire SQLite snapshot.

**What changed:**

1. **No full-DB `Buffer`.** DB snapshot download is streamed to disk with `node:http`, not `fetch` + `arrayBuffer`. **Media** downloads are also streamed to disk. No `resp.arrayBuffer()`; no ~2 GB `Buffer` ceiling; `node:http` has no built-in 5-minute header timeout (uses caller `signal`; DB snapshot no timeout; media 120 s). (Snapshot streaming existed; #7a extended streaming to media, #5 added gzip, shared cleanup.)
2. **No snapshot when nothing changed.** A pull builds a manifest both sides, computes a plan, and if `planSize(plan) === 0`, it **skips `/peer/db-snapshot` and `mergeSnapshotIntoDb`**. (`dryRun`/Check returns earlier.)
3. **Smaller snapshot (C2).** `/peer/db-snapshot` sends `selection`; `createDbSnapshot(..., {selection})` calls `pruneSnapshot`, then re-`VACUUM`s. Only rows the plan will read are kept for the big tables. **Older peers sending no `selection` get the old whole-scrubbed-library behavior.**
4. **Manifest fold.** Previously unplanned tables now affect `planSize`: `global_worlds`, `background_bindings`, and char-linked `x_*` extension rows (`ext` digests). No more syncing `globalWorlds`/`backgroundBindings`/`ext` on an empty plan, and no perpetual extension churn. **`x_*` are still not pruned in the snapshot.**
5. **Optional gzip snapshot.** `/peer/db-snapshot` streams `zlib.createGzip()` when `Accept-Encoding` includes `gzip`; `peer.download(..., {compress:true})` inflates with `zlib.createGunzip`. `Content-Length` is omitted when compressed; `Vary`; non-2xx not compressed. **Only DB snapshot; media not compressed.**
6. **Atomic output + cleanup.** `peer.download` writes `dst.tmp-...`, renames on success, removes partial temp on error; `dst` isn't truncated before completion. Snapshot `runPull` wraps `peer.download` in `try/finally` so `tmpSnap` is unlinked even if download fails.
7. **#2 done (with fallback).** With `selection`, `createFilteredDbSnapshot` builds a **filtered snapshot in one pass** (schema-only + selected rows + scrub + rebuilt trigger FTS; **no full `VACUUM INTO` + prune + `VACUUM`**) inside a read transaction; falls back to `createLegacyDbSnapshot` (`VACUUM INTO` + scrub + `pruneSnapshot` + `VACUUM`) for in-memory sources, older schemas, or construction errors. **Still full source scan + digest; no `#1`.**

**Honest limits:** still full scan + digests both sides; still full source temp copy + two vacuums; still not row/field-level diff; not every table is pruned; not no-op sync entirely (media scan + re-downloads); no compression for media; no resume; plain HTTP; signed but not encrypted. See §10.

---

## 2. What the extension does

`sigma-lan-sync` (“LAN Sync”) keeps two Project Σ installs in step over a trusted LAN. It is a **server-half extension**: client UI + routes under `/api/ext/lan-sync`, plus pairing/discovery/sync.

- **Discover/pair** two devices (UDP multicast/broadcast every 10 s; QR; manual; six-digit confirm; X25519 → shared secret; HMAC-SHA256 signed requests). Nothing goes to the internet; nothing to the author.
- **Pair direction:** paired device can **read**; “Upload” asks other side to download.
- **Datasets** (`DATASETS`): `characters`, `chats`, `lorebooks`, `personas`, `presets`, `playlists`, `backgrounds`, `settings`, `connections`. `connections` off unless ticked; secrets off unless ticked.
- **Pull (`runPull`)** source→target: manifest both; `alignSource` aliases; `makePlan`; **C2 selection**; `/peer/db-snapshot` (gzip, streamed); `mergeSnapshotIntoDb` one SQLite tx; media streamed; `filesToDelete`/`filesToRename`; `missingExtensions`.
- **Modes:** `dryRun`/Check; **Incremental** vs **Mirror** (delete); **Exact** vs **Prefer newer**. `planSize`→0 no snapshot. 
- **Mirror extras:** full-manifest `remoteStudioIds`/`remoteAsstIds`; preset/persona id adoption; `moveBlocker`, message id remap, attachment remap, `remapAssistantIds`.
- **What it copies:** cards; tags/fav/update_locked; char_aliases; provider_links; char_worlds; gallery `media` + files; studio_sessions + attachments; versions; chats + messages + chat_worlds + attachments + message_attachments; assistant_sessions; lorebooks + world_entries + world_sources + `global_worlds`; personas + persona_worlds + activePersonaId; presets + preset_blocks + activePresetId; playlists + playlist_chars; backgrounds + `background_bindings`; allowlisted `settings` + app_store; `llm_profiles` + secrets if opt-in; **enabled extension `x_*` tables** declared in `lanSync.tables`; `evolutia` files; unbound studio. 
- **What it scrubs:** `changes`, `x_lan_sync_*`, connections unless opt-in, secrets unless opt-in, non-allowlisted settings/app_store, device-local keys, `activeChatId`, `mobile*`, `ext:lan-sync:*`. `secure_delete`. 
- **What it writes:** into Σ DB + media folders; Mirror deletes; own `lan-sync` data; temp snapshot; one change notification burst. `mergeDuplicateCharacter` for duplicates. 
- **What it reads:** whole local library + own settings; source library for paired reads; disk media. 
- **Doesn’t:** internet; field-level diff; row-level chat diff; #2 filtered construction; compress media; encrypt transport.

---

## 3. High-level pull sequence

For a pull from **source** into **target** (`runPull`):

1. datasets selected; `includeSecrets`; `dryRun`.
2. `note('Scanning <source name>')`; **POST `/peer/manifest`** source → returns source `buildManifestFromDb`. Indeterminate: a full scan has no row/byte total. 
3. `note('Scanning <target name>')`; build **target** manifest locally (`buildManifestFromDb`). Indeterminate. 
4. `note('Comparing')`; `alignSource(theirs, target, aliases)`; `makePlan(...)`; `planCounts`; `planSize`. Indeterminate. 
5. `dryRun` → `note('Check complete')`; return `{counts, errors, aliases, missingExtensions}`. 
6. If `planSize === 0`, **no snapshot + no merge**; `note('Nothing changed — skipping the database copy')`. 
7. If `planSize > 0`: `note('Preparing database snapshot on <source name>')` (the source builds it before the first byte, so this is the only honest state); `planSelection(plan, aligned.source)`; **`peer.download('/peer/db-snapshot')`** `POST`, signed; `compress:true`; `datasets`, `includeConnections`, `includeSecrets`, `selection`; **`onProgress`** switches to `Downloading database snapshot from <source name> — x of y` (`X-Snapshot-Length` = plain size, `written` = inflated bytes; gzip has no `Content-Length`; older peer → indeterminate). `note('Applying database changes')`; `mergeSnapshotIntoDb(...)`; `remoteStudioIds`/`remoteAsstIds`; `tmpSnap` cleanup; `note('Database changes applied')`. The merge is **one synchronous transaction**, so it cannot emit live progress without losing atomicity; the bar jumps from applying to complete. 
8. `note('Checking media files')`; **POST `/peer/files-manifest`**; `buildFileManifest`; remap ids; `need`; if nothing to fetch `note('Media files are up to date')`; **`eachLimited(4)`**; `peer.download('/peer/file/...', {method:'GET', dst, timeout:120_000})`; `mkdir`, atomic rename; clear avatar thumbs; `filesToRename`; `filesToDelete`. Each file is counted **after it settles** (`Downloaded k of n`), not when it starts. 
9. `setImmediate`; `note('Sync complete')` (or `Finished with k error(s)`); return `{counts, errors, aliases, missingExtensions}`. 

**“Sync”** can run `runPull` one direction, the reverse, or both (UI/buttons). Reverse pull after no changes finds `planSize===0`. Auto-sync uploads. 

### Progress reporting

`progress({done,total,note})` drives the peer card. `total=0` renders an **indeterminate** bar, not `0%`. Units change per phase, so the bar resets rather than pretending one scale covers everything:

- **scan/compare:** indeterminate (a full manifest scan has no cheap row/byte total).
- **snapshot:** bytes, from `peer.download`'s `onProgress`; gzip uses the plain `X-Snapshot-Length` and counts inflated bytes, so the percentage is of the file that will be merged.
- **applying:** one synchronous transaction; it can only go from “applying” to “applied”. Live ticks would need chunked transactions and lose atomicity.
- **media:** files, counted after each download settles (`eachLimited(4)`), never when it starts.
- **no-op:** `planSize===0` says “Nothing changed — skipping the database copy”, not a stuck 0%.
- **finish:** `Sync complete`, or `Finished with k error(s)`. 

The **source** still cannot report snapshot-preparation progress: `/peer/db-snapshot` builds the snapshot before the first response byte, so the puller only sees “downloading” once bytes start. `VACUUM` has no progress callback. 

**Manual Upload progress** shows the *receiver's* progress, because an Upload is only a request: `POST /peers/:id/push` asks the other device to pull. (Auto-sync still sends the request without following it.) The receiver's `/peer/pull-request` answers with `{jobId, jobProgress:true}`; the uploader then starts a local `push-<peer>` job (`startPushMonitor`) that polls signed **`GET /peer/pull-job/:id`** about once a second. It forwards the same real `{done,total,note}` prefixed **`Other device:`** (so scan/snapshot/applying/media read correctly from this side), and copies the receiver's fresh `lastSync` onto the uploader's peer record with `direction:'push'`. `total=0` stays indeterminate. The poll has **no per-request deadline** (a long snapshot `VACUUM` must not look like a dead device); three consecutive connection errors, a 404 (restarted/dismissed job) or a remote failure ends it with a clear error. An older receiver omits `jobProgress`, so no monitor starts and behaviour is exactly as before. The monitor is a host job, so it occupies LAN Sync's job lane while it runs: a Download started meanwhile waits until the upload finishes. Cancelling it stops the watching, not the receiver's pull (there is no remote cancel route). 

---

## 4. Function-level map

### `server/manifest.js`
- **`DATASETS`** = `characters,chats,lorebooks,personas,presets,playlists,backgrounds,settings,connections`.
- **`buildManifestFromDb(db, paths, store, {datasets, includeSecrets})`**: read-only full scan; `canon` + `sha256`; `digestCache` for chat message digests; no raw payloads. Produces compact manifest. `PAGE`. 
- **`isAllowedSettingKey`**, **`isAllowedAppStoreKey`**: allowlists; secret regex; device-local block; connections gating. 
- **`buildFileManifest`**, **`walk`**: media list `{kind,relPath,size}`; kinds `avatars`, `gallery`, `personas`, `attachments`, `backgrounds`, `ext`. `eachLimited`. 
- **`chatRows`, `characterWorlds`, `playlistMembers`**: read for digests. 
- **`installedExtensionIds`, `enabledLanSyncExtensions`**: extension `lanSync.tables/files`; `x_`. 
- **`extRowForDigest`**: strip `char_id`/`persona_id`. 
- `globalWorlds`, `backgroundBindings`, `backgrounds`, `appStore`, `connections`, `unboundStudio`, `charAliases`, `providerLinks`, `studioSessions`, `asstSessions`, `versionKeys`. 

### `server/plan.js`
- **`makePlan(source, target, {datasets,mode,overwrite})`**: pure diff. 
- **`planSessions`**: studio/assistant diff; `prefer-newer`; `validProfileIds`. 
- **`alignSource(theirs, target, aliases)`**: alias matching (provider_links, char_aliases, unique name+creator+createDate); remap char ids, playlist members, `backgroundBindings.charId`; `sourceId`. 
- **`chatKey`**, **`nameKey`**. 
- **`planCounts`**, **`planSize`**: `kept` not counted. **Fold:** `lorebooksChanged += globalWorlds.put?1`, `backgroundsChanged += bindings?1`, `charactersChanged += ext`. 
- **`planSelection(plan, source)`**: source-side ids per table; created chars’ chats from source; no rows for deletes. 
- **`plan.globalWorlds.put`**, **`plan.backgrounds.bindings`**, **`plan.characters.update[].ext`**, **`plan.personas.update[].base/ext`**, **`plan.chats.update[].base/asst`**. 

### `server/sync.js`
- **`datasetsOf`**, **`resolveMediaFile`**. 
- **`runPull`**: §3. `note(text, done, total)`; `sourceName`/`targetName` make the scan/snapshot notes read correctly on both the downloader and the uploader following the job; phases `scanning` → `comparing` → `downloading-snapshot` (bytes) → `applying` (one transaction, no live ticks) → `checking-media`/`downloading-media` (files) → `done`; `errors`, `eachLimited`, `setImmediate`. `total=0` means indeterminate, not 0%. 
- **`createDbSnapshot(db, {includeConnections, includeSecrets, selection})`**: with `selection`, **`createFilteredDbSnapshot`** (schema-only + selected `INSERT SELECT` + scrub + `BEGIN` read tx + `foreign_keys=OFF` + rebuild trigger FTS + `secure_delete`, no `VACUUM`); `createLegacyDbSnapshot` fallback `VACUUM INTO` + `ATTACH` + scrub + `pruneSnapshot` + `VACUUM`. `createLegacyDbSnapshot` for no `selection`. **`pruneSnapshot`** still used by legacy. 
- **`pruneSnapshot`**: `cell` selection; `notIn` preserves NULL; ordered; FK off. **Only listed tables pruned.** 
- **`mergeSnapshotIntoDb`**: `ATTACH remote`; `foreign_keys=OFF`; `writableCols`, `upsertSql`; `adoptId`; `tablesWithColumn`; `adoptSetting`; `ensureWorldPlaceholder`; `nextLocalSnapId`; `heldKeysFor`; `pkKey`; `rowTimestamp`; `moveBlocker`; `remapAssistantIds`; `msgIdMap`; `attIdMap`; `seen*`; `plannedSettings`; `missingExtensions`; `ctx.report`. 
- **`mergeDuplicateCharacter`**. 
- **`studioSessionIds`, `assistantSessionIds`.** 

### `server/http.js`
- **`localBase`, `remoteIp`, `listenInfo`, `reachableAddresses`.** 
- **`localClient`**: own API; `fetch`. 
- **`peerClient({address, deviceId, secret})`**: `http://`; `signHeaders`; **`request`**; **`json`**; **`download`**. 
- **`download`**: `GET/POST`; `json`; `Content-Length`; `Accept-Encoding`; `signal` + `timeout`; `node:http`; `pipeline`; `createGunzip`; **`onProgress({received,written,total,compressedTotal,encoded})`** via counting `Transform`s (wire bytes before gunzip, inflated bytes after); non-2xx; `.status`; atomic `tmp`; `rename`; `unlink`; `mkdir`. 
- **`withTimeout`**: `AbortSignal.any` + `AbortSignal.timeout`. 
- `pipeline` uses `node:stream/promises`. `node:zlib`. 

### `server/index.js`
- `signed`. **`GET /status`**: paired `reachable` (`discovered || probePeer`, cached ~10–15s; signed `POST /peer/hello`, 2.5s timeout); **`/peer/manifest`**; **`/peer/db-snapshot`** (`selection`, scrub opts; `Vary`; optional gzip; `Content-Length` raw; **`X-Snapshot-Length` plain size**; stream; cleanup); **`/peer/files-manifest`**; **`/peer/file/:kind`** (`resolveMediaFile`, `fs`, `Readable`); pairing; pull/upload; status. **`startPushMonitor`**: after `POST /peers/:id/push` is accepted with `jobProgress`, a local `push-<peer>` job polls **`GET /peer/pull-job/:id`** (~1 s, no deadline) and forwards the other device's `{done,total,note}` prefixed `Other device:`, then copies its fresh `lastSync`. **`POST /peer/pull-request`** answers `{accepted,jobId,jobProgress:true}`; **`GET /peer/pull-job/:id`** returns that caller's own job only (`key === pull-<caller>`), with `lastSync` only when newer than `startedAt`. `client/index.js init` fires one `/status` to start discovery + auto-sync without the panel. 

### `server/crypto.js`
- `canon`, `sha256`, `hmac`, `safeEqual`, `signHeaders`, X25519 `keyPair`/`deriveSecret`, `shortCode`. 

### `server/discovery.js`, `store.js`, `client/`
- UDP discovery; pairing; persisted paired devices; UI; no external services. 

---

## 5. What is processed (not just transferred)

**On both sides, every sync** (`planSize===0` or not):
- read full **~N-byte SQLite** library (`buildManifestFromDb`); `SELECT`s; `json_extract`; sorts; `GROUP_CONCAT`. 
- read all **chat messages** to compute `baseDigest`/`portableDigest`/`rowsDigest` (unless `digestCache` hit `updated_at|message_count|attSig`). 
- read **worlds + world_entries + world_sources**; `x_*`; `settings`; `app_store`; `char_aliases`; `provider_links`; studio/assistant. 
- compute `sha256` + `canon`. 
- scan disk **media** `buildFileManifest`; `stat`. 
- local `saveDigestCache`. 

**Source if `planSize>0`** (in addition):
- **#2 filtered:** read source; **no full `VACUUM INTO` + re-`VACUUM`**; schema-only + selected rows + scrub + rebuilt trigger FTS; **still full source read**; **not `#1`**. Fallback legacy: full `VACUUM INTO` → **read ~N + write ~N temp** → `DELETE` pruned → `VACUUM`. 
- `fs.createReadStream` + gzip + send. 
- `buildFileManifest`. 

**Target if `planSize>0`**:
- read temp snapshot; `ATTACH`; scan remote for matching (`personas`, `presets`, `char_aliases`, `x_*`, etc.); `SELECT 1` local conflict checks. 
- apply changes in one tx; `INSERT/ON CONFLICT/REPLACE`; `DELETE`; `moveBlocker`; `remapAssistantIds`. 
- `PRAGMA integrity` not explicitly; FTS triggers fire on writes; tries `card_tokens_fts` rebuild (no-op/caught if table absent). **No full `characters_fts`/`world_entries_fts`/`chat_messages_fts` rebuild by sync.** `search_terms_pending` is trigger-populated; `scheduleFtsMerge` not called here. 
- `ctx.report`. 
- stat local media; download stream; atomic rename; `unlink`/`rename`. 

**`mergeSnapshotIntoDb` copies some unchanged always-whole tables again**, even when plan empty for them. 

**I/O:** SQLite page cache reduces actual disk; **#2 filtered avoids `N` temp + re-`VACUUM`, not full source read**; fallback `VACUUM INTO` + `VACUUM` writes temp; target writes changed + always-whole; media reads/writes. No `fsync` counts modeled. 

---

## 6. What is compared

Compared on **source vs target manifests**, not raw DB bytes. **Only enabled dataset kinds.** 

**Nothing raw card/message/world text on the wire in manifest.** `sha256`. `pdv` for portable digest version. `digest` for overall. 

### Per kind
- **Character:** `id/sourceId`, name, `card` digest (content hash + avatar etag), `meta` (tags,fav,update_locked,worlds), `updatedAt`, `charAliases`, `providerLinks`, media count/sig/keys, studio (`studioSessions`,`studioDigest`,`studioUpdatedAt`, profile, `prefer-newer`), `versionKeys`, `ext` (`table`,`digest`,`updatedAt`, only tables both list). 
- **Chat:** id,charId,name, `updatedAt`, `message_count`, `chat_metadata`,`draft`, pinned persona/preset **by name** + `pdv`, `baseDigest`, `portableDigest`, attachment sig, `asstDigest`,`asstSessions`, `digest`. `base` vs `asst`. 
- **World/lorebook:** name, `updatedAt`, digest(`data`+entries+world_sources); **`globalWorlds` name+pos**. 
- **Persona:** id,name,`digest`,`updatedAt`,`baseDigest`,`extDigest`/`extUpdatedAt`, worlds; `name` matching. 
- **Preset:** id,name,`digest`,`updatedAt`. 
- **Playlist:** id,name,`digest`,`updatedAt`,`members`. 
- **Background:** id,name,file,`digest`,`updatedAt`,`contentHash`; **`backgroundBindings` scope/owner+file+presentation+updatedAt**. 
- **Settings/appStore:** key+digest+`updatedAt`; `enabledExtensions`; profile id; allowlists. 
- **Connections:** `llm_profiles`; profile resolution. 
- **unboundStudio**; **aliases**; **`x_*` `ext`**. 

### `planSize` (==`totalChanges`)
`characters create/update/delete + unboundStudio put/delete`, `chats create/update/delete`, `worlds put/delete + globalWorlds`, `personas`, `presets`, `playlists`, `backgrounds + bindings`, `settings put + appStore put`, `connections`, **not `kept`**. **`planSize===0` skips DB snapshot+merge.** Not counted: media-only re-downloads outside plan, always-whole re-application, `setImmediate`, etc. 

### Selection table (`planSelection`)
`characters` (source ids; `sourceId ?? id`), `chats` (source ids + created chars’ chats from source), `worlds` (names), `personas`, `presets`, `playlists`, `backgrounds`, `unboundStudio`, `connections`, `settings`, `appStore`. **Deletes contribute no source rows.** **No per-table selection for always-unpruned tables.** 

---

## 7. What is transferred over network

All under `/api/ext/lan-sync`. **Nothing internet.** 

**Discovery:** `POST`-less UDP ~every 10 s; no library. **Starts when the app loads** (client `init` fires `GET /status`, which calls `parts()`→`discovery.announce`), not only when the panel opens. 

**Pairing:** requests + public keys + addresses; secret not transmitted (derived). 

**Pull request:** `POST /peer/manifest` (`datasets`,`includeSecrets`). 

**Upload follow-up:** `POST /peer/pull-request` answers `{accepted,jobId,jobProgress:true}`; the uploader then polls signed `GET /peer/pull-job/:id` for `{status,progress,error,startedAt,endedAt,lastSync}`. Only the caller's own `pull-<caller>` job is visible; the receiver's finished jobs are kept in memory (last 20). 

**Manifest response:** compact listing; **source→target only**. Target not sent. **No raw payloads.** 

**Snapshot:** `POST /peer/db-snapshot` request (`datasets`,`includeConnections`,`includeSecrets`,`selection`). Response `application/x-sqlite3`, **scrubbed; `selection` → filtered `createFilteredDbSnapshot`; no `VACUUM INTO`+`VACUUM`; fallback `VACUUM INTO` + `pruneSnapshot` + `VACUUM`**. **Optional `Content-Encoding: gzip`**. `Content-Length` only raw. **Streamed; not in memory; no ~2GB.** `planSize===0` none. Older peer no `selection` whole scrubbed. 

**Media list:** `POST /peer/files-manifest`. `GET /peer/file/<kind>?path=`. Only `need`. `kind==='avatars'` + `kind==='personas'` `need=true`. `st.size !== rf.size`. **Streamed; not in memory; atomic.** No media compression. 

**No target→source content.** Upload asks source to pull, then follows that job for progress. 

**Network ≠ processing.** A sync can read/write ~2×N locally + ~N temp while sending ~small. 

**Not `target` manifest to source.** Not row-level diff. 

---

## 8. Snapshot trimming details (`pruneSnapshot`)

**Filtered `createFilteredDbSnapshot`:** schema-only + selected `INSERT SELECT` + scrub; **only listed tables filtered; everything else inserted once**; rebuild trigger FTS; **no `VACUUM`.** **Fallback `createLegacyDbSnapshot`:** `VACUUM INTO` → scrub → `pruneSnapshot` → `VACUUM`; only listed pruned; `VACUUM` removes free pages. **Only listed tables filtered; everything else remains whole.** 

**Scrub always:** `changes`; `x_lan_sync_*`; `llm_profiles` unless `includeConnections`; non-allowlisted `settings`; `app_store`; secrets unless opt-in; `activeChatId`/`mobile*`/`ext:lan-sync:*`; keep `activePersonaId`/`activePresetId`. 

**Pruned when `selection`:**
`worlds`, `world_entries`, `characters`, `char_tags`, `char_worlds`, `provider_links`, `media`, `versions`, `preset_blocks`, `playlists`, `playlist_chars`, `chats`, `chat_messages`, `chat_worlds`, `assistant_sessions`, `studio_sessions`, `attachments`, `message_attachments`, `llm_profiles` if connections. **`notIn` keeps NULL. `cell` accepts only string/number.** 

**Studio order:** `studio_sessions` before `attachments`. **Attachments** keep selected chats/studio; `message_attachments` only existing messages. 

**Not pruned by `selection` (still scrubbed where applicable):** `personas`, `presets`, `tags`, `persona_worlds`, `world_sources`, `char_aliases`, `global_worlds`, `backgrounds`, `background_bindings`, **all `x_*` (except `x_lan_sync_*` data emptied)**. `settings` is not selection-pruned but **allowlisted**; `app_store` is not selection-pruned but **allowlisted**. 

**Not filtered (subtle):** SQLite `sqlite_sequence`, `version_seq`, `search_terms`, `search_terms_pending`, `characters_fts_source`, other app tables not listed. `sqlite_sequence` copied (filtered) / `VACUUM` kept (legacy). **FTS shadow tables aren’t copied in filtered mode; trigger FTS is `INSERT(fts) VALUES('rebuild')`**; `search_terms` isn’t necessarily cleaned. Target doesn’t read remote FTS, but **network carries whatever remains**. **`x_*` always shipped.** `VACUUM` removes **free pages**, not unneeded tables. 

**FKs off** in snapshot prune + merge; pruned FKs can dangle; merge tolerates. 

---

## 9. Media & `peer.download`

**`peer.download`** (used for DB snapshot + media):
- `node:http`, `pipeline`, atomic `tmp`, `mkdir`, `rename`, `unlink`. 
- `method`,`json`,`Content-Length`,`timeout`,`signal`,`compress`. 
- `Content-Encoding` gzip → `createGunzip`. 
- rejects non-2xx + parsed `error`. 
- no `arrayBuffer`. 

**Media:** `/peer/file` `GET`, `resolveMediaFile` (traversal safe; `ext` allowlist; no `seeded-prompts`/dot/lan-sync), `kind`, `relPath` remap aliases; `need` size; `eachLimited(4)`; 120s; `errors`. 

**Not** `#7b`: persona avatars + `kind==='avatars'` re-download; no reliable file-hash check for every kind. 

---

## 10. Findings / limits (honest)

- **Not `wildly faster` guaranteed.** Full scan + digest + local writes remain; `VACUUM INTO` + `VACUUM` only legacy fallback; FTS triggers; always-unpruned tables + `x_*` + FTS shadow; media rechecks; no-op still manifest + media. **Network reduced; total work not fully.** 
- **`#2` filtered snapshot, not `#1`.** `selection` builds filtered one-pass; **still full source scan + digest**; **no full `VACUUM INTO`+`VACUUM` in filtered mode**; fallback legacy; **no source-temp saving when fallback**; `U` unpruned remains. 
- **No `#4`.** Changed chat = `syncChatFull` **wipe+reinsert all messages**; changed world = replace entries; changed card = full card; `global_worlds` rebuilt; `background_bindings` `INSERT OR REPLACE`. 
- **No `#1`.** No persistent last-sync; no reliable “nothing can have changed”; full scan. 
- **No `#3`.** Unpruned tables + `x_*`. 
- **No `#6` actual full rebuild** (`card_tokens_fts` no-op). FTS triggers. But `search_terms` pending; app `scheduleFtsMerge` not called. 
- **No `#7b`.** 
- **`prefer-newer` not perfect for `x_*`;** `ext` `updatedAt`. 
- **`x_*` surrogate-id churn** if pk not natural; current matched tables use char-id pk; `x_*` shipped whole. 
- **`evolutia` needed** for those tests; must be sibling. 
- **Node >=22.15** for app/test; `better-sqlite3` ABI. 
- **Disk temp** `os.tmpdir()` + target; `VACUUM`. 
- **Plain HTTP + HMAC.** signed not encrypted. 
- **Not atomic across DB + media**; DB tx, then files; partial temp safe, not whole-sync rollback. 
- **No backup/undo.** Mirror deletes; **Check** first. 
- **No concurrency fencing** beyond SQLite tx + snapshot. 

---

## 11. Representative IO / time estimates

**Assumptions:** current code; plain SQLite; no app-level concurrent writes; no page-cache guarantee; no benchmark. **Rough order-of-magnitude**, not promises. 

### Terms
- `N` = source DB bytes. `M` = media bytes. `C` = changed-row bytes. `U` = bytes remaining in tables not explicitly pruned (app tables, `x_*`, FTS shadows, `version_seq`, `search_terms`, etc.). `A` = always-whole core bytes. `S` = allowlisted `settings`/`app_store`. `G` = gzip ratio. `k` = number of changed items. `L` = LAN bytes/s. `D` = disk bytes/s. `R` = manifest + selection overhead. `T` = app trigger cost. 

**Full scan** ~read `N`. **Digest** ~`N`. **#2 filtered** ~read `N` source + write `payload`, no `N` temp + re-`VACUUM`. **Fallback `VACUUM INTO`** ~read `N` + write `N`, then `payload`. **Target merge** ~read payload + write `C` + write always-whole + `T`. **No-op** ~read `2N`, no `VACUUM`. **Media** ~stat all + `M_fetch`. 

**Rough total local disk**:
- `planSize===0`: ~`2N` read; no `N` temp; media stats.
- `planSize>0`: ~`2N` read + `payload` read/write + `C/A/U` target write (**#2**); fallback adds `N` temp + `payload`. 
- `first sync`: ~`N` source + `N_payload` + `N` target + FTS (**#2 filtered**); fallback adds `N` temp; no-op none. 

**Rough network**:
- `no-op`: `R` + `files-manifest` + `M_recheck`; no DB payload. 
- `small change`: `R` + `(snapshot_payload)×gzip` + `M_fetch`. 
- `first sync`: `R` + `(snapshot_payload≈N_cleaned+A+U)×gzip` + `M`. 
- `compressed` `L` applies to payload; `M` usually not compressed. 

**Rough time** (local + network + `T`; `R/T` floor):
`t ≈ max(2N/D_read + payload/D + target_write/D, network/L, media/L+media/D, triggers)`. **#2** drops `N/D_write` temp + re-vacuum in filtered mode; fallback adds `N/D_write`. No-op drops `payload`; **#5** `payload/L→payload/(L×G)`; **not** `N→0` locally. 

### Table

| Scenario | Full local processing | What’s sent (approx) | Rough time shape |
|---|---|---|---|
| **No-op, `planSize===0`, `N=2 GB`, no media** | ~read `2N` + digests + manifest; no `VACUUM`; no merge. | `R` + files list; **no DB payload**; no persona re-download if dataset off. | Fast if local; but **not zero**. HDD ~`2N/D`; NVMe lower; no network floor. |
| **No-op but personas re-download / avatars re-check** | `2N` + `buildFileManifest`. | `R` + `M_persona_avatar` + maybe avatars; no DB. | media floor. |
| **`N=2 GB`, one-character card edit, later sync, no media bytes changed** | ~`2N` scan; **#2** filtered payload write; no `VACUUM INTO`+`VACUUM`; `syncMeta=card||meta` reapply char tags/worlds/provider; always-whole + `x_*`; no chat scan avoidance. | `R` + small snapshot `C+A+U` + gzip; **avatar may re-download if card changed**; `files-manifest`. | local `~2N/D + payload/D + T`; network small. **Not necessarily “wildly” faster on fast local; huge vs old full-DB network.** |
| **`N=2 GB`, one-chat-message edit in a huge chat** | `2N`; chat digest reads all messages; **#2** filtered payload write; `syncChatFull` **wipe+reinsert whole selected chat**; `x_*`; etc. | `R` + `chat + messages + attachments + ...` + `A+U` + gzip. | scales with **selected chat size + N local + U**, not one message. |
| **`N=2 GB`, `k` small changes** | `2N` + filtered payload write; `k` applied + `A+U`. | `R` + `kC + A+U + media`. | `k=1` vs `k=many` mostly `C` + `U`. |
| **Chat-heavy `N=2 GB` (huge `chat_messages`, huge `chat_messages_fts`)** | message digest; **#2** `chat_messages` filtered; trigger FTS rebuilt on retained; no explicit sync FTS rebuild. | `A+U`; `x_*`; `search_terms` not guaranteed clean. | `U` can dominate; target still reads `2N`. |
| **Extension-heavy `N`, huge `x_*` / app_store** | `x_*` read + digest; `x_*` not pruned; `app_store` allowlisted. | `x_*` + `app_store` + `A`; gzip; `ext` can plan. | **C2 limited.** |
| **First sync `N=2 GB`, empty target, no media** | `2N` + `N_payload` + `N` target + FTS triggers. | `R` + `~N_cleaned+A+U` + gzip. | LAN `~payload/L`; local `~2N/D + payload/D + N_target/D + T`; **no ~2GB Buffer**. |
| **First sync `N=2 GB` + `M=10 GB` media** | `N + M` source read; **#2** DB payload; target DB + `M`. | `payload + M`. | **media dominates**; streamed; `eachLimited(4)`; no memory spike. |
| **Small DB `N=5 MB`, huge `M=2 GB` media** | DB trivial; `buildFileManifest`. | DB small + `M_fetch`. | media/L + disk; no DB issue. |
| **Large always-whole small-table `A`, small `N_core`** | scan `A`. | `A` always + `C`. | `A`. |

### Concrete order-of-magnitude examples

Assume no cache, no app writes, no evolutia extras, no `x_*`, raw `Content-Length`. 

- **NVMe ~1 GB/s, LAN 1 GbE ~100 MB/s, `N=2 GB`, `C=10 KB`, `payload=50 KB`:** no-op ~**2 s local + ε**; one-char **VACUUM ~3 s + scan + network <0.1 s**; old full-DB network would add ~20 s @100 MB/s; no full-DB `Buffer`. First sync ~**3 s local + ~20 s network + media + `T`**. Rough. 
- **SSD ~500 MB/s, LAN 100 Mbps ~12.5 MB/s, `N=2 GB`, small payload:** no-op ~**4 s**; one-char ~**6 s + <0.1 s**; old full DB ~**+160 s**; first sync ~**12 s + ~160 s + media**. 
- **HDD ~100 MB/s, LAN 100 Mbps, `N=2 GB`:** no-op ~**40 s**; one-char ~**60 s** +; first sync ~**60 s + ~160 s + media**; `VACUUM` write adds. 
- **2 GB in one giant chat, one edit:** still `2N` scan + `VACUUM N` + whole chat resend + `U`; not one message. 
- **2 GB mostly extension `x_*`/FTS/app_store:** `U` large; `x_*` shipped; `app_store` allowlisted; FTS shadows sent if remaining; #3 would be needed. 

---

## 12. Implementation status & tests

**Current:** #7a + #5 + shared cleanup + **#2 filtered snapshot + legacy fallback** + **honest progress** + **uploader follows the receiver's pull job** done. No #1/#3/#4/#6. `node --check`. **55/55** on Node **v22.23.5**, `SIGMA_DIR=...\ProjectSigma`, `evolutia` sibling. 

```bash
node --check server/*.js
node --test test/plan.test.mjs test/http.test.mjs test/merge-opt-in.test.mjs
node --test test/two-devices.test.mjs
```

Project Σ Node >=22.15; `better-sqlite3`. 

**README.md** summarizes; this file is detail. 
