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