---
title: Forms configuration
description: Middleware settings for sessions, secrets, size limits, large uploads, and caching.
lastUpdated: 2026-12-23
---

After completing the [Forms setup](/docs/guides/forms/getting-started/), pass settings to the middleware export in this file:

```ts title="src/middleware.ts"
import forms from '@astro-utils/forms';

export const onRequest = forms({
    secret: import.meta.env.FORMS_SECRET,
    session: {
        cookieName: 'session',
        cookieOptions: { httpOnly: true, sameSite: 'lax', maxAge: 60 * 60 * 24 * 7 }
    },
    forms: {
        bodyLimit: '15mb',
        bigFilesUpload: {
            bigFileServerOptions: { maxUploadSize: 250 * 1024 * 1024 }
        }
    }
});
```

| Setting | Purpose |
| --- | --- |
| `secret` | Encrypts sessions and form state, at least 32 characters. Set this in production, see [The secret](#the-secret). |
| `session.cookieName` | Session cookie name. Default: `session`. |
| `session.cookieOptions` | Cookie options. Defaults: HTTP-only, same-site lax, path `/`, seven days. See [Session](/docs/reference/forms/session/). |
| `forms.bodyLimit` | Largest form a visitor can send. Default: `15mb`, see [Form size limit](#form-size-limit). |
| `forms.bigFilesUpload.bigFileClientOptions` | Chunk size, parallelism, retries, and retry delays. |
| `forms.bigFilesUpload.bigFileServerOptions` | Upload policy, size, duration, directory, and completion callback. |
| `logs(type, message)` | Receives middleware log events. |

Keep secrets outside source control and enforce upload policy before accepting untrusted files. The middleware initializes request state; pages still need the integration and one `WebForms` root.

## The secret

Generate one with `npx uuid` (or `bunx uuid`) and keep it in your environment, for example `FORMS_SECRET`. For a quick local experiment, `forms()` without settings is enough, as in Getting Started.

Without a `secret`, development (`NODE_ENV=development`) derives one from the project path, and any other environment uses a random one and logs a warning. A random secret resets sessions and open forms on every restart, and servers do not share it. Changing the secret does the same, once.

## Secure cookies behind a proxy

The session cookie is `Secure` on HTTPS requests, and when your proxy sends `X-Forwarded-Proto: https` (nginx, Caddy, Traefik, and Cloudflare do). If yours does not, set `session.cookieOptions.secure: true`. An explicit `secure` value always wins.

## Form size limit

Forms read the whole form into memory, so `forms.bodyLimit` limits it: bytes or text like `"500kb"`, `Infinity` for no limit. A form over the limit gets `413` without being read when the request declares its size, and a form that cannot be parsed gets `400`.

Every chunk of a [large file upload](/docs/reference/forms/upload-big-file/) is a form, so keep the limit above `chunkSize` (5 MiB by default).

## Caching

Responses from the Forms middleware (pages rendered on demand and endpoints) get `Cache-Control: private`, so a CDN or proxy does not serve one visitor's token or cookie to another. A `Cache-Control` that you set yourself is kept:

```astro title="src/pages/pricing.astro"
---
Astro.response.headers.set('Cache-Control', 'public, s-maxage=60');
---
```
