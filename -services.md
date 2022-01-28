- Stops/restarts services for given hosts
- Request type: `POST`
- Authorization: Bearer (MSAD Token)
- Request body: 
```json
{
    "restart": [
        {
            "key": "BBB:10.1.3.121:BBB-SIMAR-Mini-05",
            "services": "bbbread"
        }
    ]
}
```
- Return body:
```
OK
```