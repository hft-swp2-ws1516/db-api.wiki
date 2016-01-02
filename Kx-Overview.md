Displays how many servers support which key exchange method.
Remember: A server can support many different Auths.
> ``/kx/overivew``

**Parameters**
- tld: get result specific for top level domain

**Example curl request**  
```sh
$ curl 'https://hotcat.de:1337/api/v0/kx/overview'
$ curl 'https://hotcat.de:1337/api/v0/kx/overview?tld=de'
```

**Example Response**
```json
[
    {
        "_id":"2015_12",
        "kxs":[
            {
                "_id":"5682a818d616956b13b64d9a",
                "kx":"ECDH/RSA",
                "month":"2015_12",
                "tld":"__all",
                "count":​2,
                "__v":​0
            },
            {
                "_id":"5682a818d616956b13b64d9b",
                "kx":"RSA(512)",
                "month":"2015_12",
                "tld":"__all",
                "count":​23123,
                "__v":​0
            },
            {
                "_id":"5682a818d616956b13b64d9c",
                "kx":"DH(512)",
                "month":"2015_12",
                "tld":"__all",
                "count":​17682,
                "__v":​0
            },
            {
                "_id":"5682a818d616956b13b64d9d",
                "kx":"ECDH",
                "month":"2015_12",
                "tld":"__all",
                "count":​324880,
                "__v":​0
            },
            {
                "_id":"5682a818d616956b13b64d9e",
                "kx":"RSA",
                "month":"2015_12",
                "tld":"__all",
                "count":​410256,
                "__v":​0
            },
            {
                "_id":"5682a818d616956b13b64d9f",
                "kx":"ECDH/ECDSA",
                "month":"2015_12",
                "tld":"__all",
                "count":​2,
                "__v":​0
            },
            {
                "_id":"5682a818d616956b13b64da0",
                "kx":"DH",
                "month":"2015_12",
                "tld":"__all",
                "count":​297590,
                "__v":​0
            },
            {
                "_id":"5682a818d616956b13b64da1",
                "kx":null,
                "month":"2015_12",
                "tld":"__all",
                "count":​102041,
                "__v":​0
            }
        ]
    }
]
```
Explanation: For example, the key exchange method DH was supported by ​297590 servers in december 2015.