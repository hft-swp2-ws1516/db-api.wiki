Displays how many servers have perfect forward secrecy enabled and how many doesn't support pfs.
> ``/pfs/overview``

**Parameters**
-  This endpoint doesn't need any parameters.

**Example curl request**  
```sh
$ curl 'http://tls.thejetlag.de:1337/api/v0/pfs/overview
```

**Example Response**
```json
{
    "pfsEnabled": 36540,
    "pfsDisabled": 32290,
    "total": 68830
}
```