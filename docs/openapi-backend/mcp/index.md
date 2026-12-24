---
title: MCP
sidebar_position: 1
---

# MCP

openapi-backend comes with an [MCP](https://modelcontextprotocol.io) server for your API. It lets AI agents find,
understand and call your API operations, with one constructor and one route:

```ts title="src/app.ts"
import { createMcpServer } from 'openapi-backend/mcp';

const mcp = createMcpServer(api, { app });

app.use('/mcp', mcp.node);
```

Agents get a small, fixed set of tools, however large your API is:

| Tool | What it does |
| --- | --- |
| `search_operations` | Finds operations by keyword, tag or access |
| `describe_operation` | Returns the contract of one operation: arguments, request body schema, responses |
| `call_read_operation` | Calls an operation that reads |
| `call_write_operation` | Calls an operation that writes. [Off by default](/docs/openapi-backend/mcp/reads-and-writes) |

:::caution Experimental

`openapi-backend/mcp` is experimental. Its API can change in a minor release until openapi-backend 6.0.

:::

## Why MCP with openapi-backend?

- **One line to enable.** Your OpenAPI definition already says what your API can do. The MCP server is built from
  it, with no tools to write and nothing to keep in sync.
- **Works for large APIs.** Agents search and describe operations when they need them, instead of loading a tool for
  every operation up front. Three tools cover an API with five operations or five hundred.
- **Same code path as any other request.** Tool calls are sent into your app as HTTP requests, in the same process.
  They pass the same middleware, [security handlers](/docs/openapi-backend/security-handlers),
  [validation](/docs/openapi-backend/request-validation) and operation handlers as requests from any other client.
- **Read-only by default.** Reads and writes are [separate tools](/docs/openapi-backend/mcp/reads-and-writes), so MCP
  clients can let reads through and ask for approval on writes. Writes are off until you turn them on.
- **Your auth, unchanged.** The credentials of the MCP request are forwarded with each call, and your security
  handlers decide. The model never sees credentials and can't set them. See
  [Auth & security](/docs/openapi-backend/mcp/auth).
- **No dependencies, no state.** The server is stateless, so it runs anywhere your API does, AWS Lambda included.

## Quick start

The MCP server is part of the `openapi-backend` package. There is nothing to install.

### 1. Create the server

Pass your OpenAPIBackend instance, and the app that serves your API:

```ts title="src/app.ts"
import express from 'express';
import OpenAPIBackend from 'openapi-backend';
import { createMcpServer } from 'openapi-backend/mcp';

export const api = new OpenAPIBackend({ definition: './openapi.yml', strict: true });
api.register({
  /* your handlers */
});

export const app = express();
app.use(express.json());

const mcp = createMcpServer(api, { app });
app.use('/mcp', mcp.node);

app.use((req, res, next) => api.handleRequest(req, req, res).catch(next));
```

Mount the MCP endpoint before the route that passes requests to `api.handleRequest()`.

Here `app` is an Express app. For Fastify, Koa, Hapi, Hono, AWS Lambda and others, see
[Frameworks](/docs/openapi-backend/mcp/frameworks).

### 2. Connect an agent

Start your app, and point any MCP client that supports the Streamable HTTP transport at the endpoint. With
[Claude Code](https://code.claude.com/docs/en/mcp):

```
claude mcp add --transport http petstore http://localhost:9000/mcp
```

To look around without an agent, use the [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector):

```
npx @modelcontextprotocol/inspector
```

### 3. Ask for something

```
> Which pets do we have? Are there any cats?
```

The agent searches for an operation, reads its contract, and calls it:

```
search_operations({ query: "pets" })
describe_operation({ operationId: "getPets" })
call_read_operation({ operationId: "getPets", query: { limit: 100 } })
```

See [Tools](/docs/openapi-backend/mcp/tools) for what each tool takes and returns.

## How it works

```
call_read_operation({ operationId: 'getPetById', params: { id: 1 } })
        │
        ▼
MCP server                      finds the operation, checks it is a read,
        │                       validates the arguments, builds GET /pets/1
        ▼
your app, in-process            middleware, body parsing, error handlers
        │
        ▼
api.handleRequest()             routing → security → validation → handler
        │
        ▼
{ status: 200, body: { … } }    returned to the agent as the tool result
```

The MCP server never calls your handlers directly. It builds an HTTP request from your OpenAPI definition, the same
way the [test client](/docs/openapi-backend/testing) does, and sends it into your app. Whatever your API does for
other clients, it does for agents.

## Opening it up

The defaults are conservative. Two options cover most deployments:

```ts
const mcp = createMcpServer(api, {
  app,
  // also expose call_write_operation
  access: 'read-write',
  // let MCP clients discover how to sign in
  oauth: {
    resource: 'https://api.example.com/mcp',
    authorizationServers: ['https://auth.example.com'],
  },
});
```

| To | Read |
| --- | --- |
| Let agents change things, and decide what counts as a write | [Reads and writes](/docs/openapi-backend/mcp/reads-and-writes) |
| Hide operations from agents | [Hiding operations](/docs/openapi-backend/mcp/reads-and-writes#hiding-operations) |
| Authenticate agents, and understand what the server guarantees | [Auth & security](/docs/openapi-backend/mcp/auth) |
| Mount the endpoint in your framework | [Frameworks](/docs/openapi-backend/mcp/frameworks) |
| See every option | [Reference](/docs/openapi-backend/mcp/reference) |

## Writing a definition agents can use

Agents only know your API from its definition. A few things make a real difference:

- **Give every operation an `operationId`.** Operations without one are not exposed. They can't have handlers either.
- **Write a `summary` for every operation.** It is what search matches against, and what the agent reads to choose
  between operations. `description` is searched too, and shown when the operation is described.
- **Use `tags`.** Agents can filter by tag, and the tags of your API are listed in the description of the search tool.
- **Describe parameters and schema properties.** The descriptions are passed on as they are.
- **Add request body `examples`.** The first one is included when the operation is described.
- **Document error responses.** An agent that knows what a `409` means can recover from it.

The examples in this section use the [pet store API](/docs/openapi-backend/testing#the-example-api) from the testing
docs.
