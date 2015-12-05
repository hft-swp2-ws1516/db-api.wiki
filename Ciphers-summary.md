Displays a summary about how much servers support a cipher suite.
Reminder: Of course one single server can support many many different cipher suites.
> ``/ciphers/summary``

**Parameters**  

**Example curl request**  
```sh
$ curl 'http://tls.thejetlag.de:1337/api/v0/ciphers/summary'
```

It is also possible to request the summarized results of a specific top level domain by simply extending the URL to call. For example, let us assume we only wanted to view the results for top level domain 'ru'. Instead of
> ``/ciphers/summary``
we would then write
> ``/ciphers/summary?tld=ru``

**Example curl request for top level domain 'ru'**
```sh
$ curl 'http://tls.thejetlag.de:1337/api/v0/ciphers/summary?tld=ru'
```

**Example Response**
```json
[
    {
        "_id": "565b8632b24c080b4e10f5f6",
        "month": "2015_11",
        "__v": 0,
        "summary": [
            {
                "_id": "565b8632eef43329295c3e77",
                "status": "accepted",
                "protocol": "TLSv1.0",
                "cipher": "DES-CBC3-SHA",
                "count": 206524
            },
            {
                "_id": "565b8632eef43329295c3e76",
                "status": "accepted",
                "protocol": "TLSv1.0",
                "cipher": "AES128-SHA",
                "count": 203639
            },
            {
                "_id": "565b8632eef43329295c3e75",
                "status": "accepted",
                "protocol": "TLSv1.0",
                "cipher": "AES256-SHA",
                "count": 200423
            },
            {
                "_id": "565b8632eef43329295c3e74",
                "status": "accepted",
                "protocol": "TLSv1.1",
                "cipher": "AES128-SHA",
                "count": 161370
            },
            ...
        ]
    }
]
```
For example, AES128-SHA in TLSv1.0 is accepted (not preferred) by 35617 servers. Reminder: Of course a server can support many many different cipher suites.

