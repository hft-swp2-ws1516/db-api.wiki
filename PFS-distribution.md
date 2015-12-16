Displays how many servers support a KX method at a specific key strenght (also called "group").  
Remember: A server can support many different KX methods at different key strenghts.
> ``/pfs/distribution``

**Parameters**
- tld: via tld parameter you can receive specific information for top level domain

**Example curl request**  
```sh
$ curl 'http://h2511680.stratoserver.net:1337/api/v0/pfs/distribution'
$ curl 'http://h2511680.stratoserver.net:1337/api/v0/pfs/distribution?tld=com'
```

**Example Response**
```json
[
    {
        "_id": "565b866fb24c080b4e10f5f7",
        "month": "2015_11",
        "__v": 0,
        "distribution": [
            {
                "_id": "565b914f6c0e26326a7045c7",
                "kxStrenght": "256",
                "kx": "ECDH",
                "count": 174877
            },
            {
                "_id": "565b914f6c0e26326a7045c6",
                "kxStrenght": "1024",
                "kx": "DH",
                "count": 92361
            },
            {
                "_id": "565b914f6c0e26326a7045c5",
                "kxStrenght": "2048",
                "kx": "DH",
                "count": 61236
            },
            {
                "_id": "565b914f6c0e26326a7045c4",
                "kxStrenght": "4096",
                "kx": "DH",
                "count": 3666
            },
            {
                "_id": "565b914f6c0e26326a7045c3",
                "kxStrenght": "521",
                "kx": "ECDH",
                "count": 2941
            },
            {
                "_id": "565b914f6c0e26326a7045c2",
                "kxStrenght": "384",
                "kx": "ECDH",
                "count": 783
            },
            {
                "_id": "565b914f6c0e26326a7045c1",
                "kxStrenght": "768",
                "kx": "DH",
                "count": 206
            },
            {
                "_id": "565b914f6c0e26326a7045c0",
                "kxStrenght": "3072",
                "kx": "DH",
                "count": 57
            },
            {
                "_id": "565b914f6c0e26326a7045bf",
                "kxStrenght": "570",
                "kx": "ECDH",
                "count": 34
            },
            {
                "_id": "565b914f6c0e26326a7045be",
                "kxStrenght": "2236",
                "kx": "DH",
                "count": 11
            },
            {
                "_id": "565b914f6c0e26326a7045bd",
                "kxStrenght": "512",
                "kx": "DH",
                "count": 2
            },
            {
                "_id": "565b914f6c0e26326a7045bc",
                "kxStrenght": "3092",
                "kx": "DH",
                "count": 1
            },
            {
                "_id": "565b914e6c0e26326a7045bb",
                "kxStrenght": "256",
                "kx": "DH",
                "count": 1
            },
            {
                "_id": "565b914e6c0e26326a7045ba",
                "kxStrenght": "8192",
                "kx": "DH",
                "count": 1
            },
            {
                "_id": "565b914e6c0e26326a7045b9",
                "kxStrenght": "1536",
                "kx": "DH",
                "count": 1
            }
        ],
    }
]
```
Explanation: For example, DH as key exchange method with 4096 Bits is supported by 3666 servers.