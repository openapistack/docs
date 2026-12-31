---
title: Reads and writes
sidebar_position: 3
---

# Reads and writes

Every operation is a read or a write. The MCP server treats the two differently:

- **Only reads are exposed by default.** Agents can look, but not touch.
- **Writes get their own tool.** MCP clients decide per tool what needs the approval of a human. With separate
  tools, a client can let reads through and stop on writes.

## Exposing writes

```ts
const mcp = createMcpServer(api, { app, access: 'read-write' });
```

| `access` | Tools | |
| --- | --- | --- |
| `'read'` | `search_operations`, `describe_operation`, `call_read_operation` | Default |
| `'read-write'` | The above, and `call_write_operation` | |

With `access: 'read'`, write operations can't be found, described or called. An agent that asks for one by name is
told that the server only exposes reads.

## What is a read?

By default, the HTTP method decides:

| Method | Access | Idempotent | Destructive |
| --- | --- | --- | --- |
| `GET`, `HEAD`, `OPTIONS` | read | yes | |
| `POST` | write | no | no |
| `PUT` | write | yes | yes |
| `PATCH` | write | no | yes |
| `DELETE` | write | yes | yes |

*Idempotent* means calling the operation twice is the same as calling it once. *Destructive* means it can remove or
overwrite something. Agents see both when they [describe](/docs/openapi-backend/mcp/tools#describe_operation) an
operation.

REST conventions are a good first guess, but your API has the last word. A `POST /pets/search` reads, and a
`GET /sync` might not.

## The x-mcp extension

Say what an operation does in your OpenAPI definition, next to the operation:

```yaml title="openapi.yml"
paths:
  /pets/search:
    post:
      operationId: searchPets
      x-mcp:
        access: read
  /pets/{id}/archive:
    post:
      operationId: archivePet
      x-mcp:
        idempotent: true
        destructive: false
```

| Field | Values | Description |
| --- | --- | --- |
| `access` | `read`, `write`, `none` | Whether the operation reads or writes. `none` [hides it](#hiding-operations) |
| `idempotent` | `true`, `false` | Whether calling it twice is the same as calling it once |
| `destructive` | `true`, `false` | For writes: whether it can remove or overwrite something |

`x-mcp` can be set in three places. The most specific one wins:

1. on the operation
2. on the path item, for every operation of the path
3. on the document root, for every operation of the API

```yaml title="openapi.yml"
paths:
  /reports/{id}:
    # every operation of this path is a read
    x-mcp:
      access: read
    get:
      operationId: getReport
    post:
      operationId: renderReport
```

Fields are looked up one by one, so an operation can set `idempotent` and still get its `access` from the path item
or the HTTP method.

An operation you mark as a read is idempotent, unless you say otherwise. A `GET` you mark as a write is not.

## Hiding operations

Operations with `access: none` don't exist for agents. They can't be found, described or called, and the server
answers as if there was no operation with that name.

```yaml title="openapi.yml"
paths:
  /admin/users:
    x-mcp:
      access: none
    get:
      operationId: listUsers
    post:
      operationId: createUser
```

To choose what agents get instead of what they don't, hide everything and opt operations in:

```yaml title="openapi.yml"
openapi: 3.1.0
x-mcp:
  access: none
paths:
  /pets:
    get:
      operationId: getPets
      x-mcp:
        access: read
```

:::info

Hiding an operation from agents doesn't protect it. It is still part of your API, and your
[security handlers](/docs/openapi-backend/security-handlers) decide who can call it.

:::

### Definitions written for other tools

Other tools read the `x-mcp` extension too, and have their own ways to say that an operation is not for agents.
What is off for them is off here, so a definition you already wrote for one of them doesn't expose more than you
meant it to:

| In `x-mcp` | Read by | Here |
| --- | --- | --- |
| `hide: true`, `apiCalls.hide: true`, `docs.hide: true` | Redocly | Hidden. Nothing more specific brings it back |
| `skip: true` | oapi-codegen-dd | Hidden. Nothing more specific brings it back |
| `x-mcp: false` | openapi-mcp-generator, mcp-from-openapi | Hidden, unless something more specific says `x-mcp: true` |
| `x-mcp: "false"`, `"no"`, `"off"`, `"0"` | openapi-mcp-generator | Hidden, unless something more specific says `x-mcp: true` |
| `enabled: false` | mcp-from-openapi | Hidden, unless something more specific says `enabled: true` |

They are read on an operation, a path item, the document root and in `info`.

```yaml title="openapi.yml"
openapi: 3.1.0
# nothing is for agents ...
x-mcp: false
paths:
  /pets:
    get:
      operationId: getPets
      # ... except this
      x-mcp: true
    post:
      operationId: createPet
```

A switch like `x-mcp: false` is undone the way its tool undoes it, with `true` or `enabled: true`. `access` alone
doesn't bring an operation back, because the other tool would still leave it out. To say both, write
`x-mcp: { enabled: true, access: read }`.

Only these spellings are read. `hidden: true` or `hide: "true"` hide nothing.

## Classifying in code

The `classify` option decides in code. It gets each
[Operation](/docs/openapi-backend/api#operation-object), and returns `'read'`, `'write'`, `'none'`, or `undefined` to
leave the decision to `x-mcp` and the HTTP method:

```ts
const mcp = createMcpServer(api, {
  app,
  access: 'read-write',
  classify: (operation) => {
    if (operation.tags?.includes('internal')) return 'none';
    if (operation.operationId?.startsWith('search')) return 'read';
  },
});
```

`classify` wins over `x-mcp`, including the ways to hide an operation. Use it when you can't change the definition, or when a rule is easier to write than to
repeat.

:::caution

`classify` has to answer right away. It can't be an `async` function. An operation it returns anything else for,
like a promise, is hidden, and a warning is logged.

:::

## One call tool

To get one `call_operation` tool instead of two, set `split: false`:

```ts
const mcp = createMcpServer(api, { app, access: 'read-write', split: false });
```

The rules stay the same: with `access: 'read'`, `call_operation` only calls reads. But a client can no longer tell
reads from writes by the tool, so it will usually ask for approval on every call. Keep the default unless your client
needs a single tool.

## What clients are told, and what is enforced

Each tool has [annotations](https://modelcontextprotocol.io/specification/latest/server/tools) that tell the client
what it does:

| Tool | Annotations |
| --- | --- |
| `search_operations`, `describe_operation` | read-only, idempotent, closed world |
| `call_read_operation` | read-only, idempotent |
| `call_write_operation` | not read-only, destructive |

Annotations are hints. A client can ignore them, so the server doesn't rely on them:

- `call_read_operation` never calls an operation classified as a write.
- With `access: 'read'`, no write is called by any tool.
- Operations with `access: none` are never called.

All of this depends on the classification being right. Before you turn on `access: 'read-write'`, and before you
trust `'read'`, look through your API for `GET` operations that change something. To see how the server classified
your operations, list them:

```ts
const res = await mcp.handleRequest({
  method: 'POST',
  headers: {},
  body: {
    jsonrpc: '2.0',
    id: 1,
    method: 'tools/call',
    params: { name: 'search_operations', arguments: { limit: 50 } },
  },
});

console.table(res.body.result.structuredContent.operations);
```
