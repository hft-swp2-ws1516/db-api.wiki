Displays how many servers support which authentication method.
Remember: A server can support many different Auths.
> ``/auth/overivew``

**Parameters**
- tld: get result specific for top level domain

**Example curl request**  
```sh
$ curl 'https://hotcat.de:1337/api/v0/auth/overview'
$ curl 'https://hotcat.de:1337/api/v0/auth/overview?tld=de'
```

**Example Response**
```json
[
    {
        "_id":"2015_12",
        "auths":[
            {
                "_id":"56814345d616956b13b61590",
                "auth":"DSS",
                "month":"2015_12",
                "tld":"__all",
                "count":​2,
                "__v":​0
            },
            {
                "_id":"56814345d616956b13b61591",
                "auth":"ECDH",
                "month":"2015_12",
                "tld":"__all",
                "count":​4,
                "__v":​0
            },
            {
                "_id":"56814345d616956b13b61592",
                "auth":null,
                "month":"2015_12",
                "tld":"__all",
                "count":​102041,
                "__v":​0
            },
            {
                "_id":"56814345d616956b13b61593",
                "auth":"None",
                "month":"2015_12",
                "tld":"__all",
                "count":​16307,
                "__v":​0
            },
            {
                "_id":"56814345d616956b13b61594",
                "auth":"RSA",
                "month":"2015_12",
                "tld":"__all",
                "count":​433321,
                "__v":​0
            },
            {
                "_id":"56814345d616956b13b61595",
                "auth":"ECDSA",
                "month":"2015_12",
                "tld":"__all",
                "count":​12357,
                "__v":​0
            }
        ]
    }
]
```
Explanation: For example, the authentication RSA was supported by ​433321 servers in december 2015.