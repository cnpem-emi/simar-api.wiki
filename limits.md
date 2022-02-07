- Changes limits for given PVs or deletes all of them for the given user
- Request type: `POST`, `DELETE`
- Authorization: Bearer (MSAD Token)
- Request body: 
```json
{ "pvs": [{ "name": "PVName", "hi_limit": 30, "lo_limit": 20 }]}
```
- Return body:
```
OK
```