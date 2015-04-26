This is a scheme for doing micropayments over HTTP using digital currencies like Bitcoin and Ripple.

Please try the reference implementation here:

https://github.com/mjethani/swim

## Mini specification

### Initial client request and 402 X-SWM response

```console
$ curl -I http://feed.manishjethani.com/blog.xml
HTTP/1.1 402 Payment Required
Server: nginx/1.6.2
Date: Mon, 13 Apr 2015 10:05:51 GMT
Content-Type: text/html; charset=utf-8
Content-Length: 1007
Connection: keep-alive
X-Powered-By: Express
X-SWM: 0.1
X-SWM-Object: eyJkYXRlIjoiMjAxNS0wNC0xM1QxMDowNTo1MC45NDdaIiwiY29udGVudCI6eyJkaWdlc3QiOiJiMGQxYzZkZjhlZmZiNTBmZjA1OWU5ZGViMGI1NGZiNSIsImRpZ2VzdEFsZ29yaXRobSI6Im1kNSIsInVyaSI6Imh0dHA6Ly9mZWVkLm1hbmlzaGpldGhhbmkuY29tL3NuYXBzaG90L2IwZDFjNmRmOGVmZmI1MGZmMDU5ZTlkZWIwYjU0ZmI1L2Jsb2cueG1sIn0sInZhbGlkaXR5IjozNjAwLCJwYXltZW50Ijp7Im5ldHdvcmsiOiJCaXRjb2luIiwiYWRkcmVzcyI6IjFOaXgzeTQxb2Yxb0gzU1pnZm04b1BMenl2U1NSZW45WkUiLCJhbW91bnQiOjEwMDAwMH19
X-SWM-Signature: G1yIf6y8pegj9UkaFyFTkgUzjdn/i4R0nweK9/f5JdNCcoehQYZSkW9WFNR7aLJO51GnUGyRySIHerBrLoje0Uc=
X-SWM-ID: f85af60b55168344e3b2440d19f05b67fea66e4f2ea5a26ca0d60cb5313b9f85
X-SWM-TTL: 10
ETag: W/"V7He7fHOIon0j2rz298pfQ=="
```

The server responds with a "402 Payment Required" status.

The following headers are returned:

 *  `X-SWM`
 *  `X-SWM-Object`
 *  `X-SWM-Signature`
 *  `X-SWM-ID`
 *  `X-SWM-TTL`

```console
$ curl -I http://feed.manishjethani.com/blog.xml | sed -nE 's/^X-SWM-Object: (.*)/\1/p' | base64 -D
{"date":"2015-04-13T10:19:22.433Z","content":{"digest":"b0d1c6df8effb50ff059e9deb0b54fb5","digestAlgorithm":"md5","uri":"http://feed.manishjethani.com/snapshot/b0d1c6df8effb50ff059e9deb0b54fb5/blog.xml"},"validity":3600,"payment":{"network":"Bitcoin","address":"1Nix3y41of1oH3SZgfm8oPLzyvSSRen9ZE","amount":100000}}
```

`X-SWM-Object` is a JSON object containing the server's offer. In SWM terminology, this is called the _ticket_.

`X-SWM-Signature` is a digital signature.

The ticket is signed with the server's private key corresponding with the payment address. In the above example, the ticket is signed with the Bitcoin private key for the address 1Nix3y41of1oH3SZgfm8oPLzyvSSRen9ZE.

`X-SWM-ID` is the unique ID identifying the ticket.

<p class="message">The ID is generated deterministically using the formula <code>id = sha256(object + signature)</code>, where <code>object</code> is the ticket object, <code>signature</code> is the digital signature, <code>sha256()</code> denotes the SHA-256 hash function, and <code>+</code> denotes concatenation.</p>

### Payment and access

The client makes a payment of 0.001 BTC to the Bitcoin address 1Nix3y41of1oH3SZgfm8oPLzyvSSRen9ZE, waits for 10 seconds, then accesses the content at http&#58;//feed.manishjethani.com/snapshot/b0d1...4fb5/blog.xml.

Optionally the client verifies that the hex-encoded MD5 digest of the content is b0d1c6df8effb50ff059e9deb0b54fb5.

### OP_RETURN

The ticket ID _must_ be included in the payment transaction.

In the case of Bitcoin, the value is included in the `OP_RETURN` of the transaction.

Other networks/currencies may have their own scheme. e.g. Ripple has a 256-bit `InvoiceID` field specifically for this purpose.

## How to help

You can send me your comments at manish.jethani+swim@gmail.com.

If you run into any bugs in the reference implementation, please report them on the project's [Issues page](https://github.com/mjethani/swim/issues).
