Displays how many servers have perfect forward secrecy enabled and how many doesn't support pfs.
> ``/pfs/overview``

**Parameters**
-  This endpoint doesn't need any parameters.

**Example curl request**  
```sh
$ curl 'http://tls.thejetlag.de:1337/api/v0/pfs/overview'
```

**Example Response**
```json
[
    {
        "_id": "565b876db24c080b4e10f5f8",
        "month": "2015_11",
        "pfsEnabled": 217092,
        "pfsDisabled": 141164,
        "total": 358256,
        "__v": 0,
    }
]
```