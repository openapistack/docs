---
title: Frameworks
sidebar_position: 4
---

# Frameworks

There are two sides to connecting the MCP server to your framework:

1. **Mounting the endpoint**, so MCP clients can reach it.
2. **Passing your app**, so tool calls can reach your API.

```ts
// 2. tool calls are sent into `app`
const mcp = createMcpServer(api, { app });

// 1. MCP clients connect to /mcp
app.use('/mcp', mcp.node);
```

The server gives you one method per way of receiving a request. Pick the one your framework speaks:

| Framework | Mount the endpoint with | Pass as `app` |
| --- | --- | --- |
| [Express](#express), Connect | `mcp.node` | your app |
| [Fastify](#fastify) | `mcp.handleRequest()` | your Fastify instance |
| [Koa](#koa) | `mcp.handleRequest()` | your Koa app |
| [Hapi](#hapi) | `mcp.handleRequest()` | your Hapi server |
| [Node.js http](#nodejs-http) | `mcp.node` | an `http.Server`, or a `(req, res)` request listener |
| [Hono and other fetch apps](#fetch-apps) | `mcp.fetch` | an object with a `fetch(request)` method |
| [AWS Lambda](#aws-lambda) | `mcp.lambda` | `lambda(handler)` |
| [Anything else](#anything-else) | `mcp.handleRequest()` | an object with a `send(request)` method |

The `app` option is the same one [`createTestClient()`](/docs/openapi-backend/testing/frameworks) takes. If your tests
already use the test client, pass the same app. The one exception is a URL: the MCP server only calls an app in its
own process.

MCP clients send `POST` requests with a JSON body to the endpoint. The server is stateless, so there are no sessions
to share between instances, and nothing to clean up.

## Express

```ts title="src/app.ts"
import express from 'express';
import { createMcpServer } from 'openapi-backend/mcp';

export const app = express();
app.use(express.json());

const mcp = createMcpServer(api, { app });
app.use('/mcp', mcp.node);

app.use((req, res, next) => api.handleRequest(req, req, res).catch(next));
```

Mount the endpoint before the middleware that passes requests to `api.handleRequest()`. `mcp.node` works with or
without a body parser in front of it.

The same works for any framework that takes Node.js request listeners as middleware, like
[Connect](https://github.com/senchalabs/connect).

## Fastify

```ts title="src/app.ts"
export const app = Fastify();

const mcp = createMcpServer(api, { app });

app.post('/mcp', async (request, reply) => {
  const res = await mcp.handleRequest({
    method: request.method,
    headers: request.headers,
    body: request.body,
  });
  return reply.code(res.status).headers(res.headers).send(res.body);
});

app.route({
  method: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  url: '/*',
  handler: (request, reply) =>
    api.handleRequest(
      {
        method: request.method,
        path: request.url,
        body: request.body,
        query: request.query,
        headers: request.headers,
      },
      request,
      reply,
    ),
});
```

Tool calls are sent into your app with Fastify's [`inject()`](https://fastify.dev/docs/latest/Guides/Testing/).

## Koa

```ts title="src/app.ts"
export const app = new Koa();
app.use(bodyparser());

const mcp = createMcpServer(api, { app });

app.use(async (ctx, next) => {
  if (ctx.path !== '/mcp') {
    return next();
  }
  const res = await mcp.handleRequest({
    method: ctx.method,
    headers: ctx.headers,
    body: ctx.request.body,
  });
  ctx.status = res.status;
  ctx.set(res.headers);
  ctx.body = res.body ?? '';
});

app.use((ctx) => api.handleRequest(ctx.request, ctx));
```

## Hapi

```ts title="src/server.ts"
export const server = Hapi.server();

const mcp = createMcpServer(api, { app: server });

server.route({
  method: 'POST',
  path: '/mcp',
  handler: async (req, h) => {
    const res = await mcp.handleRequest({
      method: req.method,
      headers: req.headers,
      body: req.payload,
    });
    const response = h.response(res.body).code(res.status);
    for (const [name, value] of Object.entries(res.headers)) {
      response.header(name, value);
    }
    return response;
  },
});

server.route({
  method: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  path: '/{path*}',
  handler: (req, h) =>
    api.handleRequest(
      {
        method: req.method,
        path: req.path,
        body: req.payload,
        query: req.query,
        headers: req.headers,
      },
      req,
      h,
    ),
});
```

Tool calls are sent into your app with Hapi's `server.inject()`.

## Node.js http

`mcp.node` is a request listener. It reads the request body itself:

```ts title="src/server.ts"
const listener = (req, res) => {
  /* passes the request to api.handleRequest() */
};

const mcp = createMcpServer(api, { app: listener });

export const server = http.createServer((req, res) =>
  req.url === '/mcp' ? mcp.node(req, res) : listener(req, res),
);
```

## Fetch apps

Frameworks built on the web-standard `Request` and `Response`, like [Hono](https://hono.dev), use `mcp.fetch`:

```ts title="src/app.ts"
export const app = new Hono();

const mcp = createMcpServer(api, { app });
app.all('/mcp', (c) => mcp.fetch(c.req.raw));

app.all('*', async (c) =>
  api.handleRequest(
    {
      method: c.req.method,
      path: c.req.path,
      query: c.req.query(),
      headers: c.req.header(),
      body: await c.req.text(),
    },
    c,
  ),
);
```

`mcp.fetch` takes a `Request` and resolves to a `Response`, so it also works as a route handler on Bun, Deno,
Cloudflare Workers and in Next.js. For a plain `(request) => Response` function, pass `{ fetch: handler }` as `app`.

## AWS Lambda

The MCP server is stateless, so it runs on Lambda without extra infrastructure. Wrap your handler with `lambda()`,
and route requests to the endpoint to `mcp.lambda`:

```ts title="src/lambda.ts"
import { createMcpServer, lambda } from 'openapi-backend/mcp';

const apiHandler = (event, context) =>
  api.handleRequest(
    {
      method: event.httpMethod,
      path: event.path,
      query: event.queryStringParameters,
      body: event.body,
      headers: event.headers,
    },
    event,
    context,
  );

const mcp = createMcpServer(api, { app: lambda(apiHandler) });

export const handler = (event, context) =>
  event.path === '/mcp' ? mcp.lambda(event) : apiHandler(event, context);
```

`mcp.lambda` takes API Gateway REST API events, and HTTP API and function URL events (payload format 2.0). It
resolves to `{ statusCode, headers, body }`.

For tool calls, `lambda()` turns each request into an API Gateway event and calls your handler with it. By default,
events look like they come from a REST API. For HTTP APIs and function URLs, use `lambda(handler, { event: 'v2' })`,
and route on `event.rawPath`. See the
[testing reference](/docs/openapi-backend/testing/reference#lambdahandler-options) for all options.

## Anything else

`mcp.handleRequest()` is what the other methods are built on. Like `api.handleRequest()`, it takes a plain request
object and resolves to a plain result:

```ts
const res = await mcp.handleRequest({
  method: 'POST',
  headers: request.headers,
  // a string, a Buffer or parsed JSON
  body: request.body,
});

res.status; // 200
res.headers; // { 'content-type': 'application/json' }
res.body; // the JSON to respond with, or undefined
```

It never throws. Whatever goes wrong becomes a response.

For `app`, pass an object with a `send()` method. It gets the request to send, which is also a valid openapi-backend
[Request object](/docs/openapi-backend/api#request-object), and returns the response as `{ status, headers, body }`
or as a fetch `Response`:

```ts
const mcp = createMcpServer(api, {
  app: {
    async send(request) {
      const result = await myPlatform.invoke(toPlatformRequest(request));
      return { status: result.code, headers: result.headers, body: result.payload };
    },
  },
});
```

If your handlers don't depend on a framework, leave out `app` and pass
[`transformResponse`](/docs/openapi-backend/testing/frameworks#no-framework) instead. Tool calls then go straight to
`api.handleRequest()`:

```ts
const mcp = createMcpServer(api, {
  transformResponse: (result) => ({
    status: result.statusCode,
    headers: { 'content-type': 'application/json', ...result.headers },
    body: result.body,
  }),
});
```

## Base path

Tool calls are sent to your API's [`apiRoot`](/docs/openapi-backend/api#parameter-optsapiroot), followed by the path
of the operation. If your app serves the API under another path, set `basePath`:

```ts
// the app serves openapi-backend under /api
const mcp = createMcpServer(api, { app, basePath: '/api' });
```

## How tool calls reach your app

Tool calls don't leave the process, but how they get into your app depends on what it is:

| `app` | How it is called |
| --- | --- |
| Fastify, Hapi | `inject()`, without a socket |
| Fetch apps | `app.fetch(request)`, without a socket |
| `lambda(handler)` | `handler(event, context)` |
| Express, Koa, Connect, `http.Server`, request listeners | Over a loopback connection |

For Node.js request listeners, the server serves your app on a random port on `127.0.0.1` the first time a tool is
called, and sends tool calls there. Two things follow from that:

- **Your app sees tool calls coming from `127.0.0.1`.** Don't use the remote address of a request to decide what it
  is allowed to do. Rate limits and allow lists by IP address see every agent as local.
- **The port serves your whole app**, to processes on the same machine, without the TLS termination or proxy in
  front of your public port.

This is planned to be replaced with socketless calls before the MCP server leaves experimental.

Every tool call carries the header `x-openapi-backend-mcp-call: 1`. The MCP endpoint refuses requests with that
header, so a tool call can never be routed back into the MCP server. Anyone can send the header, so don't treat it as
proof that a request is a tool call.

A tool call waits 30 seconds for your app to answer. Change that with the
[`timeout`](/docs/openapi-backend/mcp/reference#options) option. When the MCP client disconnects, the call it was
waiting for is stopped.

## Serving several APIs

Each MCP server is for one OpenAPIBackend instance. If your app serves several, like `v1` and `v2` of an API, create
a server for each and mount them on their own paths:

```ts
app.use('/v1/mcp', createMcpServer(v1, { app, basePath: '/v1' }).node);
app.use('/v2/mcp', createMcpServer(v2, { app, basePath: '/v2' }).node);
```
