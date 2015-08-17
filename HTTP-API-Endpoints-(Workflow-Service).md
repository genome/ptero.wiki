External API Endpoints:
  * [POST /v1/workflows](#post-v1workflows)
  * [GET /v1/workflows](#get-v1workflows)
  * [GET /v1/reports](#get-v1reports)
  * [GET /v1/executions](#get-v1executions)
  * [PATCH /v1/executions](#patch-v1executions)

Internal API Endpoints:
  * [POST /v1/callbacks/tasks](#post-v1callbackstasks)
  * [POST /v1/callbacks/methods](#post-v1callbacksmethods)

---
###JSON for content
All `POST` and `PATCH` endpoints will accept requests only if their `Content-Type` header is set to `application/json`.  If you wish to gzip encode your requests, they must include the header `Content-Encoding` and it must be set to `gzip`.

All responses will be of type `application/json`.  If you want to receive gzipped response bodies, requests should contain the `Accept-Encoding` header and set it to `gzip`.  This does not guarantee that a response body will be gzipped, as the server will only gzip "large" response bodies.

---
###POST /v1/workflows
Accepted Request Headers:
  * `content-encoding` is optional and if specified can be set to `identity` or `gzip`.
  * `accept-encoding` is optional and if specified can be set to `gzip`.


---
###GET /v1/workflows

---
###GET /v1/reports

---
###GET /v1/executions

---
###PATCH /v1/executions

---
###POST /v1/callbacks/tasks

---
###POST /v1/callbacks/methods