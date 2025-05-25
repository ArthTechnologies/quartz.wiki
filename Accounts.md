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