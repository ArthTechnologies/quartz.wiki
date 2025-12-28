## **Get Server Info**

**URL**  
`GET /server/:id/settings`

**Parameters**

| Parameter | Type   | Example           | Description                       |
| --------- | ------ | ----------------- | --------------------------------- |
| username  | Header | email:e@x.com       | type:string |
| token     | Header | abc123            | Authentication token              |

**Example Response**
```
{
  "msg": "Success: Got server info",
  "desc": "Welcome to my Minecraft server!",
  "secret": "s3cr3t",               # (Paper only) server secret used for proxy config
  "proxiesEnabled": true,
  "automaticStartup": false,
  "allowedAccounts": ["acct1:username1", "acct2:username2"],
  "javaVersion": "17",
  "startupFlags": "-Xmx2G -Xms1G"
}

```

---

## **Update Server Info**

**URL**  
`POST /server/:id/settings`

**Parameters**

| Header   | Example      | Description                       |
| -------- | ------------ | --------------------------------- |
| username | email@x.com  | Email associated with the account |
| token    | abc123       | Authentication token              |

**Parameters**

These fields are accepted in the request body (JSON or form-encoded). Only include the fields you want to change:

| Field         | Type    | Example                      | Notes |
|---------------|---------|------------------------------|-------|
| desc          | String  | `Lowpixel: Skywars & More!`  | MOTD/description written to `server.properties` or `velocity.toml` depending on software |
| newName       | String  | `Lowpixel`                   | Update the human-facing server name |
| javaVersion   | String  | `17`                         | Persisted to `server.server.json` |
| proxiesEnabled| Boolean | `true`                       | Paper-specific; triggers `f.proxiesToggle` with provided `fSecret` |
| fSecret       | String  | `anotherSecret`              | Paper-specific secret used when toggling proxy settings |

Example response:
```
{"msg":"Success: Set server info"}
```

---

## Upload server icon

**URL**
`POST /server/:id/settings/icon`

**Headers**
- `username`, `token`

**Body**
- multipart/form-data with a single file field named `file` (PNG, 64x64 required)

**Description**
Uploads an icon to `servers/:id/server-icon.png`. Returns 200 on success or 400 if dimensions are wrong.

Example success:
```
{"msg":"Success: Set server icon"}
```

## Download server icon

**URL**
`GET /server/:id/settings/icon`

**Description**
Returns the server icon if present, otherwise the repo's default template icon. Requires auth headers.

---

## Set startup flags

**URL**
`POST /server/:id/settings/setStartupFlags`

**Body**
- JSON: `{ "flags": "-Xmx2G -Xms1G" }`

**Description**
Persists `server.startupFlags` into `servers/:id/server.json`.


**Example Response**
```
"msg":"Success: Set server info"
```