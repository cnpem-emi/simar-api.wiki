- Registers user for Telegram message warnings and sends confirmation message (or unlinks them)
- Request type: `POST`, `DELETE`
- Authorization: Bearer (MSAD Token)
- Request body: 
```json
{ "id": 23123321231}
```
- Return body (`POST`): Telegram API response
- Return body (`DELETE`): ```OK```