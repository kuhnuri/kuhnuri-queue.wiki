This describes the resources that make up the Kuhnuri Queue REST API v1.

## Schema

All API access is over HTTP or HTTPS. All data is sent and received as JSON.

All timestamps return in ISO 8601 format:

```
YYYY-MM-DDTHH:MM:SSZ
```
## Authentication

TODO

```
POST /api/v1/login
POST /api/v1/logout
```
## Jobs

TODO

```
GET /api/v1/jobs
POST /api/v1/job
GET /api/v1/job/:id/log
GET /api/v1/job/:id
```

## Workers

TODO

```
POST /api/v1/work
PUT /api/v1/work
```

## Client errors

Sending invalid JSON will result in a `400 Bad Request` response.