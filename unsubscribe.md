- Unsubscribes user to PVs
- Request type: `POST`
- Authorization: Bearer (MSAD Token)
- Request body: 
```json
{
    "pvs": ["PV:Name", "PV:Name2"]
}
```
- Return body:
```json
["PV:Name", "PV:Name2"]
```