## Basics

What does HTTP stand for?::Hypertext Transfer Protocol

What are the two kinds of HTTP message?::A **request** from the client, and a **response** from the server.

The default port for HTTP is ==80==.

The default port for HTTPS is ==443==.

What does HTTPS add to HTTP?::Encryption with TLS, so that no one on the network can read or change the messages.

## Methods

Which method reads a resource without changing it?::`GET`

Which method creates a new resource?::`POST`

==PUT== replaces a resource, and ==PATCH== changes part of it.

Which method removes a resource?::`DELETE`

What does it mean when a method is idempotent?::Sending the same request many times has the same result as sending it once. *GET, PUT, and DELETE are idempotent. POST is not.*

## Status codes

What does each group of status codes mean?
?
- `1xx`: information
- `2xx`: success
- `3xx`: redirect
- `4xx`: the client made an error
- `5xx`: the server made an error

What does status `200` mean?::OK

What does status `201` mean?::Created

What does status `301` mean?::Moved Permanently

What does status `304` mean?::Not Modified *the saved copy is still good*

What does status `401` mean?::Unauthorized *you are not signed in*

What does status `403` mean?::Forbidden *you are signed in, but not allowed*

What does status `404` mean?::Not Found

What does status `429` mean?::Too Many Requests

What does status `500` mean?::Internal Server Error

What does status `503` mean?::Service Unavailable

## Headers

Which header gives the format of the request body?::`Content-Type`

Which header tells the server which formats the client can read?::`Accept`

Which header carries a token or a password?::`Authorization`

Which header tells a browser how long it can keep a response?::`Cache-Control`

Which header on a redirect gives the new address?::`Location`

## Whole messages

Write the smallest valid GET request for `/decks` on `example.com`.
?
```http
GET /decks HTTP/1.1
Host: example.com
```

Write the first line of a response for a page that was not found.
?
```http
HTTP/1.1 404 Not Found
```

Write a POST request that sends JSON to `/decks` on `example.com`.
?
```http
POST /decks HTTP/1.1
Host: example.com
Content-Type: application/json
Content-Length: 19

{"name": "Spanish"}
```
