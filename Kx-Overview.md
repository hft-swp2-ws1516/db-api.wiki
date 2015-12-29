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