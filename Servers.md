## Servers routes

This document describes the routes exported by `routes/server/index.js` (server management API).

Common auth
- Most routes require headers:
  - `username` — account filename/identifier (e.g. `email:you@example.com`)
  - `token` — account auth token
- Many endpoints call `utils.hasAccess(token, account, id)` to verify access to the requested server.

Mounted sub-routers
- `/:id/files` — file operations for a server (see `routes/server/files.js`).
- `/:id/proxy` — proxy endpoints for server connections (see `routes/server/proxy.js`).
- `/:id/terminal` — websocket/terminal endpoints for a server (see `routes/server/terminal.js`).
- `/:id/settings` — server settings endpoints (see `routes/server/settings.js`).
- `/:id/scheduler` — per-server scheduler endpoints (see `routes/server/scheduler.js`).

Top-level endpoints

1) Reserve next available server id

- URL: `GET /reserve`
- Auth: headers `username`, `token` (or `mode === 'solo'` bypass)
- Query: none
- Description: returns an available server id in this node (between configured `idOffset` and `idOffset + maxServers`). Response has `{ atCapacity: boolean, id: number }` — `id` is `-1` when no id available.

2) Claim a server slot

- URL: `GET /claim/:id`
- Auth: headers `username`, `token` (or `mode === 'solo'` bypass)
- Params:
  - `:id` — server id to claim
- Description: Claim an unclaimed server id for the authenticated account. In `provider` mode the route checks Stripe subscriptions; in other modes it simply assigns the id to the account and creates the `servers/:id` folder.

3) Get server runtime info

- URL: `GET /:id`
- Auth: headers `username`, `token`
- Params:
  - `:id` — server id
- Description: Returns `f.checkServer(id)` (server state information). Requires account access.

4) Control server state

- URL: `POST /:id/state/:state`
- Auth: headers `username`, `token`
- Params:
  - `:id` — server id
  - `:state` — one of `start`, `stop`, `restart`, `kill`
- Description: Starts, stops, restarts or kills the requested server. `restart` triggers an async stop then run.

5) Delete an installed mod/plugin/datapack file

- URL: `DELETE /:id/:modtype(plugin|datapack|mod)`
- Auth: headers `username`, `token`
- Query:
  - `pluginId` — id of the plugin/mod
  - `pluginPlatform` — platform prefix (gh, lr, cf, etc.)
  - `pluginName` — name used in filename
- Description: Removes the file from `servers/:id/<modtype>s/` (maps `datapack` -> `world/datapack` and uses `.zip` for datapacks).

6) List mods / datapacks / plugins for a server

- URL: `GET /:id/:modtype(plugins|datapacks|mods)`
- Auth: headers `username`, `token`
- Params: `:id`, `:modtype`
- Description: Returns an array of installed items and (if present) any modpack index (modrinth/curseforge) for the server directory.

7) Update server version

- URL: `POST /:id/version`
- Auth: headers `username`, `token`
- Query: `version` — version string
- Description: Updates `server.version`, stops the server async and restarts with the new version.

8) Update server software & version

- URL: `POST /:id/software`
- Auth: headers `username`, `token`
- Query: `software`, `version` (both required)
- Description: Changes server `software` and `version`, restarts server with new settings.

9) Add a plugin/mod/datapack to server by URL

- URL: `POST /:id/add/:modtype(plugin|datapack|mod)`
- Auth: headers `username`, `token`
- Query:
  - `pluginUrl` — direct download URL
  - `id` — platform id
  - `name` — display/name for file
- Description: Downloads the file into `servers/:id/<modtype>s/` when the URL matches known sources (Modrinth, GitHub, Forge CDN). Normalizes name characters.

10) Install a modpack

- URL: `POST /:id/modpack`
- Auth: headers `username`, `token`
- Query: `modpackURL`, `modpackID`, `versionID`
- Description: Stops the server and downloads the requested modpack (via `f.downloadModpack`). Returns 202 and runs async.

11) Enable/disable (toggle) a plugin/datapack/mod

- URL: `POST /:id/toggleDisable/:modtype(plugin|datapack|mod)`
- Auth: headers `username`, `token`
- Query: `filename` — filename (without .disabled)
- Description: Moves `<filename>` -> `<filename>.disabled` to disable, or reverses to enable.

12) Create a new server (initialize files)

- URL: `POST /new/:id`
- Auth: headers `username`, `token` (or `mode === 'solo'` uses `noemail`)
- Params: `:id` — server id to create
- Body / Query: many internal fields used when creating server metadata. The route validates ownership and writes `servers/:id/server.json`.

13) Delete a server

- URL: `DELETE /:id`
- Auth: headers `username`, `token`
- Body: `password` — account password required for destructive action (unless solo or non-email account)
- Description: Deletes the server folder and removes references after validating password.

14) Download server world (zip)

- URL: `GET /:id/world`
- Auth: headers `username`, `token`
- Description: Zips the server `world` directory (handles Paper nether/end conversions) and responds with `Content-Type: application/zip` and a download of `world.zip`.

15) Upload world (zip)

- URL: `POST /:id/world`
- Auth: headers `username`, `token`
- Body: multipart form file (`file`) — uploaded to `assets/uploads/` (multer)
- Description: Uploads a world file, stops/kills the server, performs installation and optional virus scan; this endpoint disables request timeout (long-running).

16) Storage info for a server

- URL: `GET /:id/storageInfo`
- Auth: headers `username`, `token`
- Description: Returns sizes for server folder, plugins, mods, worlds and an allowed storage limit derived from product plan. Response: `{ used, limit, plugins, mods, worlds }`.

17) Live stats

- URL: `GET /:id/liveStats`
- Auth: headers `username`, `token`
- Description: Returns real-time stats from `scripts/stats.js` or `{}`.

18) Get temporary FTP token

- URL: `GET /:id/getFtpToken`
- Auth: headers `username`, `token`
- Description: Returns `{ token }` — an FTP temporary token generated from account id and server id via `ftp.getTempToken(accountId.slice(0,6) + '.' + id)`.

19) Claim a subdomain for a server

- URL: `POST /:id/claimSubdomain`
- Auth: headers `username`, `token`
- Query: `subdomain`, `baseUrl`
- Description: Creates a Cloudflare SRV record for the server using configured Cloudflare zone/key/email. Adds `server.subdomain` on success.

20) Delete a claimed subdomain

- URL: `POST /:id/deleteSubdomain`
- Auth: headers `username`, `token`
- Query: `subdomain` — must match `server.subdomain`
- Description: Deletes Cloudflare record for `_minecraft._tcp.<subdomain>`.

21) Allow another account to access server

- URL: `POST /:id/allowAccount`
- Auth: headers `username`, `token`
- Query: `accountId` — account identifier to add
- Description: Adds `accountId` to `server.allowedAccounts` (max 5) and, if found, notifies the account owner.

22) List backups for a server

- URL: `GET /:id/backups`
- Auth: headers `username`, `token`
- Description: Returns backup slots (delegates to `backups.getBackupSlots`).

23) Start a single-server backup

- URL: `POST /:id/backup`
- Auth: headers `username`, `token`
- Description: Starts an async backup for the server (`backups.backupSingleServer`) and returns 202.

24) Get backup progress

- URL: `GET /:id/backup/progress`
- Auth: headers `username`, `token`
- Description: Returns status or progress object for ongoing backup.

25) Download a specific backup

- URL: `GET /:id/backup/:timestamp`
- Auth: query `key` — file access key from `security.getFileAccessKey(id)` is required
- Description: If the key matches, streams `backups/:id/:timestamp.zip` as an attachment.

26) Get online players list and cached players

- URL: `GET /:id/players`
- Auth: headers `username`, `token`
- Description: Returns `{ playersOnline, allPlayers }` where `playersOnline` is the current player list and `allPlayers` is read from `servers/:id/usercache.json`.

Notes and tips
- Many endpoints assume the S3/local-folder layout under `servers/` and that `servers/:id/server.json` exists.
- Admin/extension points: `routes/server/index.js` also loads `extensions/*.js` and mounts them under `/x/<name>` if present.
- If you add or change any public API endpoint, update `quartz.wiki` docs and the frontend `observer/src/` fetches that call the endpoint.

End of document
