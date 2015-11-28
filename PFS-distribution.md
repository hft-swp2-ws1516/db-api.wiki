Displays how many servers support a KX method at a specific key strenght (also called "group").  
Remember: A server can support many different KX methods at different key strenghts.
> ``/pfs/distribution``

**Parameters**
- This endpoint doesn't need any parameters.

**Example curl request**  
```sh
$ curl 'http://tls.thejetlag.de:1337/api/v0/pfs/distribution
```

**Example Response**
```json
[
    {
        "count": 30373,
        "kx": "ECDH",
        "kxStrenght": 256
    },
    {
        "count": 14354,
        "kx": "DH",
        "kxStrenght": 1024
    },
    {
        "count": 8194,
        "kx": "DH",
        "kxStrenght": 2048
    },
    {
        "count": 667,
        "kx": "DH",
        "kxStrenght": 4096
    },
    {
        "count": 429,
        "kx": "ECDH",
        "kxStrenght": 521
    },
    {
        "count": 155,
        "kx": "ECDH",
        "kxStrenght": 384
    },
    {
        "count": 41,
        "kx": "DH",
        "kxStrenght": 768
    },
    {
        "count": 12,
        "kx": "DH",
        "kxStrenght": 3072
    },
    {
        "count": 10,
        "kx": "ECDH",
        "kxStrenght": 570
    },
    {
        "count": 6,
        "kx": "DH",
        "kxStrenght": 2236
    },
    {
        "count": 1,
        "kx": "DH",
        "kxStrenght": 512
    },
    {
        "count": 1,
        "kx": "DH",
        "kxStrenght": 1536
    }
]
```
Explanation: For example, DH as key exchange method with 4096 Bits is supported by 667 servers.