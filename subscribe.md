- Subscribes user to PVs
- Request type: `POST`
- Authorization: Bearer (MSAD Token)
- Request body: 
```json
{
    "sub": {
        "endpoint": "https://endpoint.com/endpoint",
        "keys": {
           "auth": "1234abcd",
           "p256dh": "1234abcd"
        },
    },
    "pvs": ["PV:Name", "PV:Name2"]
}
```
- Return body:
```json
["PV:Name", "PV:Name2"]
```