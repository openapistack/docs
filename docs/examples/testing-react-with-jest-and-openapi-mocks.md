---
sidebar_position: 4
---

# Testing with msw + openapi-backend mocks

:::info

[MSW](https://mswjs.io/) (Mock Service Worker) is a popular library built to intercept and mock network requests commonly used in testing.

:::

:::tip

Testing your backend instead? See [Testing](/docs/openapi-backend/testing).

:::

With `msw` and `openapi-backend` you can mock a whole API for your frontend tests from its OpenAPI definition:

```tsx title="src/App.test.tsx"
import { render, screen } from '@testing-library/react';
import { expect, test } from 'vitest';
import { App } from './App';

test('lists the pets from the example in openapi.json', async () => {
  render(<App />);

  expect(await screen.findByText('Garfield')).toBeVisible();
  expect(screen.getByText('Odie')).toBeVisible();
});
```

The app calls `GET /api/pets` like it would in production. There is no backend, and nobody wrote a mock for
`getPets`: the response comes from the example in the API definition.

The examples on this page use msw 3, [Vitest](https://vitest.dev) and React. They are from the
[react-msw example project](https://github.com/openapistack/openapi-backend/tree/examples/react-msw), which you can
clone and run.

### Setting up msw

```
npm install --save-dev msw openapi-backend
```

Here is the basic setup for a REST API mock using msw:

```ts
import { http, HttpResponse } from 'msw/http';
import { setupServer } from 'msw/node';

const server = setupServer(
  http.get('/api/pets', () => {
    const pets = [{ id: 1, name: 'Garfield', type: 'cat' }];
    return HttpResponse.json(pets);
  }),
);

beforeAll(() => server.listen());
afterAll(() => server.close());
```

One of the reasons this is extremely cool is because it avoids the pain of having to start up a real local mock backend, such as an express server that needs to be bound to a specific port on the host running the test.

This helps keep your tests fast and simple to run, as they should be.

### Even better with OpenAPI

It turns out `msw` together with `openapi-backend` is the perfect combination for mocking REST APIs.

To provide a full mock for an API, all we need is to create a mock backend with openapi-backend using the API definition and tell msw to use it:

```ts title="src/mocks/handlers.ts"
import { http, HttpResponse } from 'msw/http';
import OpenAPIBackend, { type Document, type Handler } from 'openapi-backend';
import definition from '../../openapi.json';

export function mockApi(handlers: Record<string, Handler> = {}) {
  // create our mock backend with openapi-backend
  const api = new OpenAPIBackend({
    definition: definition as Document,
    apiRoot: '/api',
    handlers: {
      ...handlers,
      // no handler for the operation: mock the response from the API definition
      notImplemented: (c) => {
        const { status, mock } = c.api.mockResponseForOperation(c.operation.operationId!);
        return status === 204
          ? new HttpResponse(null, { status })
          : HttpResponse.json(mock, { status });
      },
      notFound: () => HttpResponse.json({ message: 'Not found' }, { status: 404 }),
    },
  });

  // tell msw to pass all requests to /api/* to our mock backend
  return http.all('/api/*', async ({ request }) => {
    const url = new URL(request.url);

    return api.handleRequest({
      method: request.method,
      path: url.pathname,
      query: url.search,
      headers: Object.fromEntries(request.headers),
      body: await request.text(),
    });
  });
}

export const handlers = [mockApi()];
```

Handlers return a [`Response`](https://developer.mozilla.org/en-US/docs/Web/API/Response), which msw sends to your
app. We'll use the `handlers` argument of `mockApi()` in [Custom Handlers](#custom-handlers).

Then start msw with these handlers before your tests run:

```ts title="src/mocks/node.ts"
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);
```

```ts title="vitest.setup.ts"
import '@testing-library/jest-dom/vitest';
import { cleanup } from '@testing-library/react';
import { afterAll, afterEach, beforeAll } from 'vitest';
import { server } from './src/mocks/node';

// fail tests that call something the API definition doesn't cover
beforeAll(() => server.listen({ onUnhandledFrame: 'error' }));

afterEach(() => {
  cleanup();
  // remove the handlers tests added with server.use()
  server.resetHandlers();
});

afterAll(() => server.close());
```

```ts title="vitest.config.ts"
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'jsdom',
    setupFiles: ['./vitest.setup.ts'],
  },
});
```

Now instead of having to write your own mock handlers for each operation, they're generated from the response schemas and examples defined in the OpenAPI document.

What's more: any time the API definition changes, all your mocks will be automatically updated giving you further confidence your app is compatible with the new API version.

:::note Using msw 2.x?

The setup is the same, with two differences: import `http` and `HttpResponse` from `'msw'` instead of `'msw/http'`,
and pass `onUnhandledRequest` instead of `onUnhandledFrame` to `server.listen()`.

msw 1.x used a different API (`rest`, `res` and `ctx`). See the [msw migration guide](https://mswjs.io/docs/migrations/1.x-to-2.x/).

:::

### Enabling Request Validation

When testing, it's often very useful to make sure your application is actually sending the correct requests to the API.

Working with OpenAPI definitions has the benefit that API operations are well defined and requests can be automatically validated using JSON schema.

To enable request validation during tests, you can simply register the [validationFail handler](/docs/openapi-backend/api#validationfail-handler) for openapi-backend:

```ts title="src/mocks/handlers.ts"
const api = new OpenAPIBackend({
  // ...
  handlers: {
    // ...
    // the request doesn't match the API definition
    validationFail: (c) =>
      HttpResponse.json({ message: 'Bad request', errors: c.validation.errors }, { status: 400 }),
  },
});
```

When running tests, a malformed call to an API endpoint will now result in a 400 Bad Request error from the mock backend, alongside a useful error message telling you what's wrong with the request:

```ts
const res = await fetch('/api/pets', {
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  body: JSON.stringify({ name: 'Snoopy', type: 'beagle' }),
});

res.status; // 400
await res.json();
// {
//   message: 'Bad request',
//   errors: [{
//     instancePath: '/requestBody/type',
//     message: 'must be equal to one of the allowed values',
//     params: { allowedValues: ['cat', 'dog'] },
//     ...
//   }]
// }
```

### Custom Handlers

In some tests it might make sense to provide a different mock than the default one as provided by openapi-backend.

To replace the mock for an API operation in a test, pass a handler for its operationId to `mockApi()`, and tell msw
to use it with `server.use()`:

```tsx title="src/App.test.tsx"
import { render, screen } from '@testing-library/react';
import { HttpResponse } from 'msw/http';
import { expect, test, vi } from 'vitest';
import { App } from './App';
import { mockApi } from './mocks/handlers';
import { server } from './mocks/node';

test('shows a hint when there are no pets', async () => {
  // given
  const getPets = vi.fn(() => HttpResponse.json([]));
  server.use(mockApi({ getPets }));

  // when
  render(<App />);

  // then
  expect(await screen.findByText('No pets yet. Add the first one!')).toBeVisible();
  expect(getPets).toHaveBeenCalledOnce();
});
```

The handler only applies to this test: `server.resetHandlers()` in `vitest.setup.ts` removes it afterwards. All other
operations are still mocked from the API definition.

Handlers get the [Context object](/docs/openapi-backend/api#context-object) as their first argument, so you can check
what your app sent to the API:

```tsx
test('sends the new pet to the API', async () => {
  const createPet = vi.fn(() => HttpResponse.json({ id: 3, name: 'Nermal', type: 'cat' }, { status: 201 }));
  server.use(mockApi({ createPet }));

  // render(<App />), fill in the form and submit...

  expect(createPet).toHaveBeenCalledWith(
    expect.objectContaining({
      request: expect.objectContaining({ requestBody: { name: 'Nermal', type: 'cat' } }),
    }),
  );
});
```

The same works for testing how your app deals with errors:

```tsx
test('shows an error when the API fails', async () => {
  server.use(
    mockApi({
      getPets: () => HttpResponse.json({ message: 'The pets are asleep' }, { status: 503 }),
    }),
  );

  render(<App />);

  expect(await screen.findByRole('alert')).toHaveTextContent('The pets are asleep');
});
```

### Validating Mock Responses

Mocks you write by hand can drift away from the API. A test that passes against a response the real API would never
send doesn't tell you much.

To make sure your handlers respond the way the API definition says, validate their responses in a
[postResponseHandler](/docs/openapi-backend/api#postresponsehandler-handler):

```ts title="src/mocks/handlers.ts"
const api = new OpenAPIBackend({
  // ...
  handlers: {
    // ...
    postResponseHandler: async (c) => {
      const response: Response = c.response;
      if (c.operation) {
        const body = await response.clone().json().catch(() => null);
        const { errors } = c.api.validateResponse(body, c.operation, response.status);
        if (errors?.length) {
          throw new Error(
            `The mock for ${c.operation.operationId} doesn't match openapi.json: ${JSON.stringify(errors)}`,
          );
        }
      }
      return response;
    },
  },
});
```

Now a handler that forgets a required property fails the request with a 500 error, and msw logs what's wrong:

```ts
// a pet has a type
server.use(mockApi({ getPets: () => HttpResponse.json([{ id: 1, name: 'Garfield' }]) }));
```

```
Error: The mock for getPets doesn't match openapi.json: [{"instancePath":"/0","schemaPath":"#/items/required",
"keyword":"required","params":{"missingProperty":"type"},"message":"must have required property 'type'"}]
```

See [Response validation](/docs/openapi-backend/response-validation) for more.

### Mocking in the Browser

The same handlers work in the browser, where msw intercepts requests with a service worker. This way you can develop
your frontend before the backend exists.

With [Vite](https://vite.dev), add the msw plugin:

```ts title="vite.config.ts"
import react from '@vitejs/plugin-react';
import { msw } from 'msw/vite';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [react(), msw()],
});
```

And start mocking before rendering your app in development:

```tsx title="src/main.tsx"
import { createRoot } from 'react-dom/client';
import { App } from './App';

if (import.meta.env.DEV) {
  const { network } = await import('virtual:msw');
  const { handlers } = await import('./mocks/handlers');

  network.configure({ handlers });
  await network.enable();
}

createRoot(document.getElementById('root')!).render(<App />);
```

`npm run dev` now gives you a working app, with every request to `/api/*` answered by openapi-backend in the browser.

:::note

`openapi-backend` and your API definition are only imported from your mocks, so they don't end up in your production
bundle.

:::

### Full Example

The [react-msw example project](https://github.com/openapistack/openapi-backend/tree/examples/react-msw) has
everything on this page in a small React app, with types generated by [`openapi typegen`](/docs/openapicmd/typegen):

```
git clone --branch examples --single-branch https://github.com/openapistack/openapi-backend.git openapi-backend-examples
cd openapi-backend-examples/react-msw
npm install
npm test
npm run dev
```
