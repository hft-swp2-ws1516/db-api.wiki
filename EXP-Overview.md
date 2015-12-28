Displays how many servers have exp-enabled cipher suites.
> ``/exp/overview``

**Parameters**
- tld: get result specific for top level domain

**Example curl request**  
```sh
$ curl 'https://hotcat.de:1337/api/v0/exp/overview'
$ curl 'https://hotcat.de:1337/api/v0/exp/overview?tld=de'
```

**Example Response**
```json
[
    {
        "_id":"56769edd8d0585b58f7fb74f",
        "month":"2015_12",
        "tld":"__all",
        "expEnabled":​23154,
        "__v":​0,
        "id":"56769edd8d0585b58f7fb74f"
    },
    {
        "_id":"56769ff18d0585b58f7fb806",
        "month":"2015_11",
        "tld":"__all",
        "expEnabled":​18941,
        "__v":​0,
        "id":"56769ff18d0585b58f7fb806"
    }
]
```
Explanation: For example, exp was enabled by ​18941 servers in november 2015.