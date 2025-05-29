## **Delete a file/folder**

**URL**
`POST /files/:id/delete/:path/`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| username | Header       | email:e@x.com | type:string |
| token   | Header        | 7ecf-41ad-93d9.... | A valid email address |
| path      | Path       | plugins*geyser-spigot.jar | path from main folder to the file/folder, use `*` instead of `/`. |
| folder      | Query       | false | true = folder, false = file. |

**Example Response**
```
"msg":"Done"
```

## **Extract a zip file**

**Note**: Contents will end up in a folder with the same name as the zip file, located in the same folder as the zip file.

**URL**
`POST /files/:id/extract/:path/`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| username | Header       | email:e@x.com | type:string |
| token   | Header        | 7ecf-41ad-93d9.... | A valid email address |
| path      | Path       | mods.zip | path from main folder to the file/folder, use `*` instead of `/`. |

**Example Response**
```
"msg":"Done"
```

## **Compress a folder into zip**

**Note**: The zip file will end up in the main folder

**URL**
`POST /files/:id/compress/:path/`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| username | Header       | email:e@x.com | type:string |
| token   | Header        | 7ecf-41ad-93d9.... | A valid email address |
| path      | Path       | plugins*Dynmap | path from main folder to the file/folder, use `*` instead of `/`. |

**Example Response**
```
"msg":"Done"
```

## **Rename a file/folder**

 **URL** `POST /files/:id/rename/`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| username | Header       | email:e@x.com | type:string |
| token   | Header        | 7ecf-41ad-93d9.... | A valid email address |
| from      | Body       | mods*iceandfire.jar | path from main folder to the current file/folder, use `*` instead of `/`. |
| to      | Body       | iceandwater.jar | new filename. Don't include path. |

**Example Response**
```
"msg":"Rename successful."
```

## **Download a file/folder**

**Note**: The user should download by directly accessing the link via an <a> element. No headers are neccescary.

**Note**: If it's a folder, it will be converted to zip.

**URL**
`GET /files/:id/download/:path/`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| key | Query       | jd3e8xf3jc7h33k9i2...  | Obtained currently from `/server/:id/getFtpToken/` |
| path      | Query       | plugins*Dynmap | path from main folder to the file/folder, use `*` instead of `/`. |

**Example Response**
```
[filedata]
```

## **Upload a file**

 **URL** `POST /files/:id/upload/:path/`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| username | Header       | email:e@x.com | type:string |
| token   | Header        | 7ecf-41ad-93d9.... | A valid email address |
| path      | Path       | plugins*Dynmap | path from main folder to the file/folder, use `*` instead of `/`. |
| [file]      | File       | N/A | A file |

**Example Response**
```
"Upload Complete."
```

## **Get the filelist**

 **URL** `GET /files/:id/`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| username | Header       | email:e@x.com | type:string |
| token   | Header        | 7ecf-41ad-93d9.... | A valid email address |

**Example Response**
```
[
	["config:servers/123/config:100", ["paper.yml:servers/123/config/paper.yml:101"]],
	"server.jar:servers/123/server.jar:300"
]
```

## **Get the text of a file**

 **URL** `GET /files/:id/read/:path`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| username | Header       | email:e@x.com | type:string |
| token   | Header        | 7ecf-41ad-93d9.... | A valid email address |
| path      | Path       | eula.txt | path from main folder to the file, use `*` instead of `/`. |


**Example Response**
```
"content": "eula=false\n"
```

## **Write to a textfile**

**URL**  `POST /files/:id/write/:path/`

**Parameters**

| Parameter | Type   | Example                          | Description                                                                        |
| --------- | ------ | -------------------------------- | ---------------------------------------------------------------------------------- |
| username  | Header | email:e@x.com                   | type:string                                                                       |
| token     | Header | 7ecf-41ad-93d9                   | A valid authentication token                                                       |
| path      | Path   | configs*server.yml              | Path to existing file in main folder, use `*` instead of `/`.                      |
| content   | Body   | {content: "..."}                 | New file content (overwrites existing). Must be <= 500KB and not a protected file. |

**Example Response**

```
{"msg":"Done"}
```

---

## **Download main folder**

**URL**  `
GET /files/:id/mainfolder`

**Parameters**

| Parameter | Type  | Example               | Description                                                    |
| --------- | ----- | --------------------- | -------------------------------------------------------------- |
| key       | Query | jd3e8xf3jc7h33k9i2... | Access key for main folder download (generated via FTP token). |

**Description**

Zips the entire server folder and streams it as a downloadable ZIP archive named `<id>.zip`. After download, the temporary ZIP is deleted from the server.

**Example Response**

```
[binary zip stream]
```


