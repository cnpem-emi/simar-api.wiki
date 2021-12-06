- Changes limits for given PVs
- Request type: `POST`
- Authorization: Bearer (MSAD Token)
- Request body: 
```json
{ "pvs": [{ "name": "PVName", "hi_limit": 30, "lo_limit": 20 }]}
```
- Return body:
```
OK
```