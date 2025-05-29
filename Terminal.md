## **Read Terminal Output**

**URL**  
`GET /server/:id/terminal/`

**Parameters**

| Parameter | Type   | Example       | Description                          |
|-----------|--------|---------------|--------------------------------------|
| username  | Header | email:e@x.com   | type:string    |
| token     | Header | a1c45x3-8ded...        | Authentication token                 |

**Description**

Returns the current output of the Minecraft server's terminal window as plain text.

**Example Response**
```
[INFO] Starting Minecraft server version 1.20.1
[INFO] Done (8.732s)! For help, type "help"
```

---

## **Write to Terminal**

**URL**  
`POST /server/:id/terminal/`

**Parameters**

| Parameter | Type   | Example                        | Description                                       |
|-----------|--------|--------------------------------|---------------------------------------------------|
| username  | Header | email@x.com                    | Email associated with the account                 |
| token     | Header | abc123                         | Authentication token                              |
| cmd       | Query  | say Server restarting in 5 min | Command string to be sent to the server terminal  |

**Description**

Executes a command in the server's terminal.

**Example Response**
```
Success
```
