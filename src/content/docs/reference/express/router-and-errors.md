---
title: Router and errors
description: ExpressRoute middleware, body parsing, validation, route creation, and error classes.
lastUpdated: 2026-12-23
---

## Compose middleware and a handler

```ts title="src/pages/api/status.ts"
import { ExpressRoute } from '@astro-utils/express-endpoints';

const router = new ExpressRoute();

router.use((_req, res, next) => {
    res.set('Cache-Control', 'no-store');
    next();
});

export const GET = router.route((_req, res) => {
    res.json({ status: 'ready' });
});
```

`next()` allows the final handler to run. A middleware that sends a response should return without calling it.

## `ExpressRoute`

| Method | Behavior |
| --- | --- |
| `use(middleware)` | Appends middleware or another router and returns this router. |
| `body(type, { limit })` | Sets parsing to `auto`, `json`, `multipart`, `urlencoded`, `text`, `raw`, or `none`, and optionally the size `limit`. |
| `validate({ params, query, body, handler })` | Validates the next route with Zod. The handlers get the parsed values and their types. |
| `route(...handlers)` | Returns an Astro `APIRoute`. |

Body parsing runs only for `POST`, `PUT`, and `PATCH`. In `auto` mode, the request `Content-Type` selects the parser.

Middleware stops unless it calls `next()`. A handler must write or end the response before the Astro route can complete.

## Body size limit

The body is read into memory, so every route has a limit: 1 MB for `json`, `urlencoded`, and `text`, and 15 MB for `multipart` and `raw`. Change it with a number of bytes or text like `"500kb"`; `Infinity` removes it.

```ts title="src/pages/api/import.ts"
router.body('json', { limit: '5mb' });
```

A body over the limit gets `413`, without being read when the request declares its size.

## Validate and type the request

`validate()` checks `params`, `query`, and `body` with [Zod](https://zod.dev) 4, and the handlers get the parsed values: `trim()`, `default()`, `coerce`, and other transforms are applied. Chain `.route()` after it and the request is typed by your schemas:

```ts title="src/pages/api/users/[id].ts"
import { ExpressRoute } from '@astro-utils/express-endpoints';
import { z } from 'zod';

const router = new ExpressRoute();

export const PATCH = router
    .validate({
        params: { id: z.coerce.number().int() },
        query: z.object({ page: z.coerce.number().default(1) }),
        body: z.object({ name: z.string().trim().min(1) }),
    })
    .route((req, res) => {
        // req.params.id is a number, req.query.page a number, req.body.name a string
        res.json({ id: req.params.id, page: req.query.page, name: req.body.name });
    });
```

- A schema is a Zod schema, or an object of schemas (like `params` above) that becomes `z.object()`. Properties that are not in the schema are removed.
- A part without a schema is not checked and keeps its plain type: `params` and `query` are string maps, `body` is `any`.
- An invalid request gets `400` and `[{ "type": "body", "errors": [...Zod issues] }]`. Pass `handler(errors, req, res, next)` to answer differently.
- `validate()` applies to the next `route()` call, so one router can give every route its own validation: `router.validate(a).route(GET)` and `router.validate(b).route(POST)`.
- Types come from the chain. Calling `router.validate(...)` as a separate statement validates the same way, but the handlers keep the plain types.
- A router you `use()` brings its middleware, its validation, and its types. If your router has its own `validate()`, it runs last and its types win.
- Middleware added with `use()` runs before the validation, so it sees the request with the plain types.

## Errors

`ExpressError` represents response lifecycle and header errors. `ExpressBodyError` extends it for body parsing failures.

Multipart parser failures are recorded on `req.error`. Other uncaught errors return their message using `error.status` when present, otherwise status 500.

## Handle an application error

```ts title="src/pages/api/double.ts"
import { ExpressRoute } from '@astro-utils/express-endpoints';

const router = new ExpressRoute();

export const GET = router.route((req, res) => {
    const value = Number(req.query.value);
    if (req.query.value == null || !Number.isFinite(value)) {
        res.status(400).json({ error: 'Supply a numeric value query parameter.' });
        return;
    }
    res.json({ result: value * 2 });
});
```

Call `/api/double?value=4` for `{"result":8}`, or omit `value` to see the explicit JSON error. Catch application failures where you can turn them into a useful response. Do not expose internal exception details to callers. `ExpressError.code` is not the same property as the router’s `error.status` fallback; explicitly set the response status when handling an error.
