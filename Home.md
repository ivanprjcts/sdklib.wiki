# Sdklib #

Welcome to the sdklib wiki!

## HTTP protocol ##

* [Http methods - w3](https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html)
* [Wikipedia](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol)

| HTTP method | RFC | Request has body | Resonse has body | Safe | Idempotent | Cacheable |
|---|---|---|---|---|---|---|
| GET | [rfc7231](https://tools.ietf.org/html/rfc7231) | No | Yes | Yes | Yes | Yes|
| HEAD | [rfc7231](https://tools.ietf.org/html/rfc7231) | No | No | Yes | Yes | Yes|
| POST | [rfc7231](https://tools.ietf.org/html/rfc7231) | yes| Yes | No | No | Yes|
| PUT | [rfc7231](https://tools.ietf.org/html/rfc7231) | Yes| Yes | No| Yes | No |
| DELETE | [rfc7231](https://tools.ietf.org/html/rfc7231) | No | Yes | No| Yes | No |
| CONNECT | [rfc7231](https://tools.ietf.org/html/rfc7231) | Yes| Yes | No | No | No |
| OPTIONS | [rfc7231](https://tools.ietf.org/html/rfc7231) | No | Yes | Yes | Yes | No |
| TRACE | [rfc7231](https://tools.ietf.org/html/rfc7231) | No | Yes | Yes | Yes | No |
| PATCH | [rfc7231](https://tools.ietf.org/html/rfc7231) | Yes| Yes | No | No | Yes|

## Future work ##

* Add more clients: 
    * smtp, 
    * pop3, 
    * imap, 
    * icap.

