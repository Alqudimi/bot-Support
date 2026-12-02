# API Reference — bot-Support

This project exposes an HTTP API. The exact routes are defined in the application source; this page documents how to work with them correctly.

## Base URL

```
http://localhost:<PORT>     # default port per README / .env
```

Start the server first (see [README.md](../README.md#usage)).

## Authentication (where applicable)

| Method | Header / location | Notes |
|---|---|---|
| API key | `Authorization: Bearer <key>` or `X-API-Key` | Generate keys per your deployment; never commit them |
| Session/JWT | `Authorization: Bearer <token>` | For web-app login flows |

## Conventions

- **Content type:** `application/json` for bodies.
- **Errors:** JSON object with `detail` / `error` field — read it before retrying.
- **Status codes:** `200` OK · `400` bad input · `401`/`403` auth · `404` missing · `422` validation · `500` server bug.
- **Rate limits:** respect `429` responses with backoff if configured.

## Quick health check

```bash
curl -s http://localhost:<PORT>/health || curl -s http://localhost:<PORT>/ -o /dev/null -w "%{http_code}\n"
```

## Calling the API

```bash
# Example request shape — replace path and fields per the actual routes
curl -X POST http://localhost:<PORT>/api/<route> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"key": "value"}'
```

## Discovery

- OpenAPI/Swagger UI: if the framework is FastAPI, try `http://localhost:<PORT>/docs`.
- Route listing: check the server startup log — most frameworks print registered routes.

## Versioning

The API follows the project version (see [CHANGELOG.md](../CHANGELOG.md)). Breaking changes are called out there explicitly.

---

Maintained by [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) · Alqudimi Technology
