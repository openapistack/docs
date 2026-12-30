---
title: MCP Reference
sidebar_position: 6
---

# MCP Reference

Everything on this page is exported from `openapi-backend/mcp`:

```ts
import { createMcpServer, lambda, MCP_PROTOCOL_VERSION } from 'openapi-backend/mcp';
import type {
  McpServer,
  McpServerOptions,
  McpRequest,
  McpResponse,
  McpOperationExtension,
} from 'openapi-backend/mcp';
```

## createMcpServer(api, options)

Creates an [MCP server](/docs/openapi-backend/mcp) for an OpenAPIBackend instance.

```ts
import { createMcpServer } from 'openapi-backend/mcp';

const mcp = createMcpServer(api, { app });
```

The server initializes `api` on its first request, if it isn't initialized yet.

Returns: [`McpServer`](#mcpserver)

### Options

| Option | Type | Description |
| --- | --- | --- |
| `app` | `App` | The app that serves your API, in this process. Tool calls are sent into it. A URL is not accepted. See [Frameworks](/docs/openapi-backend/mcp/frameworks). |
| `transformResponse` | `function` | Without `app`: turns the value `api.handleRequest()` returns into a response. See [Anything else](/docs/openapi-backend/mcp/frameworks#anything-else). |
| `basePath` | `string` | The path your app serves the API at. Default: `api.apiRoot` |
| `access` | `'read'` or `'read-write'` | Whether write operations are exposed. Default: `'read'`. See [Reads and writes](/docs/openapi-backend/mcp/reads-and-writes). |
| `split` | `boolean` | Separate tools for calling reads and writes, instead of one `call_operation` tool. Default: `true` |
| `classify` | `function` | Decides in code whether an operation is a read or a write. See [Classifying in code](/docs/openapi-backend/mcp/reads-and-writes#classifying-in-code). |
| `forwardHeaders` | `string[]` | The headers copied from the MCP request to tool calls. Default: the headers your [security schemes](/docs/openapi-backend/mcp/auth#credentials) use |
| `oauth` | `object` | Lets MCP clients discover how to sign in. See [below](#oauth). |
| `allowedOrigins` | `string[]` | The [browser origins](/docs/openapi-backend/mcp/auth#browsers) allowed to call the endpoint. `'*'` allows any. Default: none |
| `instructions` | `string` | The instructions sent to MCP clients. Default: generated from your API definition |
| `maxResponseBytes` | `number` | The largest response body passed to the model in full. Default: `262144` |
| `timeout` | `number` | How long a tool call waits for your app to answer, in milliseconds. `0` waits as long as it takes. Default: `30000` |
| `legacy` | `boolean` | Also answer clients older than MCP 2026-07-28. Default: `true`. See [Protocol](#protocol). |

Either `app` or `transformResponse` is required.

### oauth

| Option | Type | Description |
| --- | --- | --- |
| `resource` | `string` | The URL of the MCP endpoint, like `https://api.example.com/mcp`. Clients request tokens for it. Required |
| `authorizationServers` | `string[]` | The issuer URLs of the authorization servers that issue tokens for the API. Required |
| `scopesSupported` | `string[]` | The scopes clients can request |

See [Sign-in for MCP clients](/docs/openapi-backend/mcp/auth#sign-in-for-mcp-clients).

### classify(operation)

Parameters:

- `operation`: [`Operation`](/docs/openapi-backend/api#operation-object)

Returns: `'read'`, `'write'`, `'none'`, or `undefined` to use the [`x-mcp` extension](#x-mcp) or the HTTP method.

## McpServer

### mcp.handleRequest(request)

Handles a request to the MCP endpoint. Never rejects.

```ts
const res = await mcp.handleRequest({
  method: req.method,
  headers: req.headers,
  body: req.body,
});
```

Parameters:

- `request`: [`McpRequest`](#mcprequest)

Returns: `Promise<McpResponse>`, see [McpResponse](#mcpresponse)

### mcp.node(req, res)

A Node.js request listener for the MCP endpoint. Also works as Express or Connect middleware.

```ts
app.use('/mcp', mcp.node);
```

Uses `req.body` if a body parser left it there, and reads the request stream otherwise, up to 4 MiB.

### mcp.fetch(request)

A fetch handler for the MCP endpoint, for Hono, Bun, Deno, Cloudflare Workers and Next.js.

```ts
app.all('/mcp', (c) => mcp.fetch(c.req.raw));
```

Parameters:

- `request`: [`Request`](https://developer.mozilla.org/en-US/docs/Web/API/Request)

Returns: `Promise<Response>`

### mcp.lambda(event)

Handles an API Gateway REST API event, or an HTTP API or function URL event (payload format 2.0).

```ts
export const handler = (event) => mcp.lambda(event);
```

Returns: `Promise<{ statusCode, headers, body }>`

### mcp.protectedResourceMetadata

The OAuth protected resource metadata document ([RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728)).
`undefined` without the [`oauth`](#oauth) option.

### mcp.protectedResourceMetadataPath

The path to serve the metadata at, like `/.well-known/oauth-protected-resource/mcp`. `mcp.node`, `mcp.fetch` and
`mcp.lambda` answer `GET` requests to this path with the document. `undefined` without the `oauth` option.

### mcp.api

The OpenAPIBackend instance the server was created for.

## McpRequest

| Property | Type | Description |
| --- | --- | --- |
| `method` | `string` | The HTTP method |
| `headers` | `object` | The HTTP headers. Names are matched in any case |
| `body` | `string`, `Buffer` or parsed JSON | The request body |
| `path` | `string` | The path of the request. Only needed to serve [OAuth metadata](#mcpprotectedresourcemetadatapath) |
| `signal` | `AbortSignal` | Abort it when the client is gone, to stop the tool call it was waiting for. `mcp.node` and `mcp.fetch` set it for you |

## McpResponse

| Property | Type | Description |
| --- | --- | --- |
| `status` | `number` | The HTTP status code |
| `headers` | `object` | The HTTP headers to respond with |
| `body` | `object` | The JSON to respond with. `undefined` when the response has no body |

## lambda(handler, options?)

Wraps an AWS Lambda handler, to pass as `app`. The same function as
[`lambda()` in `openapi-backend/testing`](/docs/openapi-backend/testing/reference#lambdahandler-options).

```ts
const mcp = createMcpServer(api, { app: lambda(handler) });
```

## x-mcp

An extension for your OpenAPI definition. Set it on an operation, a path item or the document root. The most specific
one wins, field by field. See [Reads and writes](/docs/openapi-backend/mcp/reads-and-writes#the-x-mcp-extension).

```yaml
x-mcp:
  access: read
  idempotent: true
  destructive: false
```

| Field | Type | Description |
| --- | --- | --- |
| `access` | `'read'`, `'write'` or `'none'` | Whether the operation reads or writes. `none` hides it from agents. Default: by HTTP method |
| `idempotent` | `boolean` | Whether calling it twice is the same as calling it once |
| `destructive` | `boolean` | For writes: whether it can remove or overwrite something |

What other tools read from `x-mcp` as off hides an operation too, whatever `access` says: `x-mcp: false`,
`enabled: false`, `hide: true` and `skip: true`. See
[Definitions written for other tools](/docs/openapi-backend/mcp/reads-and-writes#definitions-written-for-other-tools).

Other values the server doesn't understand are ignored. A misspelled `access: None` does not hide an operation.

The `McpOperationExtension` type describes the extension, to typecheck definitions written in TypeScript.

## Tools

| Tool | Exposed | Arguments |
| --- | --- | --- |
| `search_operations` | Always | `query`, `tag`, `access`, `limit`, `cursor` |
| `describe_operation` | Always | `operationId` |
| `call_read_operation` | With `split: true` | `operationId`, `params`, `query`, `headers`, `body` |
| `call_write_operation` | With `split: true` and `access: 'read-write'` | `operationId`, `params`, `query`, `headers`, `body` |
| `call_operation` | With `split: false` | `operationId`, `params`, `query`, `headers`, `body` |

See [Tools](/docs/openapi-backend/mcp/tools) for what they return.

## Protocol

The server implements [MCP](https://modelcontextprotocol.io/specification/latest) revision `2026-07-28`, exported
as `MCP_PROTOCOL_VERSION`, over the Streamable HTTP transport.

| | |
| --- | --- |
| Transport | Streamable HTTP. `POST` only: one JSON-RPC message in, one JSON response out |
| State | None. No sessions, no server-sent events |
| Methods | `server/discover`, `tools/list`, `tools/call`, `ping` |
| Capabilities | `tools` |
| Older clients | With `legacy: true`, the `initialize` handshake of revisions `2025-11-25` and `2025-06-18` is answered too, without a session |

Resources, prompts, sampling and elicitation are not implemented.

### HTTP status codes

| Status | When |
| --- | --- |
| `200` | A JSON-RPC response. Tool errors are `200` too, with `isError: true` in the result |
| `202` | A notification was accepted. No body |
| `400` | The body is not a JSON-RPC message, or the MCP headers are missing or disagree with it |
| `401` | With `oauth`: the request has no credentials, or your API answered a tool call with `401` |
| `403` | The `Origin` is not allowed, or the request is a tool call of an MCP server |
| `404` | The JSON-RPC method doesn't exist |
| `405` | Not a `POST` request |
| `413` | `mcp.node`: the body is larger than 4 MiB |
