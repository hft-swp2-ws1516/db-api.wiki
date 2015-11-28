Displays a summary about how much servers support a cipher suite.
Reminder: Of course one single server can support many many different cipher suites.
> ``/ciphers/summary``

**Parameters**  

**Example curl request**  
```sh
$ curl 'http://tls.thejetlag.de:1337/api/v0/ciphers/summary
```

**Example Response**
```json
[
    {
        "count": 35684,
        "cipher": "DES-CBC3-SHA",
        "protocol": "TLSv1.0",
        "status": "accepted"
    },
    {
        "count": 35617,
        "cipher": "AES128-SHA",
        "protocol": "TLSv1.0",
        "status": "accepted"
    },
    {
        "count": 34189,
        "cipher": "AES256-SHA",
        "protocol": "TLSv1.0",
        "status": "accepted"
    },
    ...
]
```
For example, AES128-SHA in TLSv1.0 is accepted (not preferred) by 35617 servers. Reminder: Of course a server can support many many different cipher suites.