- Gets or removes devices from the notification subscriber list
- Request type: `DELETE`, `GET`
- Authorization: Bearer (MSAD Token)
- Request args (`DELETE`): `?endpoint=https://endpointurl`
- Return body (`GET`): 
```json
{
  "devices": [
    {
      "auth": "base64String",
      "endpoint": "https://endpoint.com",
      "host": "ais-eng-srv-la.cnpem.br",
      "p256dh": "base64string",
      "user_agent": "userAgent"
    }
  ],
  "telegram_id": 123456789
}
```

- Return body (`DELETE`): ```OK```