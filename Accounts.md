## **Create an email-based account**

**URL**
`POST /email/signup/`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| password      | Body       | mcRules2019! | 7+ character password |
| confirmPassword | Body       | mcRules2019! | Same as password |
| cloudflareVerifyToken | Query       | 0.bZg8QAGH... | Only required if cloudflare verify is enabled in config |
| username   | Query        | e@x.com | A valid email address |

**Example Response**
```
"token":"a7de336c-7ecf-41ad-93d9-14afc32724"
"accountId":"acc_d336c7ecf3ad9d914afc842e44"
```

## **Sign-in to an email-based account**

**URL**
`POST /email/signin/`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| password      | Body       | mcRules2019! | The password |
| cloudflareVerifyToken | Query       | 0.bZg8QAGH... | Only required if cloudflare verify is enabled in config |
| username   | Query        | e@x.com | The email address |

**Succesful Response**
```
"token":"a7de336c-7ecf-41ad-93d9-14afc32724"
"accountId":"acc_d336c7ecf3ad9d914afc842e44"
```

## **Delete an email-based account**

**URL**
`DELETE /email/`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| password      | Body       | mcRules2019! | The password |
| token | Header       | a7de336c-7e... | Given at signup/in |
| username   | Header        | e@x.com | The email address |

**Succesful Response**
```
"success":true
```

## **Reset an email-based account's password**

**URL**
`POST /email/resetPassword/`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| password      | Body       | mcRules2019! | The password |
| confPassword      | Body       | mcRules2019! | The same password |
| last4 | Query       | 3721 | Last 4 digits of card |
| email   | Query        | e@x.com | The email address |

**Succesful Response**
```
"success":true
```

## **Signup/Signin with discord**

**URL**
`POST /discord/`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| token      | Query       | b4o0emf... | Provided by discord after a user goes through their oauth |

**Succesful Response**
```
"email":"e@x.com"
"token": "a7de336c-7ecf-41ad-93d9-14afc32724"
"accountId": "acc_d336c7ecf3ad9d914afc842e44"
"username": "discordguy38"
"firstTime": false
"avatar": "https://cdn.discordapp.com/avatars/8z93d7g4f7/dfjrefw809djfs.webp"
"bannerColor": "#FF77FF"
```

## **Delete an discord-based account**

**URL**
`DELETE /discord/`

**Parameters**

| Parameter   | Type | Example     | Description |
| - | - | - | - |
| token | Header       | a7de336c-7e... | Given at signup/in |
| username   | Header        | e@x.com | The email address |

**Succesful Response**
```
"success":true
```

## **🚧 WIP / Coming Soon 🚧**

**Change an account to email-based** `POST /changeToEmail/`  
**Change an email-based account's email** `POST /email`
