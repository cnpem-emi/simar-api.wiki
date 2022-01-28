- Gets current information for Beaglebones (`GET`) or deletes/reboots them (`POST`)
- Request type: `GET`, `POST`
- Authorization: Bearer (MSAD Token) (`POST`)
- Request body (`POST`): 
```json
{
    "reboot": ["BBB:10.1.3.121:BBB-SIMAR-Mini-05"],
    "delete": ["BBB:10.1.3.121:BBB-SIMAR-Mini-05"]
}
```
- Return body (`POST`):
```
OK
```
- Return body (`GET`): 
```json
{
    "details": "",
    "equipment": "Unknown",
    "ip_address": "10.1.3.121",
    "ip_type": "Static",
    "key": "BBB:10.1.3.121:BBB-SIMAR-Mini-05",
    "last_seen": "2022-01-28 10:46:45.430573-03:00",
    "name": "BBB-SIMAR-Mini-05",
    "ping_time": "1643377605.4305732",
    "role": "Primary",
    "sector": "Others",
    "simar_gia": "1",
    "state": "2",
    "state_string": "Disconnected"
}
```