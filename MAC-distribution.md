Displays how many servers support which message authentication code method.
Remember: A server can support many different MACs.
> ``/mac/distribution``

**Parameters**
- tld: get result specific for top level domain

**Example curl request**  
```sh
$ curl 'http://h2511680.stratoserver.net:1337/api/v0/mac/distribution'
$ curl 'http://h2511680.stratoserver.net:1337/api/v0/mac/distribution?tld=de'
```

**Example Response**
```json
[
    {
        "_id": "566713debd84de05e46271e8",
        "month": "2015_11",
        "__v": 0,
        "distribution": [
            {
                "_id": "566713de8d42e00d7aa83d83",
                "mac": "SHA1",
                "count": 412480
            },
            {
                "_id": "566713de8d42e00d7aa83d82",
                "mac": "SHA256",
                "count": 318271
            },
            {
                "_id": "566713de8d42e00d7aa83d81",
                "mac": "AEAD",
                "count": 296521
            },
            {
                "_id": "566713de8d42e00d7aa83d80",
                "mac": "SHA384",
                "count": 279514
            },
            {
                "_id": "566713de8d42e00d7aa83d7f",
                "mac": "MD5",
                "count": 148277
            },
            {
                "_id": "566713de8d42e00d7aa83d7e",
                "mac": null,
                "count": 97105
            }
        ]
    },
    {
        "_id": "5667171abd84de05e46271ea",
        "month": "2015_12",
        "__v": 0,
        "distribution": [
            {
                "_id": "5667171ac54be25704e392bc",
                "mac": "SHA1",
                "count": 308104
            },
            {
                "_id": "5667171ac54be25704e392bb",
                "mac": "SHA256",
                "count": 237385
            },
            {
                "_id": "5667171ac54be25704e392ba",
                "mac": "AEAD",
                "count": 221705
            },
            {
                "_id": "5667171ac54be25704e392b9",
                "mac": "SHA384",
                "count": 208937
            },
            {
                "_id": "5667171ac54be25704e392b8",
                "mac": "MD5",
                "count": 110734
            },
            {
                "_id": "5667171ac54be25704e392b7",
                "mac": null,
                "count": 71833
            }
        ]
    }
]
```
Explanation: For example, SHA256 was supported by 237385 servers in december 2015.