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
  "msg": "Success: Got server info"
  "iconUrl": "/images/placeholder.webp"
  "desc": "Welcome to my Minecraft server!"
  "secret": "s3cr3t"
  "proxiesEnabled": true
  "automaticStartup": false
  "allowedAccounts": ["acct1:username1", "acct2:username2"]
  "javaVersion": "17"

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

| Header         | Type    | Example | Description                                                                                             |
| -  | - | - | - |
| icon          | String  | `https://.../icon.png`          | URL of the new server icon image            |
| desc          | String  | `Lowpixel: Skywars & More!` | MOTD/description to set in the server configuration           |
| newName       | String  | `Lowpixel`                |  New name for the server                                                                    |
| javaVersion   | String  | `17`                            |  Java version                                                |
| proxiesEnabled| Boolean | `true`                          | _(Paper only)_ Enable or disable proxies in `server.properties`                                   |
| fSecret       | String  | `anotherSecret`                 | _(Paper only)_ Required secret when toggling proxy protocol via the Paper server configuration script. |

**Example Response**
```
"msg":"Success: Set server info"
```