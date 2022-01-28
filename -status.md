- Gets a Beaglebone host's status
- Request type: `GET`
- Follows BBBread state string pattern (`Connected`, `Disconnected` and new IP/hostname if moved)

- Return body:
```json
{"status":"Connected"}
```