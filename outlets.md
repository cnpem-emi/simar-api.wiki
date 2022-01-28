- Sets outlet status (`POST`) or gets outlet status (`GET`)
- Request type: `GET`, `POST`
- Authorization: Bearer (MSAD Token)
- Request args (both): ?host=hostRedisKey

- Request body (`POST`):
```json
{"outlets":[0,0,0,0,0,0,0,0]}
```
- Return body (`POST`):
```
OK
```
- Return body (`GET`):
```json
{"outlets":[0,0,0,0,0,0,0,0]}
``` 