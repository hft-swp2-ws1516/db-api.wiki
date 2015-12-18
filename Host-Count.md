Counts the scanned hosts grouped by month.
> ``/hostcount/{?tld}``

**Parameters**  
- tld: get specific results for a top level domain

**Example curl request**  
```sh
$ curl 'http://hotcat.de:1337/api/v0/hostcount?tld=com'
$ curl 'http://hotcat.de:1337/api/v0/hostcount'
```