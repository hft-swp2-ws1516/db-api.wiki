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