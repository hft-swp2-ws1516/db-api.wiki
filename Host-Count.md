Counts the scanned hosts grouped by month.
> ``/hostcount/{?tld}``

**Parameters**  
- tld: get specific results for a top level domain

**Example curl request**  
```sh
$ curl 'https://hotcat.de:1337/api/v0/hostcount'
$ curl 'https://hotcat.de:1337/api/v0/hostcount?tld=com'
```

**Example Response**
```json
[
    {
        "_id":"567423808d0585b58f7fb535",
        "month":"2015_12",
        "tld":"__all",
        "hostCount":​639578,
        "__v":​0,
        "id":"567423808d0585b58f7fb535"
    },
    {
        "_id":"567427058d0585b58f7fb741",
        "month":"2015_11",
        "tld":"__all",
        "hostCount":​537337,
        "__v":​0,
        "id":"567427058d0585b58f7fb741"
    }
]
```
Explanation: For example, the counted hosts was 537337 in november 2015.