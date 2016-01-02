Displays how many servers support which bulk encryption method.
Remember: A server can support many different bulk encryptions.
> ``/enc/overivew``

**Parameters**
- tld: get result specific for top level domain

**Example curl request**  
```sh
$ curl 'https://hotcat.de:1337/api/v0/enc/overview'
$ curl 'https://hotcat.de:1337/api/v0/enc/overview?tld=de'
```

**Example Response**
```json
[
    {
        "_id":"2015_12",
        "encs":[
            {
                "_id":"5682a2fdd616956b13b63d48",
                "enc":"DES(40)",
                "month":"2015_12",
                "tld":"__all",
                "count":​20329,
                "__v":​0
            },
            {
                "_id":"5682a2fdd616956b13b63d49",
                "enc":null,
                "month":"2015_12",
                "tld":"__all",
                "count":​102041,
                "__v":​0
            },
            {
                "_id":"5682a2fdd616956b13b63d4a",
                "enc":"3DES(168)",
                "month":"2015_12",
                "tld":"__all",
                "count":​383714,
                "__v":​0
            },
            {
                "_id":"5682a2fdd616956b13b63d4b",
                "enc":"AES(128)",
                "month":"2015_12",
                "tld":"__all",
                "count":​424439,
                "__v":​0
            },
            {
                "_id":"5682a2fdd616956b13b63d4c",
                "enc":"AES(256)",
                "month":"2015_12",
                "tld":"__all",
                "count":​424545,
                "__v":​0
            },
            {
                "_id":"5682a2fdd616956b13b63d4d",
                "enc":"RC4(128)",
                "month":"2015_12",
                "tld":"__all",
                "count":​200442,
                "__v":​0
            },
            {
                "_id":"5682a2fdd616956b13b63d4e",
                "enc":"AESGCM(128)",
                "month":"2015_12",
                "tld":"__all",
                "count":​310029,
                "__v":​0
            },
            ...
        ]
    }
]
```
Explanation: For example, the bulk encryption method AES(256) was supported by 424545 servers in december 2015.