- Deletes given logs (all given timestamps for given all keys)
- Request type: `POST`
- Authorization: Bearer (MSAD Token)
- Note: Although the original idea was for it to take `DELETE` requests, these generally don't come with bodies

- Request body: 
```json
[
   {
      "key":"BBB:10.1.3.121:BBB-SIMAR-Mini-05",
      "timestamps":[
         "1643355296"
      ]
   }
]
```
- Return body:
```
OK
```