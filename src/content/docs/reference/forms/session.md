---
title: Session
description: Configure the encrypted session cookie and share small values between Forms pages.
lastUpdated: 2026-12-23
---

Astro Utils Forms uses a session to store [CSRF](https://developer.mozilla.org/en-US/docs/Glossary/CSRF) validation secrets and application values.

The session is stored in a browser cookie, compressed and encrypted with your `secret`.

## Read and update session values

Access the session through `Astro.locals` inside a page wrapped by `WebForms`.

```astro title="src/pages/session.astro"
---
import { BindForm, BButton } from "@astro-utils/forms/forms.js";
const { session } = Astro.locals;
session.counter ??= 0;

function increase() {
  session.counter++;
}
---
<BindForm>
    <p>Current counter: {session.counter}</p>
    <BButton onClick={increase}>++</BButton>
</BindForm>
```

### Configuration

All the configuration is in the middleware creation.

```ts title="src/middleware.ts"
import astroFormsMiddleware from '@astro-utils/forms';
import {sequence} from 'astro/middleware';

export const onRequest = sequence(
    astroFormsMiddleware({
        secret: import.meta.env.FORMS_SECRET,
        session: {
            cookieName: 'session',
            cookieOptions: {
                httpOnly: true,
                sameSite: 'lax',
                maxAge: 60 * 60 * 24 * 7,
            },
        },
    })
);
```

## Lifetime and contents

`maxAge` is measured in seconds and must be positive; the default, and the example, is seven days. The server checks the expiry itself, and a page visit renews the session once half of its life has passed.

Keep `FORMS_SECRET` stable across restarts. An expired or invalid cookie starts an empty session, and so does changing the secret.

The visitor can neither read nor change the cookie. It still accompanies every request and is limited to about 4 KB, so store small identifiers and preferences, and move growing lists and durable data into application storage.
