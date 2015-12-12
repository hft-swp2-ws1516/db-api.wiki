A scan is the main product of the TLS Scanner.

- [List scans](#list-scans)
- [Get a scan](#get-a-scan)

## List scans
Returns a list of scans.
> ``GET /scans{?page}``

**Parameters**  
* `**page**` `(number, optional)`: The scan list is paginated, each page displays 10 scans. If you want to see the 10-20 scans, set page=1.  
 **Default** is 0. 

**Example curl request**  
```sh
$ curl 'http://h2511680.stratoserver.net:1337/api/v0/scans?page=3'
```

**Example Response**
```json
[
    {
        "_id": "5657170dec880e727a77078c",
        "scanError": false,
        "scanDate": "2015-11-26T14:28:29.214Z",
        "tld": "com",
        "domain": "google.com",
        "__v": 0,
        "ciphers": [
            {
                "cipher": "ECDHE-ECDSA-AES128-GCM-SHA256",
                "protocol": "TLSv1.2",
                "status": "preferred",
                "curve": "P-256",
                "bits": 128,
                "kxStrenght": 256,
                "kx": "ECDH",
                "au": "ECDSA",
                "enc": "AESGCM(128)",
                "mac": "AEAD",
                "export": false,
                "_id": "56571711ec880e727a770792"
            },
            ...
        ],
        "certificate": {
            "subject": "*.google.com",
            "publicKeyLength": 2048,
            "publicKeyAlgorithm": "rsaEncryption",
            "signatureAlgorithm": "sha256WithRSAEncryption",
            "notValidBefore": "2015-11-12T18:51:54.000Z",
            "notValidAfter": "2016-02-10T00:00:00.000Z",
            "selfSigned": false,
            "issuer": "Google Internet Authority G2",
            "expired": false
        },
        "sources": [
            "alexa-top-1m.txt"
        ],
        "id": "5657170dec880e727a77078c"
    },
    {
        "_id": "5657170eec880e727a77078d",
        "scanError": false,
        "scanDate": "2015-11-26T14:28:30.188Z",
        "tld": "com",
        "domain": "youtube.com",
        "__v": 0,
        "ciphers": [
            {
                "cipher": "ECDHE-ECDSA-AES128-SHA",
                "protocol": "TLSv1.2",
                "status": "accepted",
                "curve": "P-256",
                "bits": 128,
                "kxStrenght": 256,
                "kx": "ECDH",
                "au": "ECDSA",
                "enc": "AES(128)",
                "mac": "SHA1",
                "export": false,
                "_id": "56571712ec880e727a7707c9"
            },
            ...
        ],
        "certificate": {
            "subject": "*.google.com",
            "publicKeyLength": 2048,
            "publicKeyAlgorithm": "rsaEncryption",
            "signatureAlgorithm": "sha256WithRSAEncryption",
            "notValidBefore": "2015-11-12T18:51:54.000Z",
            "notValidAfter": "2016-02-10T00:00:00.000Z",
            "selfSigned": false,
            "issuer": "Google Internet Authority G2",
            "expired": false
        },
        "sources": [
            "alexa-top-1m.txt"
        ],
        "id": "5657170eec880e727a77078d"
    },
    ...
]
```
***


## Get a specific scan
Returns a list of scans.
> ``GET /scans/{id}``


**Parameters**  
* **`id`** `(string, required)`: The scans id.

**Example curl request**  
```sh
$ curl 'http://h2511680.stratoserver.net:1337/api/v0/scans/5657190906be87ad37402dcc'
```

**Example Response**
```json
{
    "_id": "5657190906be87ad37402dcc",
    "scanError": false,
    "scanDate": "2015-11-26T14:36:57.287Z",
    "tld": "com",
    "domain": "amazon.com",
    "__v": 0,
    "ciphers": [
        {
            "cipher": "ECDHE-RSA-AES128-GCM-SHA256",
            "protocol": "TLSv1.2",
            "status": "preferred",
            "curve": "P-256",
            "bits": 128,
            "kxStrenght": 256,
            "kx": "ECDH",
            "au": "RSA",
            "enc": "AESGCM(128)",
            "mac": "AEAD",
            "export": false,
            "_id": "5657190f06be87ad37402e07"
        },
        {
            "cipher": "ECDHE-RSA-AES128-SHA256",
            "protocol": "TLSv1.2",
            "status": "accepted",
            "curve": "P-256",
            "bits": 128,
            "kxStrenght": 256,
            "kx": "ECDH",
            "au": "RSA",
            "enc": "AES(128)",
            "mac": "SHA256",
            "export": false,
            "_id": "5657190f06be87ad37402e08"
        },
        {
            "cipher": "ECDHE-RSA-AES128-SHA",
            "protocol": "TLSv1.2",
            "status": "accepted",
            "curve": "P-256",
            "bits": 128,
            "kxStrenght": 256,
            "kx": "ECDH",
            "au": "RSA",
            "enc": "AES(128)",
            "mac": "SHA1",
            "export": false,
            "_id": "5657190f06be87ad37402e09"
        },
        {
            "cipher": "AES128-GCM-SHA256",
            "protocol": "TLSv1.2",
            "status": "accepted",
            "bits": 128,
            "kxStrenght": 2048,
            "kx": "RSA",
            "au": "RSA",
            "enc": "AESGCM(128)",
            "mac": "AEAD",
            "export": false,
            "_id": "5657190f06be87ad37402e0a"
        },
        {
            "cipher": "AES128-SHA256",
            "protocol": "TLSv1.2",
            "status": "accepted",
            "bits": 128,
            "kxStrenght": 2048,
            "kx": "RSA",
            "au": "RSA",
            "enc": "AES(128)",
            "mac": "SHA256",
            "export": false,
            "_id": "5657190f06be87ad37402e0b"
        },
        {
            "cipher": "AES128-SHA",
            "protocol": "TLSv1.2",
            "status": "accepted",
            "bits": 128,
            "kxStrenght": 2048,
            "kx": "RSA",
            "au": "RSA",
            "enc": "AES(128)",
            "mac": "SHA1",
            "export": false,
            "_id": "5657190f06be87ad37402e0c"
        },
        {
            "cipher": "DES-CBC3-SHA",
            "protocol": "TLSv1.2",
            "status": "accepted",
            "bits": 112,
            "kxStrenght": 2048,
            "kx": "RSA",
            "au": "RSA",
            "enc": "3DES(168)",
            "mac": "SHA1",
            "export": false,
            "_id": "5657190f06be87ad37402e0d"
        },
        {
            "cipher": "ECDHE-RSA-AES128-SHA",
            "protocol": "TLSv1.1",
            "status": "preferred",
            "curve": "P-256",
            "bits": 128,
            "kxStrenght": 256,
            "kx": "ECDH",
            "au": "RSA",
            "enc": "AES(128)",
            "mac": "SHA1",
            "export": false,
            "_id": "5657190f06be87ad37402e0e"
        },
        {
            "cipher": "AES128-SHA",
            "protocol": "TLSv1.1",
            "status": "accepted",
            "bits": 128,
            "kxStrenght": 2048,
            "kx": "RSA",
            "au": "RSA",
            "enc": "AES(128)",
            "mac": "SHA1",
            "export": false,
            "_id": "5657190f06be87ad37402e0f"
        },
        {
            "cipher": "DES-CBC3-SHA",
            "protocol": "TLSv1.1",
            "status": "accepted",
            "bits": 112,
            "kxStrenght": 2048,
            "kx": "RSA",
            "au": "RSA",
            "enc": "3DES(168)",
            "mac": "SHA1",
            "export": false,
            "_id": "5657190f06be87ad37402e10"
        },
        {
            "cipher": "ECDHE-RSA-AES128-SHA",
            "protocol": "TLSv1.0",
            "status": "preferred",
            "curve": "P-256",
            "bits": 128,
            "kxStrenght": 256,
            "kx": "ECDH",
            "au": "RSA",
            "enc": "AES(128)",
            "mac": "SHA1",
            "export": false,
            "_id": "5657190f06be87ad37402e11"
        },
        {
            "cipher": "AES128-SHA",
            "protocol": "TLSv1.0",
            "status": "accepted",
            "bits": 128,
            "kxStrenght": 2048,
            "kx": "RSA",
            "au": "RSA",
            "enc": "AES(128)",
            "mac": "SHA1",
            "export": false,
            "_id": "5657190f06be87ad37402e12"
        },
        {
            "cipher": "DES-CBC3-SHA",
            "protocol": "TLSv1.0",
            "status": "accepted",
            "bits": 112,
            "kxStrenght": 2048,
            "kx": "RSA",
            "au": "RSA",
            "enc": "3DES(168)",
            "mac": "SHA1",
            "export": false,
            "_id": "5657190f06be87ad37402e13"
        }
    ],
    "certificate": {
        "subject": "www.amazon.com",
        "publicKeyLength": 2048,
        "publicKeyAlgorithm": "rsaEncryption",
        "signatureAlgorithm": "sha256WithRSAEncryption",
        "notValidBefore": "2015-11-17T00:00:00.000Z",
        "notValidAfter": "2016-12-30T23:59:59.000Z",
        "selfSigned": false,
        "issuer": "Symantec Class 3 Secure Server CA - G4",
        "expired": false
    },
    "sources": [
        "alexa-top-1m.txt"
    ],
    "id": "5657190906be87ad37402dcc"
}
```
***