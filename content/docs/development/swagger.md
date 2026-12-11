---
title: Updating the OpenAPI spec
description: How to regenerate Mailpit's OpenAPI spec from the Go source
section: development
weight: 6
---

Mailpit's API is documented by an [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0) JSON file (`server/ui/api/v1/openapi.json`)
which is **generated** from the Go source, and should never be edited by hand.
This file is used to display the API documentation within Mailpit, typically visible at `http://localhost:8025/api/v1/`.
You can view this from within the Mailpit web UI by clicking on "About" (bottom left) and then "OpenAPI / Swagger API documentation".

The API is defined once, in the route table (`apiv1.Routes`) in `server/apiv1/routes.go`.
Mailpit registers its API routes from that table, and the spec is generated from the same table, so a route cannot be left undocumented.
The descriptions, examples and defaults come from the Go doc comments of the request and response types.
The generator (`internal/openapi`) is a development tool only, it is not part of the Mailpit binary, and no external tools or Docker are needed, only Go.

After changing a route, or a type (or the doc comments of a type) which a route uses, regenerate the spec from the root of the repository:

```shell
go run ./internal/openapi/gen
```

Commit the updated `openapi.json` with your change. `go test ./internal/openapi` fails if the committed file is out of date,
and the generator fails (rather than write an incomplete spec) if something is missing, such as a route description or the doc comment of a parameter.

See the [README of the generator](https://github.com/axllent/mailpit/blob/develop/internal/openapi/README.md) for the steps to add a route,
and the doc comment directives (`openapi:model`, `required:`, `example:` and so on).
