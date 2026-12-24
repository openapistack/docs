---
title: Tools
sidebar_position: 2
---

# Tools

The MCP server exposes the same few tools for every API. Agents find an operation, read its contract, and call it:

```
search_operations  →  describe_operation  →  call_read_operation / call_write_operation
```

This keeps the context of the agent small. An API with hundreds of operations costs the same handful of tool
definitions as an API with five, and the agent only reads the contracts it needs.

Every tool returns its result twice: as structured content, and as the same JSON in a text block for clients that
don't read structured content.

## search_operations

Finds operations by keyword. Without a query, it lists every operation.

```json
{ "query": "create pet" }
```

```json
{
  "operations": [
    {
      "operationId": "createPet",
      "method": "POST",
      "path": "/pets",
      "summary": "Create a pet",
      "access": "write",
      "tags": ["pets"]
    }
  ],
  "total": 1
}
```

| Argument | Description |
| --- | --- |
| `query` | Keywords, like `create pet` or `invoices` |
| `tag` | Only operations with this tag |
| `access` | `read` or `write`. Only when [writes are exposed](/docs/openapi-backend/mcp/reads-and-writes) |
| `limit` | Operations per page. Default: 20, at most 50 |
| `cursor` | The `nextCursor` of the previous result, to get the next page |

Search matches the words of the query against the `operationId`, `summary`, `tags`, `path` and `description` of each
operation, in that order of importance. `getPetById` is found by `pet`, and `pets` finds `pet`. Deprecated operations
come last, and are marked with `deprecated: true`.

The description of the tool tells the agent what it is searching: the title, version and description of your API,
how many operations it has, and its tags.

Only operations the agent can call are found. See
[Reads and writes](/docs/openapi-backend/mcp/reads-and-writes).

## describe_operation

Returns the contract of one operation.

```json
{ "operationId": "createPet" }
```

```json
{
  "operationId": "createPet",
  "method": "POST",
  "path": "/pets",
  "summary": "Create a pet",
  "access": "write",
  "destructive": false,
  "idempotent": false,
  "callWith": "call_write_operation",
  "security": ["jwt"],
  "contentType": "application/json",
  "arguments": {
    "type": "object",
    "properties": {
      "body": { "$ref": "#/$defs/NewPet" }
    },
    "required": ["body"],
    "additionalProperties": false
  },
  "example": {
    "body": { "name": "Garfield", "type": "cat" }
  },
  "responses": {
    "201": {
      "description": "Created pet",
      "contentType": "application/json",
      "schema": { "$ref": "#/$defs/Pet" }
    },
    "400": { "description": "Error", "contentType": "application/json", "schema": { "$ref": "#/$defs/Error" } }
  },
  "$defs": {
    "NewPet": { "type": "object", "required": ["name", "type"], "properties": { "…": {} } },
    "Pet": { "type": "object", "required": ["id", "name", "type"], "properties": { "…": {} } },
    "Error": { "type": "object", "required": ["message"], "properties": { "…": {} } }
  }
}
```

| Field | Description |
| --- | --- |
| `arguments` | A JSON Schema for the arguments of the call tool: `params`, `query`, `headers` and `body` |
| `callWith` | The tool that calls this operation |
| `access` | `read` or `write` |
| `idempotent`, `destructive` | Whether calling it twice is the same as calling it once, and, for writes, whether it can remove or overwrite something |
| `security` | The security schemes the operation requires |
| `contentType` | The media type the body is sent as |
| `example` | Example arguments, when the request body has an `example` or `examples` |
| `responses` | The documented responses, by status code |
| `$defs` | The schemas in `components.schemas` that the operation uses |

Schemas from `components.schemas` are referenced with `$ref` and listed once under `$defs`, so shared and recursive
schemas stay small. In OpenAPI 3.0 definitions, `nullable: true` becomes a `type` that includes `"null"`. Nothing else
in your schemas is rewritten.

Header parameters that carry credentials are left out of `arguments`. The agent can't set them. See
[Auth & security](/docs/openapi-backend/mcp/auth#credentials).

## call_read_operation and call_write_operation

Call an operation. Arguments are grouped by where they go in the HTTP request:

```json
{
  "operationId": "getPets",
  "query": { "limit": 10 }
}
```

```json
{
  "operationId": "createPet",
  "body": { "name": "Garfield", "type": "cat" }
}
```

| Argument | Description |
| --- | --- |
| `operationId` | The operation to call |
| `params` | Path parameters, by name |
| `query` | Query parameters, by name |
| `headers` | Header parameters the operation declares, by name |
| `body` | The request body |

Parameters are serialized the way your definition describes them, with `style` and `explode`. The body is sent as
the media type under `contentType`: JSON and form bodies as objects, anything else as a string.

The result is the HTTP response:

```json
{
  "status": 200,
  "headers": { "content-type": "application/json; charset=utf-8" },
  "body": [{ "id": 1, "name": "Garfield", "type": "cat" }]
}
```

JSON bodies are parsed. Responses with a status of 400 or above are returned the same way, and marked as errors, so
the agent sees the error your API responded with.

Only some response headers are passed on: `Content-Type`, `Location`, `ETag`, `Last-Modified`, `Retry-After` and
`Link`, and the headers your definition documents for the response. `Set-Cookie` and `WWW-Authenticate` never are.

### The read tool only reads

`call_read_operation` refuses operations that write, and `call_write_operation` refuses operations that read. This
is checked on the server, so an MCP client can safely let `call_read_operation` through without asking.

`call_write_operation` only exists when you set `access: 'read-write'`. With `split: false`, there is one
`call_operation` tool instead of two. See [Reads and writes](/docs/openapi-backend/mcp/reads-and-writes).

### Large responses

Response bodies larger than [`maxResponseBytes`](/docs/openapi-backend/mcp/reference#options) (256 KiB by default) are
cut off, and the result says so:

```json
{
  "status": 200,
  "headers": { "content-type": "text/csv" },
  "body": "id,name,type\n1,Garfield,cat\n…",
  "truncated": true,
  "bytes": 1048576,
  "note": "The response body is 1048576 bytes. Only the first 262144 are included, as text."
}
```

`bytes` is left out when the response didn't say how long it is. Binary response bodies are left out, with their
size.

:::tip

Agents work better with paged operations. If an operation can return a lot, give it `limit` and `cursor` or `offset`
parameters, and say so in its description.

:::

## Errors

Mistakes the agent can fix come back as tool results marked as errors, written so that it can try again:

| Situation | What the agent gets back |
| --- | --- |
| Unknown `operationId` | `Unknown operation getPetByID. Did you mean getPetById?` |
| A write sent to the read tool | `createPet is a write operation. Use call_write_operation.` |
| A write when writes are off | `createPet is a write operation. This server exposes reads only.` |
| Arguments in the wrong place | `Unknown argument "id". Arguments are grouped by where they go in the request: params, query, headers, body.` |
| A missing path parameter | `Missing path parameter "id" for getPetById (GET /pets/{id})` |
| A header the operation doesn't declare | `Unknown header "x-debug" for getPets. It has no header parameters.` |
| Arguments that fail validation | The validation errors by location, like `body.name: must be string` |
| Your API responds with an error | The response: status, headers and body |
| Your app throws | `The API failed to handle the request to getPets.` Never the error itself |
| Your app doesn't answer in time | `getPets did not answer in 30 seconds. It may still complete.` |

Arguments are validated against your definition **before** anything is sent to your app:

```
The arguments for createPet are not valid:
- body.type: must have required property 'type'
Use describe_operation to see what createPet takes.
```

Invalid arguments never reach your handlers, whether or not your API is in
[strict mode](/docs/openapi-backend/api#parameter-optsstrict) or has a `validationFail` handler.
