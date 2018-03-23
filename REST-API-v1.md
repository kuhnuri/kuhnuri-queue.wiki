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

### Listing jobs

List all jobs in the queue:

```
GET /api/v1/jobs
```

Response:

```
200 Ok

[
  {
    "id": "cd010166-7b69-4c9a-a3d2-697a7b6ac280",
    "input": "s3://example/b34a487a-b031-4bf0-893d-18bed8c4959b/src.zip",
    "output": "s3://example/b34a487a-b031-4bf0-893d-18bed8c4959b/res.zip",
    "transtype": "pdf2",
    "params": {},
    "status": "process",
    "priority": 0,
    "created": "2018-03-23T08:58:35.208Z",
    "processing": "2018-03-23T09:58:38.628Z",
    "worker": "worker"
  }
]
```

### Creating jobs

Create a new job:

```
POST /api/v1/job

filter	
input	file:/Users/jelovirt/Work/dita-ot/src/main/docsrc/userguide.ditamap
output	file:/Volumes/tmp/platform/out/
params	{}
transtype	html5

{
  "input": "s3://example/b34a487a-b031-4bf0-893d-18bed8c4959b/src.zip",
  "output": "s3://example/b34a487a-b031-4bf0-893d-18bed8c4959b/res.zip",
  "transtype": "html5",
  "params": {},
  "filter": null
}
```

Response:

```
201 Created

{
  "id": "0481a970-fb9f-4fd6-870b-4f9bc857993c",
  "input": "s3://example/b34a487a-b031-4bf0-893d-18bed8c4959b/src.zip",
  "output": "s3://example/b34a487a-b031-4bf0-893d-18bed8c4959b/res.zip",
  "transtype": "html5",
  "params": {},
  "filter": null,
  "status": "queue",
  "priority": 0,
  "created": "2018-03-23T10:04:13.263Z"
}
```

```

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